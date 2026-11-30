# smarthome-gitops-infra

Репозиторий манифестов стенда `gitops26-prod`, отделённый от репозитория кода
[smarthome-gitops](https://github.com/PsyhoKiller86/smarthome-gitops).

- `apps/telemetry/` — Deployment и Service, за которыми следит Application `telemetry-prod` Argo CD.
- `policy/` — правила conftest, проверяемые в каждом pull request.

Изменения поступают только через pull request: конвейер репозитория кода создаёт ветку
`release/telemetry-<sha>` с новым тегом образа, проверка `validate` подтверждает соответствие
правилам, слияние выполняется вручную. Откат выпуска — `git revert` коммита слияния.
