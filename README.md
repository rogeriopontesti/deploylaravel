# Laravel em Hospedagem Compartilhada (Sem VPS)

Neste projeto você aprende como publicar uma aplicação Laravel em uma hospedagem compartilhada tradicional, sem utilizar VPS, Docker ou configurações avançadas de infraestrutura.

Muitos desenvolvedores acreditam que Laravel só pode ser utilizado em servidores VPS. Na prática, dependendo do projeto, é perfeitamente possível publicar aplicações Laravel utilizando apenas uma hospedagem convencional com suporte a PHP, Composer e acesso SSH.

---

## 🎥 Vídeo Completo

Assista ao tutorial completo no YouTube:

https://youtu.be/C5bcfcTn40A

---

## ✅ Pré-requisitos

Antes de iniciar, verifique se sua hospedagem possui:

* PHP instalado
* Composer instalado
* Acesso SSH
* Banco de dados MySQL ou MariaDB
* Permissão para utilizar arquivos `.htaccess`

---

## 🚀 Criando um novo projeto Laravel

Instale uma aplicação Laravel utilizando Composer:

```bash
composer create-project laravel/laravel laravel_app
```

---

## 🔐 Ajustando permissões

Defina o proprietário da aplicação:

```bash
sudo chown -R usuario:www-data laravel_app/
```

Permissões para cache:

```bash
sudo chmod -R 775 laravel_app/bootstrap/cache/
```

Permissões para storage:

```bash
sudo chmod -R 775 laravel_app/storage/
```

---

## 🗄️ Criando o banco de dados

Exemplo:

```sql
CREATE DATABASE deploylaravel;
```

---

## ⚙️ Configurando o arquivo .env

Edite o arquivo:

```bash
vim laravel_app/.env
```

Configure:

```env
DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=deploylaravel
DB_USERNAME=seu_usuario
DB_PASSWORD=sua_senha
```

---

## 📂 Copiando os arquivos públicos

Copie o conteúdo da pasta public do Laravel para o diretório público da hospedagem:

```bash
cp laravel_app/public/* public_html/
```

---

## 📝 Configurando o .htaccess

Crie o arquivo:

```bash
touch public_html/.htaccess
```

Conteúdo:

```apache
<IfModule mod_rewrite.c>
    <IfModule mod_negotiation.c>
        Options -MultiViews -Indexes
    </IfModule>

    RewriteEngine On

    RewriteCond %{HTTP:Authorization} .
    RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]

    RewriteCond %{HTTP:x-xsrf-token} .
    RewriteRule .* - [E=HTTP_X_XSRF_TOKEN:%{HTTP:X-XSRF-Token}]

    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteCond %{REQUEST_URI} (.+)/$
    RewriteRule ^ %1 [L,R=301]

    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule ^ index.php [L]
</IfModule>
```

---

## 🔧 Ajustando o index.php

Arquivo:

```bash
vim public_html/index.php
```

Altere os caminhos originais:

```php
require __DIR__.'/../vendor/autoload.php';
$app = require_once __DIR__.'/../bootstrap/app.php';
```

Para:

```php
require __DIR__.'/../laravel_app/vendor/autoload.php';
$app = require_once __DIR__.'/../laravel_app/bootstrap/app.php';
```

Também ajuste o caminho da manutenção:

```php
if (file_exists($maintenance = __DIR__.'/../laravel_app/storage/framework/maintenance.php')) {
    require $maintenance;
}
```

---

## 🏗️ Executando as migrations

Entre na pasta da aplicação:

```bash
cd laravel_app
```

Execute:

```bash
php artisan migrate
```

---

## 📁 Criando o link simbólico do Storage

```bash
php artisan storage:link
```

---

## ✅ Resultado

Após concluir todas as etapas:

* Laravel funcionando em hospedagem compartilhada
* Sem VPS
* Sem Docker
* Sem configuração avançada de servidores

---

## 📚 Tecnologias Utilizadas

* Laravel
* PHP
* Composer
* MySQL
* Apache
* Hospedagem Compartilhada

---

## 👨‍💻 Autor

Rogerio Pontes

YouTube:
https://www.youtube.com/@RogerioPontesTI

GitHub:
https://github.com/rogeriopontesti

---

Se este conteúdo ajudou você, considere se inscrever no canal para acompanhar novos vídeos sobre Laravel, JavaScript, Linux, DevOps e Desenvolvimento Web.

