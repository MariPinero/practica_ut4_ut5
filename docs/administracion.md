# Administración del servidor de Náutica Bahía

# Documentación de administración - Náutica Bahía

## 1. Descripción del sistema

El sistema está formado por dos contenedores Docker gestionados mediante Docker Compose:

- **web-pinero:** servidor web Nginx encargado de publicar los dos sitios web de Náutica Bahía.

- **sftp-pinero:** servidor SFTP encargado de permitir la actualización de los archivos de cada sitio web de forma segura.

Los dos contenedores comparten las carpetas de los sitios web, de manera que los archivos actualizados mediante SFTP están disponibles directamente en Nginx.

### Sitios web y puertos

| Servicio | Puerto anfitrión | Puerto contenedor |
|---|---:|---:|
| HTTP | 8090 | 80 |
| HTTPS | 8453 | 443 |
| SFTP | 2222 | 22 |

Los sitios web configurados son:

- Náutica Bahía: https://nautica.local:8453

- Tienda: http://tienda.local:8090

### Esquema del sistema

```
            Navegador web
                  |
          HTTP / HTTPS
           8090 / 8453
                  |
             web-pinero
               Nginx
                  |
       +----------+----------+
       |                     |
  sites/nautica         sites/tienda
       |                     |
       +----------+----------+
                  |
            sftp-pinero
                  |
              SFTP 2222
                  |
          Usuarios SFTP
       webnautica / webtienda
```

## 2. Configuración del sistema

Los principales archivos y directorios de configuración son:

- `docker-compose.yml`: define los contenedores, los puertos, las carpetas compartidas y los usuarios SFTP.

- `nginx/conf.d/sitios.conf`: contiene la configuración de los sitios virtuales, HTTPS, redirecciones y autenticación.

- `nginx/certs/`: contiene el certificado y su clave privada.

- `nginx/auth/`: contiene el archivo de autenticación de la zona privada.

- `ssh-keys/`: contiene las claves SSH.

- `sites/`: contiene los archivos de las páginas web.

Para comprobar que la configuración de Nginx es correcta:

```
docker exec web-$ALUMNO nginx -t
```

Para recargar la configuración sin detener el servidor:

```
docker exec web-$ALUMNO nginx -s reload
```

Para aplicar los cambios realizados en docker-compose.yml:

```
docker compose up -d
```

Para comprobar el estado de los contenedores:

```
docker compose ps
```

## 3. Sitios web y certificado

- `nautica.local`: sitio corporativo que utiliza HTTPS.

- `tienda.local`: tienda que utiliza HTTP.

El certificado de Náutica es autofirmado y se encuentra en `nginx/certs/nautica.crt`. Su clave privada se encuentra en `nginx/certs/nautica.key`.

- Nombre del certificado: nautica.local.
- Fecha de emisión: 05/12/2026.
- Fecha de caducidad: 05/12/2027.

Para renovarlo, se generaría un nuevo certificado mediante OpenSSL antes de su caducidad, se sustituirían los archivos correspondientes y se comprobaría y recargaría la configuración de Nginx.

## 4. Medidas de seguridad aplicadas

- **HTTPS y redirección:** el sitio de Náutica redirige las peticiones HTTP a HTTPS.

- **Versión oculta:** se utiliza `server_tokens off` para ocultar la versión de Nginx.

- **Sitio por defecto:** rechaza las peticiones a dominios no configurados mediante el código 444.

- **Zona privada:** el directorio `/admin/` está protegido mediante autenticación básica y HTTPS.

- **SFTP:** acceso únicamente mediante clave SSH, sin contraseña y con usuarios enjaulados en sus directorios.

- **Protección de credenciales:** se utiliza `.gitignore` para evitar subir a GitHub las claves privadas y los archivos que contienen contraseñas.

## 5. Registros y monitorización

Los registros de acceso y de errores de Nginx se encuentran en la carpeta `logs/`, separados por cada sitio web.

Para analizar estos registros se utiliza GoAccess, que permite visualizar las peticiones realizadas y los códigos de estado HTTP.

Los registros del servidor SFTP se consultan mediante:

```
docker compose logs sftp
```

Se propone revisar diariamente los registros para detectar errores del servidor, intentos de acceso no autorizado a la zona privada e intentos fallidos de autenticación en SFTP.

## 6. Problemas encontrados y soluciones

- **Error al ejecutar GoAccess:** Git Bash convertía automáticamente las rutas de Linux a rutas de Windows. Tras consultar con ChatGPT, se solucionó utilizando `MSYS_NO_PATHCONV=1` y sustituyendo `pwd` por `pwd -W`.

- **Error al subir archivos mediante SFTP:** al ejecutar el comando `put`, no se encontraba el archivo `index.html`. Se solucionó colocando el archivo en la carpeta principal del proyecto, desde la que se había iniciado la conexión SFTP.

## 7. Requisitos para producción real

Para llevar este sistema a un entorno de producción real sería necesario:

- **Certificado:** utilizar un certificado emitido por una autoridad de certificación (CA) de confianza.

- **Dominio y DNS:** registrar un dominio público y configurar los registros DNS para que apunten al servidor.

- **Cortafuegos:** permitir únicamente las conexiones a los puertos necesarios para el funcionamiento de los servicios.

- **Copias de seguridad:** realizar copias periódicas de los archivos de las webs y de la configuración del servidor.