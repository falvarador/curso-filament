# 🚀 Curso Práctico: Panel de Administración con FilamentPHP

Este repositorio es una guía práctica de Laravel con FilamentPHP, enfocada en la construcción rápida de interfaces de administración, formularios y tablas CRUD, utilizando código **declarativo de PHP** (TALL Stack).

## 🛠️ Stack Principal

| Herramienta | Versión | Rol |
| :--- | :--- | :--- |
| **Laravel** | ^12.x | Backend y Core |
| **FilamentPHP** | v4.x | Constructor de Interfaces Admin |
| **Livewire** | v3.x | Reactividad sin JavaScript manual |

## 💡 Instalación Rápida

Sigue estos comandos para poner en marcha el proyecto:

1.  **Clonar:**
    ```bash
    git clone [URL_DE_TU_REPOSITORIO]
    cd [nombre-del-repositorio]
    ```

2.  **Dependencias:**
    ```bash
    composer install
    cp .env.example .env
    php artisan key:generate
    ```

3.  **Base de Datos y Usuarios:**
    ```bash
    php artisan migrate:fresh --seed
    php artisan make:filament-user
    ```

4.  **Ejecutar:**
    ```bash
    composer run dev
    ```

El panel de administración estará disponible en `/admin`.