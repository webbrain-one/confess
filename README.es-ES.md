

<h1 align="center">¡Bienvenido a Confess! 👋</h1>

![Página principal](https://github.com/alfianchii/confess/blob/main/public/images/confess-welcome.png?raw=true)

[![All Contributors](https://img.shields.io/github/contributors/alfianchii/confess)](https://github.com/alfianchii/confess/graphs/contributors)
![GitHub last commit](https://img.shields.io/github/last-commit/alfianchii/confess)

---

<h2 id="tentang">🤔 ¿Qué es Confess?</h2>

Confess es una aplicación para reportar quejas escolares que permite a los estudiantes enviar sus problemas, quejas, sugerencias, críticas e incluso confesiones en línea.

<h2 id="fitur">🤨 ¿Qué características están disponibles en Confess?</h2>

-   [Mazer Bootstrap Template](https://github.com/zuramai/mazer)
    -   Modo oscuro y claro
    -   Interfaz del panel de control
-   Página principal
    -   Página de inicio
    -   Acerca de
    -   Confesión
    -   Comentario
    -   Categoría de confesión
-   Autenticación
    -   Registro
    -   Inicio de sesión
-   Multiusuario
    -   Administrador
        -   Estadísticas de historial de inicio de sesión, confesiones, respuestas y comentarios (visión completa)
        -   Gestión de usuarios
        -   Gestión de categorías de confesiones
        -   Gestión de la información del sitio web
        -   Desactivar su propia cuenta
    -   Oficial
        -   Estadísticas de historial de inicio de sesión, confesiones, respuestas y comentarios (visión parcial)
        -   Gestión de confesiones de estudiantes
    -   Estudiante
        -   Estadísticas de historial de inicio de sesión, confesiones, respuestas y comentarios (visión básica)
        -   Enviar confesiones
    -   Todos
        -   Comentar una confesión en la página principal
        -   Cuenta
        -   Exportar datos
-   Cuenta
    -   Perfil
    -   Configuración
    -   Cambiar contraseña
-   Página principal con búsqueda
    -   Confesiones
    -   Categorías de confesiones

<h2 id="testing-account">👤 Cuentas predeterminadas para pruebas</h2>

### 👨‍🏫 Administrador

-   Nombre de usuario: alfianchii
-   Contraseña: admin123

### 🧖 Oficial

-   Nombre de usuario: moepoi
-   Contraseña: officer123

### 🧗 Estudiante

-   Nombre de usuario: nata.ardhana
-   Contraseña: student123

<h2 id="demo">🏠 Página de demostración</h2>

Para ver más detalles, visita la [página de demostración](https://alfianxi.my.id).

<h2 id="pre-requisite">💾 Requisitos previos</h2>

<p>A continuación se presentan los requisitos necesarios para instalar y ejecutar la aplicación.</p>

-   PHP 8.2.8 y servidor web (Apache, Lighttpd o Nginx)
-   Base de datos (MariaDB con v11.0.3 o PostgreSQL)
-   Navegador web (Firefox, Safari, Opera o Brave)

<h2 id="installation">💻 Instalación</h2>

<h3 id="develop-yourself">🏃‍♂️ Desarrollar por tu cuenta</h3>
1. Clonar el repositorio

```bash
git clone https://github.com/alfianchii/confess
cd confess
composer install
npm install
cp .env.example .env
```

2. Configuración de la base de datos a través del archivo `.env`

```conf
APP_DEBUG=true
DB_DATABASE=confess
DB_USERNAME=your-username
DB_PASSWORD=your-password
```

3. Migraciones y enlace simbólico

```bash
php artisan key:generate
php artisan storage:link
php artisan migrate --seed
```

4. Iniciar el sitio web

```bash
npm run dev
# Run in different terminal
php artisan serve
```

<h3 id="develop-docker">🐳 Desarrollo con Docker</h3>

-   Clonar el repositorio:

```bash
git clone https://github.com/alfianchii/confess
cd confess
```

-   Copiar el archivo `.env.example` con `cp .env.example .env` y configurar la base de datos:

```conf
APP_DEBUG=true
DB_HOST=mariadb
DB_DATABASE=confess
DB_USERNAME=your-username
DB_PASSWORD=your-password
```

-   Asegúrate de tener Docker instalado y ejecuta:

```bash
docker compose up --build -d
```

-   Instalar dependencias:

```bash
docker compose run --rm composer install
docker compose run --rm npm install
```

-   Configuración de Laravel:

```bash
docker compose run --rm laravel-setup
```

-   Ejecutar localmente:

```bash
docker compose run --rm --service-ports npm run dev
```

-   Páginas
-   -   App: `http://127.0.0.1`
-   -   PhpMyAdmin: `http://127.0.0.1:8888`
-   -   MailHog: `http://127.0.0.1:8025`

<h4 id="docker-commands">🔐 Comandos</h4>

-   Composer
-   -   `docker compose run --rm composer install`
-   -   `docker compose run --rm composer require laravel/breeze --dev`
-   -   Etc.

-   NPM
-   -   `docker compose run --rm npm install`
-   -   `docker compose run --rm --service-ports npm run dev`
-   -   Etc.

-   Artisan
-   -   `docker compose run --rm artisan serve`
-   -   `docker compose run --rm artisan route:list`
-   -   Etc.

<h2 id="production">🌐 Producción</h2>

<h3 id="deployment-docker-vps">🐳 Implementación con Docker (usando un Servidor Privado Virtual)</h3>

-   Clonar el repositorio mediante SSH con `git clone git@github.com:alfianchii/confess` e ir al directorio con el comando `cd confess`.

-   Copiar el archivo `.env.example` a `.env` y realizar la configuración.

```conf
# App
APP_ENV=production
APP_DEBUG=false
APP_URL=127.0.0.1
APP_PORT=8002

# DB
DB_HOST=mariadb
DB_DATABASE=confess
DB_USERNAME=your-vps-username
DB_PASSWORD=your-vps-password
```
-   Construir con el comando `docker compose -f ./docker-compose.prod.yaml up -d --build`.

-   Instalar sus dependencias.

```bash
docker compose -f ./docker-compose.prod.yaml run --rm composer install --optimize-autoloader --no-dev
docker compose -f ./docker-compose.prod.yaml run --rm npm install
```

-   Compilar los activos con el comando Vite.js en Docker: `docker compose -f ./docker-compose.prod.yaml run --rm npm run build`.

-   Realizar la configuración de Laravel con el comando personalizado de Docker existente: `docker compose -f ./docker-compose.prod.yaml run --rm laravel-setup`.

- Configura tu dominio y certificado SSL con la configuración de Nginx:

```nginx
server {
  server_name your-domain.com www.your-domain.com;

  location / {
    proxy_pass http://127.0.0.1:8002;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }

  error_log /var/log/nginx/your-domain_error.log;
  access_log /var/log/nginx/your-domain_access.log;
}
```

- Configurar el certificado SSL con Certbot:

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d your-domain.com -d www.your-domain.com
sudo ln -s /etc/nginx/sites-available/your-domain.com /etc/nginx/sites-enabled/
sudo systemctl reload nginx
```

-   ¡Felicidades! Tu aplicación está lista para ser publicada. Puedes acceder a ella desde tu dominio y con el protocolo HTTPS~

<h2 id="dukungan">💌 Apóyame</h2>

<p>¡Puedes apoyarme en la plataforma Trakteer! Tu apoyo será muy significativo. Por ejemplo, solo darle una estrella a este proyecto ya es muy apreciado~!</p>

<a href="https://trakteer.id/alfianchii/tip" target="_blank"><img id="wse-buttons-preview" src="https://cdn.trakteer.id/images/embed/trbtn-red-5.png" height="40" style="border:0px;height:40px;" alt="Trakteer Me"></a>

<h2 id="kontribusi">🤝 Contribuir</h2>

<p>Las contribuciones, reportes de problemas y solicitudes de funciones son muy apreciadas, ya que esta aplicación está lejos de ser perfecta. ¡No dudes en enviar una solicitud de extracción (pull request) y realizar cambios en este proyecto!</p>

<h2 id="lisensi">📝 Licencia</h2>

Confess es un software de código abierto licenciado bajo la [Licencia MIT](./LICENSE).

<h2 id="pembuat">🧍 Autor</h2>

<p>Confess fue creado por <a href="https://instagram.com/alfianchii">Alfian</a> y <a href="https://instagram.com/nata_ardhana">Surya</a>.</p>
