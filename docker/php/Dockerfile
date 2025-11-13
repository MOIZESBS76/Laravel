# Usa a imagem oficial do PHP-FPM com a versão 8.2 (ou a que você preferir)
FROM php:8.2-fpm

# Instala as dependências do sistema e extensões PHP necessárias para o Laravel
# Certifique-se de incluir as extensões que seu projeto Laravel precisa (ex: pdo_mysql, bcmath, exif, opcache, etc.)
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

# Limpa o cache após a instalação
RUN apt-get clean && rm -rf /var/lib/apt/lists/*

# Instala o Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Define o diretório de trabalho dentro do container
WORKDIR /var/www

# Expõe a porta do PHP-FPM
EXPOSE 9000

# O comando padrão para iniciar o PHP-FPM
CMD ["php-fpm"]