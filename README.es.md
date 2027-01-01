<p align="right"><a href="README.md">English</a></p>

# Linksgood

Con Linksgood puedes acortar una URL, generar un código QR y ver por qué vía se abrió el enlace. Probé las dos rutas y luego intenté volver a usar el mismo alias con otro destino. La prueba final consistió en reiniciar la base de datos y verificar qué enlace seguía guardado.

## Principios del producto

- **Rapidez.** Crear un enlace debe requerir pocos pasos.
- **Sin anuncios intermedios.** El enlace redirige al destino.
- **Sin página de rastreo previa.** La redirección no muestra una pantalla intermedia para identificar el navegador.
- **Actividad visible.** Quien creó el enlace puede revisar las solicitudes registradas en el servidor.
- **Cuenta opcional.** El acceso añade historial y gestión. El flujo principal está disponible para invitados.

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

Para descartar que el resultado viniera de la memoria del proceso, consulté la fila desde una conexión nueva antes de volver a abrir la aplicación.

| Momento | Respuesta de la API | Lectura de PostgreSQL |
| --- | --- | --- |
| Alta de `prueba-local` | 201 | Una fila activa con el destino original. |
| Tras reiniciar la base de datos | Aplicación aún detenida | La misma fila, con el mismo identificador y la misma fecha. |
| Intento de reasignar el alias | 409 | Una fila. La restricción `UNIQUE (alias_path)` rechazó el cambio. |

## Funciones

- Enlaces cortos en `/s/<alias>`.
- Rutas largas legibles en `/go/<path>`.
- Alias personalizados.
- Generación de códigos QR en SVG y PNG.
- Lectura de metadatos con validación de las URL de vista previa.
- Título, descripción e imagen de vista previa editables.

- Si usas la aplicación como invitado, conserva en privado la clave de propietario que permite consultar la actividad.

- Historial para usuarios que han iniciado sesión.
- Acceso a la actividad de enlaces asociados a la cuenta.
- Lista de sesiones y posibilidad de revocarlas.
- Panel de administración de enlaces, visitas y usuarios.
- Redirección directa para enlaces y códigos QR.
- Retención de visitas configurada mediante el entorno.
- Interfaz adaptable a móviles, tabletas y escritorio.
- Animaciones con Anime.js en la carga, los controles y los paneles de actividad.

## Privacidad

El registro de actividad se realiza en el servidor. La redirección prescinde de una pantalla intermedia que consulte el tamaño de pantalla, la zona horaria o los sensores del visitante.

### Datos que puede incluir cada visita

- Hora de la visita.
- Origen de la apertura, `link` o `qr`.
- IP pública recibida por el proxy.
- Agente de usuario.
- Referente de la solicitud.
- Idioma aceptado.
- Metadatos básicos de entrega del servidor y del proxy.

## Tecnología y archivos

| Componente | Dónde revisarlo |
| --- | --- |
| Interfaz adaptable con React, TypeScript, Vite, Lucide React y Anime.js | [Aplicación](frontend/main.tsx) y [estilos](frontend/styles.css) |
| Recursos compilados y paneles de cuenta, administración y actividad | [Directorio público](public/) |
| Servidor HTTP de Node.js y generación de QR con `qrcode` | [Fuente](server.ts) y salida local de compilación `dist/server.js` |
| PostgreSQL con `pg` | [Esquema de la base de datos](sql/schema.sql) |
| Servicio y proxy inverso | [Plantilla de systemd](deploy/links.service) y [configuración del proxy](deploy/007-links.conf) |

## Estructura del proyecto

```text
linksgood/
├── frontend/
│   ├── main.tsx       # Aplicación React
│   └── styles.css     # Estilos de origen
├── public/
│   ├── app.js         # Interfaz compilada
│   ├── styles.css     # CSS compilado
│   ├── account.js     # Panel de cuenta
│   ├── admin.js       # Panel de administración
│   ├── stats.js       # Panel de actividad
│   └── anime.esm.min.js
├── sql/
│   └── schema.sql
├── deploy/
│   ├── links.service
│   └── 007-links.conf
├── server.ts          # Fuente del servidor
├── dist/server.js     # Servidor compilado
└── README.md
```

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

### Comandos del proyecto

```bash
npm run build
npm run typecheck
npm run check
npm start
```

## Despliegue y controles

El proyecto incluye plantillas de systemd y de proxy inverso que deben adaptarse al servidor de destino.

1. Compilar la aplicación.
2. Transferir las fuentes, los recursos de `public/`, el servidor en `dist/`, el esquema de `sql/` y las plantillas adaptadas.
3. Proporcionar las variables de entorno en un archivo protegido.
4. Reiniciar el servicio `links`.
5. Comprobar la respuesta de `/api/health`.

## Notas de seguridad

El código usa PBKDF2 con sal para las contraseñas y HMAC para las claves de propietario y las sesiones. Valida los destinos de la vista previa, restringe el panel administrativo y envía `Cache-Control: no-store` en la API. La prueba de los enlaces usó un entorno local con datos de ejemplo. No se evaluaron las cuentas ni el despliegue externo.

## Licencia

El código se puede consultar en GitHub. Este repositorio no incluye una licencia de uso para el proyecto. Acorta solo enlaces que tengas autorización para compartir.
