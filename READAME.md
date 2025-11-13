# Projeto Laravel com Docker Compose

Este repositório contém uma configuração básica de um ambiente de desenvolvimento Laravel utilizando Docker Compose. Ele permite que você execute uma aplicação Laravel com Nginx, PHP-FPM e MySQL, sem a necessidade de instalar essas dependências diretamente em sua máquina local.

## Conteúdo

*   Laravel Framework (instalação padrão)
*   Servidor Web Nginx
*   PHP-FPM (com PHP 8.2 e extensões comuns)
*   Servidor de Banco de Dados MySQL (versão 8.0)

## Pré-requisitos

Antes de começar, certifique-se de ter o Docker Desktop instalado e em execução em seu sistema (Windows, macOS ou Linux).

*   [Docker Desktop](https://www.docker.com/products/docker-desktop)
*   Um editor de texto/IDE de sua preferência (e.g., VS Code)
*   Git instalado

## Estrutura do Projeto

A estrutura do seu projeto deve ser similar a esta:

. ├── app/ # Pasta principal da aplicação Laravel ├── docker/ │ ├── nginx/ │ │ └── default.conf # Configuração do Nginx para o Laravel │ └── php/ │ └── Dockerfile # Dockerfile para a imagem PHP-FPM └── docker-compose.yml # Arquivo principal do Docker Compose


## Configuração e Execução do Projeto

Siga os passos abaixo para configurar e executar o projeto em seu ambiente local:

1.  **Clone o Repositório** (Este passo é para quem for baixar seu projeto do GitHub. Se você está configurando pela primeira vez, pule para o próximo passo):
    ```bash
    git clone https://github.com/MOIZESBS76/Laravel
    C:\aula\12_11_2025\laravel>
    cd <NOME_DA_PASTA_DO_PROJETO>
    ```

2.  **Crie e Configure o Arquivo `.env` do Laravel:**
    Navegue até a pasta `app/` (dentro da raiz do seu projeto) e copie o arquivo `.env.example` para `.env`.
    ```bash
    # No Windows PowerShell, na raiz do projeto (ex: C:\aula\12_11_2025\laravel):
    Copy-Item .\app\.env.example .\app\.env
    ```
    Abra o arquivo `app/.env` (por exemplo, em `C:\aula\12_11_2025\laravel\app\.env`) e ajuste as configurações do banco de dados para corresponder ao serviço `mysql` do Docker Compose. A linha `APP_KEY=` será preenchida automaticamente mais tarde.

    ```ini
    # ... outras configurações (mantenha como estão, apenas verifique o DB_CONNECTION e DB_HOST/PORT)

    DB_CONNECTION=mysql
    DB_HOST=mysql
    DB_PORT=3306 # IMPORTANTE: É a porta interna do container MySQL
    DB_DATABASE=laravel_db
    DB_USERNAME=laravel_user
    DB_PASSWORD=laravel_password

    # ...
    ```

3.  **Inicie os Containers Docker:**
    A partir da **raiz do projeto** (ex: `C:\aula\12_11_2025\laravel`), execute o comando para baixar as imagens Docker, construir a imagem PHP e iniciar os serviços em segundo plano:
    ```bash
    docker-compose up -d --build
    ```

4.  **Gere a Chave da Aplicação Laravel:**
    Isso preencherá a linha `APP_KEY=` no seu `app/.env`.
    ```bash
    docker-compose exec php php artisan key:generate
    ```

5.  **Ajuste de Permissões (Comum em Ambientes Windows/Linux):**
    Para evitar erros de permissão (`Permission denied`) ao gerar views ou logs, é necessário garantir que os diretórios `storage` e `bootstrap/cache` dentro do container PHP sejam graváveis.
    ```bash
    docker-compose exec php chmod -R 777 /var/www/storage
    docker-compose exec php chmod -R 777 /var/www/bootstrap/cache
    ```
    **Nota:** `777` é geralmente usado em desenvolvimento. Em produção, permissões mais restritas são recomendadas.

6.  **Execute as Migrações do Banco de Dados:**
    Cria as tabelas necessárias no banco de dados MySQL.
    ```bash
    docker-compose exec php php artisan migrate
    ```

7.  **Acesse a Aplicação:**
    Abra seu navegador e acesse: [http://localhost/](http://localhost/)
    Você deverá ver a página de boas-vindas do Laravel.

## Arquivos de Configuração Essenciais

### `docker-compose.yml`

```yaml
services:
  app:
    build:
      context: .
      dockerfile: docker/php/Dockerfile
    container_name: laravel-php-1
    volumes:
      - ./app:/var/www
    networks:
      - app-network

  nginx:
    image: nginx:latest
    container_name: laravel-nginx-1
    ports:
      - "80:80"
    volumes:
      - ./app:/var/www
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - app
    networks:
      - app-network

  mysql:
    image: mysql:8.0
    container_name: laravel-mysql-1
    ports:
      - "3307:3306" # Mapeamento da porta: 3307 do host para 3306 do container
    environment:
      MYSQL_ROOT_PASSWORD: root_password # ALtere em produção!
      MYSQL_DATABASE: laravel_db
      MYSQL_USER: laravel_user
      MYSQL_PASSWORD: laravel_password # ALtere em produção!
    volumes:
      - dbdata:/var/lib/mysql
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  dbdata:
docker/nginx/default.conf
nginx
Copiar

server {
    listen 80;
    index index.php index.html;
    error_log  /var/log/nginx/error.log;
    access_log /var/log/nginx/access.log;
    root /var/www/public;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass app:9000; # Nome do serviço PHP-FPM no docker-compose
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
    }
}
docker/php/Dockerfile
dockerfile
Copiar

FROM php:8.2-fpm

# Instalação de extensões PHP e ferramentas de sistema
RUN apt-get update && apt-get install -y \
    git \
    curl \
    libpng-dev \
    libonig-dev \
    libxml2-dev \
    zip \
    unzip \
    && docker-php-ext-install pdo_mysql mbstring exif pcntl bcmath gd \
    && docker-php-ext-enable opcache

# Limpeza do cache para reduzir o tamanho da imagem
RUN apt-get clean && rm -rf /var/lib/apt/lists/*

# Instalação do Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Define o diretório de trabalho
WORKDIR /var/www

# Expor a porta 9000 para PHP-FPM (já é o padrão)
EXPOSE 9000
Solução de Problemas Comuns
Error response from daemon: ports are not available: ... (porta 3306): Sua porta 3306 (MySQL padrão) já está em uso na sua máquina. Edite o docker-compose.yml e altere a primeira parte do mapeamento de portas para o serviço mysql, por exemplo, de - "3306:3306" para - "3307:3306". Lembre-se: O app/.env do Laravel não precisa ser alterado neste caso, pois ele se conecta à porta interna do container (3306).

Permission denied em storage/ ou bootstrap/cache/: Execute os comandos de ajuste de permissões (Passo 5) e atualize a página no navegador.

Passo 2: Crie o arquivo .gitignore
Na raiz do seu projeto (na pasta C:\aula\12_11_2025\laravel), crie um arquivo chamado .gitignore (se ainda não existir) e adicione o seguinte conteúdo. Ele vai garantir que arquivos sensíveis (como .env) e arquivos gerados (como vendor/) não sejam enviados para o GitHub.

gitignore
Copiar

# Docker Compose related ignores (add these if your .gitignore doesn't have them)
.env # Ignora o .env da raiz do projeto, se houver
# Se você tiver um .env diretamente na raiz do projeto docker-compose, ignore-o.
# Neste setup, o .env está dentro de 'app/', então a linha abaixo é mais importante.

# Laravel specific ignores (dentro de 'app/')
/app/.env                 # MUITO IMPORTANTE: Não envie seu arquivo .env com informações sensíveis!
/app/vendor               # Dependências do Composer
/app/node_modules         # Dependências do NPM
/app/public/hot
/app/storage/*.key
/app/.DS_Store
/app/Homestead.json
/app/Homestead.yaml
/app/.vagrant
/app/.idea
/app/.vscode
/app/config/jwt.php
/app/storage/logs/*.log
/app/mix-manifest.json
/app/npm-debug.log
/app/yarn-error.log
/app/vite.config.js.timestamp-*

# Outros arquivos comuns para ignorar
*.log
*.bak
*.swp
Passo 3: Publicar seu Projeto no GitHub
Agora que seus arquivos estão prontos, vamos enviá-los para o GitHub.

Crie um Novo Repositório no GitHub:

Vá para 

github.com
 e faça login.
No canto superior direito, clique no sinal + (ou na sua foto de perfil) e selecione New repository.
Dê um nome ao seu repositório (ex: laravel-docker-setup).
Escolha se ele será Public ou Private.
NÃO marque as opções para adicionar README.md, .gitignore ou License neste momento, pois você já os criou localmente.
Clique em Create repository.
Inicialize o Git no seu Projeto Local: Abra seu PowerShell (ou terminal Git Bash) na raiz do seu projeto (em C:\aula\12_11_2025\laravel).

bash
Copiar

git init
Isso inicializa um novo repositório Git local.

Adicione os Arquivos ao Controle de Versão:

bash
Copiar

git add .
Este comando adiciona todos os arquivos do seu projeto (que não estão no .gitignore) à área de staging do Git.

Crie o Primeiro Commit:

bash
Copiar

git commit -m "Initial commit: Laravel project with Docker Compose setup"
Isso registra as alterações que você adicionou.

Vincule o Repositório Local ao GitHub: O GitHub, após você criar o repositório, mostrará alguns comandos. Copie a linha git remote add origin https://github.com/MOIZESBS76/Laravel. Ela será algo como:

bash
Copiar

git remote add origin https://github.com/MOIZESBS76/Laravel
Cole e execute este comando no seu PowerShell.

Defina o Nome da Branch Principal (se necessário): O padrão moderno para a branch principal é main.

bash
Copiar

git branch -M main
Envie os Arquivos para o GitHub:

bash
Copiar

git push -u origin main