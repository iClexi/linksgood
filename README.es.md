<p align="right"><a href="README.md">English</a></p>

# Linksgood

Acorta una URL, genera su código QR y consulta la actividad de cada ruta. Puedes crear enlaces sin cuenta. Una sesión iniciada añade historial, gestión de sesiones y acceso a la actividad de los enlaces creados con esa cuenta.

## Crear un enlace y comprobar su destino

### 1. Elegir un alias corto

Selecciona **Corto**, pega una URL pública que controles en **Link de destino** y pulsa **Preview**. Abre **Personalizar alias, título e imagen** y escribe `prueba-local` en **Alias opcional**. Usé `https://example.invalid/demo` con DNS y HTML de vista previa simulados. Esa dirección solo sirve como ejemplo de prueba. Usa una página propia que sea accesible para obtener una vista previa real.

![Formulario corto con el alias de ejemplo, el título detectado y el texto de la vista previa](docs/alias.png)

### 2. Comprobar las dos formas de abrir el enlace

Pulsa **Generar link**. La creación respondió con 201. En una pantalla de 390 px de ancho, el resultado ocupó dos líneas. **Copiar** obtiene el enlace corto, **Ver QR** muestra el código y **PNG** lo descarga. El puerto de la captura pertenecía a un servidor de prueba temporal.

![Resultado móvil con el enlace local completo y las acciones de copia, actividad, QR y PNG](docs/mobile-link.png)

Al leer la descarga de 1024 × 1024 apareció la ruta `/q/s/prueba-local` del servidor local. El enlace copiado usaba `/s/prueba-local`. Una petición HEAD comprobó el destino sin sumar visitas. Una petición GET a cada ruta devolvió 302 con el mismo valor de `Location`. El registro distinguió una visita de tipo `link` y otra de tipo `qr`. El cliente de prueba se detuvo antes de visitar el destino.

### 3. Resolver un conflicto de alias

Intenté crear otro enlace con el mismo alias y un destino distinto. El servidor devolvió 409 y la interfaz mostró `Ese alias ya está en uso.` Otra petición HEAD confirmó que el destino inicial seguía intacto. Elige otro alias para conservar ambos enlaces. La consulta de un alias que nunca se creó devolvió 404.

![Segundo destino y mensaje de alias ocupado junto al botón de envío](docs/alias-conflict.png)

Las capturas corresponden a una sesión sin cuenta con el servidor de la aplicación y un adaptador de almacenamiento SQLite en memoria. La vista previa fue simulada. Las cuentas y la administración quedaron fuera de este recorrido.

### 4. Comprobar la persistencia con PostgreSQL

Una segunda prueba de la API partió de una base vacía en PostgreSQL 17.12. El esquema original creó seis tablas. Tras crear el enlace, la prueba detuvo ambos procesos y reinició el motor. Una conexión nueva encontró la misma fila antes de volver a abrir la aplicación. El alias repetido generó el error `23505` de PostgreSQL y la API respondió con 409. Una consulta posterior devolvió el destino original. Esta prueba también simuló el DNS y el HTML de la dirección de ejemplo.

## Diseño y funciones

- Rutas cortas `/s/<alias>` y rutas legibles `/go/<path>` con alias personalizados.
- Generación de QR en SVG y PNG. Título, descripción e imagen de vista previa editables.
- Redirección directa, sin anuncios intermedios. El creador puede consultar la actividad con la clave de propietario o la sesión correspondiente.
- Historial, lista de sesiones, revocación y panel de administración para usuarios autorizados.
- Interfaz adaptable a teléfono, tableta y escritorio. Anime.js anima la carga, los paneles y las transiciones.

## Privacidad

Cada apertura puede registrar la hora, el origen (`link` o `qr`), la dirección IP que recibe el proxy, el agente de usuario, la página de origen, el idioma y datos básicos de entrega. La actividad permite al creador comprobar el uso y diagnosticar abusos. La redirección directa prescinde de una pantalla intermedia para recoger información de la pantalla, la zona horaria o los sensores. Mantén privadas las claves de propietario.

## Tecnología y estructura

| Componente | Tecnología y archivos |
| --- | --- |
| Interfaz | React, TypeScript, Vite, Lucide React y Anime.js en `frontend/` |
| Recursos compilados y paneles | `public/` |
| Servidor | HTTP de Node.js y TypeScript en `server.ts`, compilado en `dist/server.js` |
| Base de datos | PostgreSQL con `pg` y `sql/schema.sql` |
| Códigos QR | `qrcode` |
| Plantillas de despliegue | `deploy/links.service` y `deploy/007-links.conf` |

## Entorno

Define las variables en el entorno del proceso antes de iniciar Node.js. Esta copia del proyecto carece de `.env.example`. El comando `npm start` no carga por sí solo un archivo de entorno. Conserva las direcciones privadas, secretos, cookies y tokens fuera de Git.

| Variable | Uso | Valor inicial |
| --- | --- | --- |
| `LINKS_DATABASE_URL` | Conexión a PostgreSQL | Obligatoria |
| `LINKS_APP_SECRET` | Secreto aleatorio de 24 caracteres o más para sesiones, claves de propietario y HMAC | Obligatorio |
| `LINKS_PUBLIC_URL` | Base de las URL generadas para enlaces y códigos QR | Dirección local con el puerto configurado |
| `LINKS_PORT` | Puerto HTTP | `9827` |
| `LINKS_SESSION_TTL_SECONDS` | Duración de la sesión | `2592000` |
| `LINKS_PASSWORD_ITERATIONS` | Iteraciones PBKDF2 | `210000` |
| `LINKS_RETENTION_DAYS` | Días de conservación de las visitas | `15` |

## Desarrollo local

Usa Node.js 22 o posterior y una base PostgreSQL exclusiva de prueba. El servidor aplica `sql/schema.sql` al arrancar. Trabaja en un entorno aislado con acceso entrante restringido. El proceso escucha en `0.0.0.0` aunque las URL generadas apunten al equipo local.

```bash
npm ci
npm run check
npm start
```

Abre `http://127.0.0.1:9827/api/health` con el puerto configurado. Comprueba que aparezca `"ok":true` y entra en `/` para crear el primer enlace. `npm run check` comprueba la sintaxis, ejecuta `npm run typecheck` y llama a `npm run build` para compilar el servidor y la interfaz.

## Despliegue y controles

Las plantillas de systemd y del proxy inverso requieren adaptación al servidor. Después de compilar, el despliegue necesita el código, los recursos de `public/`, el servidor de `dist/`, el esquema de `sql/` y las plantillas adaptadas. Proporciona el entorno protegido, reinicia el servicio `links` y comprueba `/api/health`.

El código usa PBKDF2 con sal para las contraseñas y HMAC para las claves de propietario y las sesiones. Valida los destinos de la vista previa, restringe el panel administrativo y envía `Cache-Control: no-store` en la API. El registro de visitas se realiza en el servidor.

## Licencia

El código se puede consultar en GitHub. Este repositorio no incluye una licencia de uso para el proyecto. Acorta solo enlaces que tengas autorización para compartir.
