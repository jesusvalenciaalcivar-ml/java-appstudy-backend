# JavaAppStudy · Backend

API REST de **JavaAppStudy**, una app móvil para aprender Java y otras tecnologías.
La consume la app Android: [javaappstudy-android](https://github.com/jesusvalenciaalcivar-ml/javaappstudy-android).

## Funcionalidades

- Registro e inicio de sesión con **JWT** (el token dura 24 horas) y contraseñas cifradas con **BCrypt**.
- Recuperación de contraseña con un código de 6 dígitos enviado por correo, válido por 15 minutos y de un solo uso.
- Módulos y lecciones por tecnología, con progreso por usuario.
- Glosario de términos.
- Trivias con puntuación por usuario.
- Logros que se reclaman al completar las lecciones de un roadmap.
- Validación de las peticiones y manejo global de excepciones.

## Tecnologías

- Java 17, Spring Boot y Maven
- Spring Security y JWT (jjwt)
- Spring Data JPA / Hibernate y PostgreSQL
- Spring Mail (SMTP)
- Docker (build multi-etapa)

## Estructura

```
src/main/java/com/jesus/java_app_backend/
├── config/       # Configuración de seguridad
├── controller/   # Endpoints REST
├── dto/          # Objetos de entrada y salida
├── entity/       # Entidades JPA
├── exception/    # Excepciones y manejador global
├── repository/   # Repositorios Spring Data
├── security/     # Filtro y utilidades JWT
└── service/      # Lógica de negocio
```

## Endpoints

Las rutas `/api/auth/**` son públicas. Las demás requieren la cabecera `Authorization: Bearer <token>`.

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/api/auth/registro` | Crea una cuenta |
| POST | `/api/auth/login` | Devuelve el token y los datos del usuario |
| POST | `/api/auth/recuperar/solicitar` | Envía el código de recuperación al correo |
| POST | `/api/auth/recuperar/confirmar` | Cambia la contraseña usando el código |
| GET | `/api/usuarios/perfil` | Perfil del usuario autenticado |
| GET | `/api/modulos?stack={stack}` | Módulos de una tecnología |
| GET | `/api/lecciones?moduloId={id}` | Lecciones de un módulo |
| POST | `/api/lecciones/{id}/completar` | Marca una lección como completada |
| DELETE | `/api/lecciones/{id}/completar` | Desmarca una lección |
| GET | `/api/lecciones/progreso?moduloId={id}` | Progreso en un módulo |
| GET | `/api/terminos` | Términos del glosario |
| GET | `/api/trivias` | Trivias con sus opciones |
| POST | `/api/trivias/{id}/responder` | Responde una trivia |
| GET | `/api/trivias/puntuacion` | Puntuación del usuario |
| GET | `/api/logros` | Logros e indicador de cuáles se obtuvieron |
| POST | `/api/logros/{id}/reclamar` | Reclama un logro |

### Ejemplos

Registro (`POST /api/auth/registro`, responde `201 Created`):

```json
{
  "nombre": "Ana",
  "email": "ana@example.com",
  "password": "una-clave-de-ejemplo"
}
```

La contraseña debe tener al menos 8 caracteres.

Inicio de sesión (`POST /api/auth/login`):

```json
{
  "email": "ana@example.com",
  "password": "una-clave-de-ejemplo"
}
```

La respuesta incluye `token` y `usuario`.

Otros cuerpos de petición:

| Ruta | Campos |
|---|---|
| `/api/auth/recuperar/solicitar` | `email` |
| `/api/auth/recuperar/confirmar` | `email`, `codigo`, `nuevaPassword` |
| `/api/trivias/{id}/responder` | `opcionId` |

## Cómo ejecutarlo

### Requisitos

- JDK 17 o superior (o Docker)
- Una base de datos PostgreSQL con el esquema ya creado
- Una cuenta de Gmail con contraseña de aplicación, para enviar los códigos

> **Sobre la base de datos:** Hibernate está en modo `validate`, así que **no crea las tablas**, y este repositorio todavía no incluye el script SQL del esquema ni los datos iniciales. Las tablas esperadas son las que definen las clases de `entity/`.

### Variables de entorno

| Variable | Descripción |
|---|---|
| `SPRING_DATASOURCE_URL` | URL JDBC de tu base de datos. Reemplaza la de `application.properties` |
| `DB_USERNAME` | Usuario de la base de datos |
| `DB_PASSWORD` | Contraseña de la base de datos |
| `JWT_SECRET` | Clave para firmar los tokens, de al menos 32 caracteres |
| `MAIL_USERNAME` | Correo que envía los códigos |
| `MAIL_APP_PASSWORD` | Contraseña de aplicación de ese correo |
| `PORT` | Opcional. Puerto del servidor (por defecto `8080`) |

Para desarrollo local, puedes poner las credenciales en un archivo `.env` en la raíz (está en `.gitignore`).
Define `SPRING_DATASOURCE_URL` como variable de entorno del sistema.

### Con Maven

```bash
./mvnw spring-boot:run
```

En Windows: `.\mvnw.cmd spring-boot:run`

### Con Docker

El archivo que pases con `--env-file` debe incluir todas las variables obligatorias, con líneas `CLAVE=valor` sin comillas.

```bash
docker build -t javaappstudy-backend .
```

```bash
docker run --env-file .env -p 8080:8080 javaappstudy-backend
```

## Autor

Jesús Alcivar · [GitHub](https://github.com/jesusvalenciaalcivar-ml)
