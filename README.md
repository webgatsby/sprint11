## Запуск

### Task1Advanced
1. Выбрать нужное окружение: `cd Task1Advanced/envs/<dev|stage|prod>`.
2. Заполнить `terraform.tfvars` (token, cloud/folder/subnet, `vm_profile`).
3. Выполнить:
   ```bash
   terraform init
   terraform plan  -var-file="terraform.tfvars"
   terraform apply -var-file="terraform.tfvars"
   ```
   При сворачивании: `terraform destroy -var-file="terraform.tfvars"`.