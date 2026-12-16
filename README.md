# INDEX — Libros y películas

Aplicación web social para descubrir libros y películas, crear listas personalizadas, seguir a otros usuarios y ver su actividad en un timeline.

Proyecto final del ciclo de **FP Superior en Desarrollo de Aplicaciones Web (DAW)** en la Comunitat Valenciana, desarrollado en equipo. Autora: **Isabel Paredes Frasquet** (junto a sus compañeras y compañeros de equipo).

## Funcionalidades

- Registro, login y recuperación de contraseña por correo (PHPMailer/SMTP), con contraseñas hasheadas y tokens de validación.
- Catálogo de libros y películas importado desde APIs externas (Google Books y TMDB), con buscador y fichas de detalle.
- Listas personalizadas de libros y películas, calificaciones, comentarios y likes.
- Perfiles de usuario con foto, seguidores/seguidos y timeline de actividad.
- Panel de administración y gestión de roles.
- Dato curioso del día desde la API de Wikipedia, traducido automáticamente.

## Stack y arquitectura

- **PHP 8.2** con arquitectura **MVC** propia: `app/Controllers`, `app/Models`, `app/Core` (BD, sesiones, cookies, mailer), `app/templates` y front controller en `index.php`.
- **MySQL 8** con PDO y consultas preparadas (13 tablas: usuarios, libros, películas, listas, comentarios, calificaciones, seguidores, tokens…).
- **JavaScript, HTML y CSS** en el cliente (`web/js`, `web/css`), con llamadas AJAX/fetch.
- **Docker** (Apache + PHP y MySQL) para levantar todo el entorno con un comando.
- PHPMailer vendorizado en `app/libs/ejemploPHPMailer` (licencia LGPL 2.1).

## Cómo ejecutarlo

Requisitos: Docker y Docker Compose.

```bash
cp .env.example .env   # rellena DB_PASSWORD y, si quieres, las claves de API y SMTP
docker compose up --build
```

La app queda en http://localhost:8080 y MySQL en el puerto 3306. Al primer arranque se importa `schema.sql` (solo el esquema y el catálogo de países, sin datos de usuarios).

Sin claves de API la app funciona con el catálogo ya importado en tu BD; las claves de Google Books/TMDB solo hacen falta para importar contenido nuevo, y las de SMTP para el correo de recuperación de contraseña.

## Notas

- Ninguna credencial va en el código: todo se lee de variables de entorno (ver `.env.example`).
- Las fotos de perfil subidas por usuarios no se versionan.
