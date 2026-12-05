# Домашнее задание к занятию "`Введение в Terraform" - Кобалия Иосиф`

---

### Задание 1

1. Скачал зависимости с помощью terraform init 

   ![img1.png](https://github.com/urod2002/tf1/blob/main/img/img1.png?raw=true)

2. Чувствительную информацию допустимо сохранить в personal.auto.tfvars

3. "result": "PyRHLhs3lEn4CqVe"

4. Первая ошибка говорит о том, что у ресурса помимо типа должно быть и имя. Вторая ошибка говорит о том, что имя ресурса не может начинаться с цифры.

   ![img2.png](https://github.com/urod2002/tf1/blob/main/img/img2.png?raw=true)

   После повторного terraform apply я получил ещё две ошибки, указывающие на то, что ресурсы, на которые есть ссылки в других ресурсах, не задекларированы в main.tf. Это происходит из-за того, что имена в ссылках и фактические имена ресурсов расходятся.

   ![img3.png](https://github.com/urod2002/tf1/blob/main/img/img3.png?raw=true)

5. Исправленный код:

   ```
   resource "docker_image" "nginx" {
     name         = "nginx:latest"
     keep_locally = true
   }
   
   resource "docker_container" "nginx" {
     image = docker_image.nginx.image_id
     name  = "example_${random_password.random_string.result}"
   
     ports {
       internal = 80
       external = 9090
     }
   ```

   ![img4.png](https://github.com/urod2002/tf1/blob/main/img/img4.png?raw=true)
   ![img5.png](https://github.com/urod2002/tf1/blob/main/img/img5.png?raw=true)
   ![img6.png](https://github.com/urod2002/tf1/blob/main/img/img6.png?raw=true)

6. Ключ -auto-approve позволяет применить изменения без подтверждения плана выполнения через yes. То есть можно случайно удалить или пересоздать ресурсы, открыть ненужные порты, изменить права доступа или workspace.
   Но этот ключ может быть полезен для автоматизации развёртывания инфраструктуры без участия человека.

   ![img7.png](https://github.com/urod2002/tf1/blob/main/img/img7.png?raw=true)
   ![img8.png](https://github.com/urod2002/tf1/blob/main/img/img8.png?raw=true)

7. Ресурсы удалены с помощью terraform destroy. Содержимое terraform.tfstate:

   ```
   {
     "version": 4,
     "terraform_version": "1.17.3",
     "serial": 11,
     "lineage": "a3926f51-0b9d-47a6-b728-e276f2dbafd2",
     "outputs": {},
     "resources": [],
     "check_results": null
   }
   ```

   

8. Образ не был удалён из-за параметра keep_locally = true. Судя по документации:

   > `keep_locally` (Boolean) If true, then the Docker image won't be deleted on destroy operation. If this is false, it will delete the image from the docker local storage on destroy operation.
