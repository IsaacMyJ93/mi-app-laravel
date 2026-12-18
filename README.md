<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

# Mi Proyecto Laravel 12 🚀

Proyecto de aprendizaje de Laravel 12 desarrollado con **Docker** y **Laravel Sail**.

## 📌 Descripción

Esta en proceso...

## 🧰 Stack

- Laravel 12 / PHP 8.4
- MySQL 
- Docker + Laravel Sail

## 🛠️ Requisitos previos

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- WSL2 (si estás en Windows)

## 🚀 Instalación

### 1. Clonar e instalar dependencias

Como la carpeta `vendor` no se sube al repositorio, la instalamos con un contenedor temporal:

```bash
git clone <url-del-repo>
cd <carpeta-del-proyecto>

docker run --rm \
    -u "$(id -u):$(id -g)" \
    -v "$(pwd):/var/www/html" \
    -w /var/www/html \
    laravelsail/php84-composer:latest \
    composer install --ignore-platform-reqs
```

### 2. Configurar el entorno

```bash
cp .env.example .env
```

### 3. Levantar los contenedores

```bash
./vendor/bin/sail up -d
```

### 4. Generar la clave y migrar la base de datos

```bash
./vendor/bin/sail artisan key:generate
./vendor/bin/sail artisan migrate
```

### 5. (Opcional) Assets del frontend

```bash
./vendor/bin/sail npm install
./vendor/bin/sail npm run dev
```

La app estará disponible en http://localhost.

## ⚡ Comandos útiles

Para no escribir `./vendor/bin/sail` cada vez, crea un alias:

```bash
alias sail='sh $([ -f sail ] && echo sail || echo vendor/bin/sail)'
```

| Acción | Comando |
|---|---|
| Parar contenedores | `sail down` |
| Ejecutar tests | `sail artisan test` |
| Nueva migración | `sail artisan make:migration nombre` |

## 📄 Licencia

Proyecto bajo licencia [MIT](https://opensource.org/licenses/MIT).
Construido con [Laravel](https://laravel.com).

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
