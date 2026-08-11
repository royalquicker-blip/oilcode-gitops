# OilCode GitOps

Единственный источник декларативного состояния OilCode в Kubernetes-кластере.
Основная ветка — `master`.

## Структура

- `k8s` — полный набор ресурсов production-окружения;
- `.gitlab-ci.yml` — проверка итогового Kustomize-манифеста.

После успешных тестов, сборки и сканирования pipeline `oilcode-ktk` автоматически
записывает immutable commit SHA четырёх образов в `k8s/kustomization.yaml`.
Argo CD читает каталог `k8s` этого репозитория и выполняет auto-sync, self-heal
и prune.

Для немедленного refresh настройте GitLab webhook этого проекта на
`https://<argocd-host>/api/webhook`. Без webhook доставка также автоматическая,
но начинается после очередного стандартного опроса репозитория Argo CD.

## Первичная настройка кластера

1. В Argo CD зарегистрируйте этот SSH-репозиторий и создайте приложение с
   revision `master` и path `k8s`.
2. Создайте в namespace `oilcode` Secret `oilcode-runtime` по структуре
   `runtime-secret.example.yaml` через External Secrets, Sealed Secrets или
   вручную; файлы-примеры в kustomization не включены.
3. Создайте Secret `oilcode-keycloak-admin` по структуре
   `keycloak-admin-secret.example.yaml`. Без него `oilcode-api` продолжает
   аутентифицировать существующих пользователей, но создание и синхронизация
   персонала возвращают `503` до настройки Keycloak service account.
4. Для OpenAI-совместимого provider создайте `oilcode-llm` по структуре
   `llm-secret.example.yaml`. Gateway и модель заданы в kustomization
   как `https://api.openai.com/v1` и `gpt-4o-mini`. Без секрета AI Orchestrator работает в
   детерминированном fallback-режиме.
5. В Keycloak создайте realm `oilcode`, публичный клиент `oilcode-web`,
   аудиторию `oilcode-api` и realm-роли `operator`, `field_operator`,
   `instructor`, `methodologist`, `maintenance`, `admin`, `auditor`. Redirect URI:
   `https://oilcode.example.com/*`, PKCE: `S256`.
6. Создайте конфиденциальный client `oilcode-user-provisioner` с Service
   Accounts и выдайте его service account роли `manage-users`, `view-users`,
   `query-users`, `view-realm` клиента `realm-management`.
7. Убедитесь, что Container Registry доступен узлам Kubernetes. Для
   приватного registry настройте `imagePullSecret`.
8. Замените `oilcode.example.com` на домен целевого окружения и
   настройте TLS Secret или cert-manager.

Реальные пароли в Git не добавляются. JWT подписывает Keycloak, поэтому
отдельный JWT-ключ и список пользовательских хешей приложению не нужны.
Параметры Keycloak для API задаются в `k8s/kustomization.yaml`, а для браузера —
в `k8s/web-config.js`; их изменение не требует пересборки образов.

## Проверка перед синхронизацией Argo CD

```bash
kubectl kustomize k8s > /tmp/oilcode-production.yaml
kubectl apply --dry-run=client -f /tmp/oilcode-production.yaml
```

Итоговый набор включает отдельные `session-orchestrator` и `ai-orchestrator`.
Оба используют образ `oilcode/api`, поэтому pipeline продолжает обновлять четыре
immutable image-тега; добавлять новые образы в promotion job не требуется.

RAG-инструктор, генератор сценариев, learning profile, optimizer и early-warning
также поставляются внутри существующих образов `api`, `sim-engine`, `assessor` и
`web`. Новые Deployment или Service для них не требуются: API обращается к уже
разрешённому NetworkPolicy сервису `ai-orchestrator`, а утверждённые документы и
черновики хранятся в PostgreSQL. Поэтому Argo CD получает эти функции обычным
обновлением четырёх SHA-тегов после успешного pipeline приложения.
