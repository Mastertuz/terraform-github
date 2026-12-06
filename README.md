# terraform-github

Учебный проект Terraform (практика № 13): управление ресурсами GitHub как кодом.
Описывает четыре ресурса провайдера `integrations/github`:

| Ресурс | Назначение |
|---|---|
| `github_repository.lab` | публичный репозиторий `devops-terraform-lab` |
| `github_branch_protection.main` | защита `main`: одно одобрение, `enforce_admins`, сброс устаревших одобрений |
| `github_repository_collaborator.reviewer` | коллаборатор-проверяющий с правом `push` |
| `github_repository_webhook.events` | webhook на события `issues` и `pull_request` |

Версия провайдера закреплена в `providers.tf` (6.7.3: в 6.7.2 из методички ошибка
`InternalValidate` в `github_actions_secret`, см. issue
integrations/terraform-provider-github#2839).

## Запуск

1. Установите Terraform 1.6 или новее.
2. Создайте файл значений и замените заглушки своими:

   ```bash
   cp terraform.tfvars.example terraform.tfvars
   ```

   - `github_owner` - ваш логин GitHub;
   - `collaborator_login` - логин проверяющего;
   - `webhook_url` - HTTPS-адрес приёмника (например, канал smee.io).

   `terraform.tfvars` в Git не попадает (см. `.gitignore`).
3. Передайте токен через переменную окружения, не записывая его в файлы
   (classic-токен с областью `public_repo`, ограниченный срок):

   ```bash
   read -r -s -p 'GitHub token: ' GITHUB_TOKEN; printf '\n'; export GITHUB_TOKEN
   ```

4. Инициализация, проверка и применение проверенного плана:

   ```bash
   terraform init
   terraform fmt
   terraform validate
   terraform plan -out=lab.tfplan
   terraform show lab.tfplan
   terraform apply lab.tfplan
   ```

5. После работы: `rm -f lab.tfplan`, `unset GITHUB_TOKEN`, токен отозвать.

## Важно

- Для новой инфраструктуры имя репозитория должно быть свободно. Для уже
  существующей нужен исходный state либо `terraform import`: клонирование Git
  состояние Terraform не восстанавливает.
- State (`terraform.tfstate`), планы (`*.tfplan`) и `terraform.tfvars` не
  хранятся в Git: в них могут быть секреты (адрес webhook).
- Отложенная очистка (раздел 6.2 методички): после защиты удалить блоки
  `github_repository_collaborator.reviewer`, `github_repository_webhook.events`
  и `github_branch_protection.main`.
