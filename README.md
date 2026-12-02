# Curso

App Android (Kotlin) de un curso dividido en **3 unidades**. Cada unidad tiene **3 recursos**: introducción, video y parcial. Incluye registro e inicio de sesión, roles de estudiante y administrador, progreso por unidades desbloqueables, un panel de administración y la generación de un certificado al terminar.

**Todos los datos viven en memoria**: no usa base de datos ni servidor, así que al cerrar la app se pierden los cambios (usuarios nuevos, progreso y notas).

## Características

- Registro e inicio de sesión de usuarios.
- Roles de estudiante y administrador, con progreso por unidades desbloqueables.
- 3 unidades, cada una con introducción, video y parcial.
- Reproducción de videos (YouTube o enlaces directos `.mp4`/`.webm`) con pantalla completa.
- Parcial con 3 preguntas por unidad.
- Panel de administración.
- Generación de certificado y pantalla de agradecimientos.
- Datos en memoria, sin base de datos.

## Contenido del curso

| Unidad | Recursos                       | Preguntas del parcial |
|--------|--------------------------------|-----------------------|
| 1      | Introducción · Video · Parcial | 3                     |
| 2      | Introducción · Video · Parcial | 3                     |
| 3      | Introducción · Video · Parcial | 3                     |

## Flujo de la app

```
Login / Registro → Unidades → Introducción → Video → Parcial → ... → Certificado → Agradecimientos
```

## Estructura del proyecto

```

PantillasUnidades/
├── UnidadesActivity.kt          # Lista de unidades
├── UnidadesAdapter.kt           # Adaptador de la lista de unidades
├── UnidadIntroActivity.kt       # Introducción de la unidad
├── UnidadVideoActivity.kt       # Video de la unidad
├── ParcialActivity.kt           # Parcial de la unidad
├── PreguntasParcialAdapter.kt   # Adaptador de las preguntas del parcial
├── Pregunta.kt                  # Modelo de pregunta
├── UnidadCompleta.kt            # Modelo de unidad
└── AdministracionMemoria.kt     # Datos del curso en memoria
unidades/
│  unidades.kt                  # Lista de unidades (RecyclerView) con bloqueo según el progreso
│  agradecimientos.kt           # Pantalla de agradecimientos
usuarios/
│   ├── Login.kt                     # Login de usuario
│   ├── Registro.kt
│   └── Usuario.kt                   # Modelo de usuario
├── MainActivity.kt
├── LoginP.kt                        # Login para administradores
├── Administracion.kt                # Panel de administración
├── Generarcertificado.kt            # Generación del certificado
├── PreguntasAdapter.kt
└── RepositorioUsuarios.kt           # Usuarios de prueba y registros en memoria
```

## Datos en memoria

- Las unidades, videos y preguntas se definen en el código (`AdministracionMemoria`).
- Los usuarios se guardan en `RepositorioUsuarios`, que carga unos usuarios de prueba al iniciar.
- Si cierras la app, se pierden los usuarios nuevos, el progreso y las notas.
- Para cambiar el contenido hay que editar el código y volver a compilar.

## Usuarios de prueba

Al iniciar la app se cargan estos usuarios en memoria. Son solo datos de demostración.

| Rol           | Correo            | Contraseña | Curso    | Estado inicial                                                 |
|---------------|-------------------|------------|----------|----------------------------------------------------------------|
| Administrador | admin@correo.com  | admin123   | -        | Acceso al panel de administración                              |
| Administrador | admin2@correo.com | admin456   | -        | Acceso al panel de administración                              |
| Estudiante    | maria@correo.com  | maria123   | Grado 5  | Solo la unidad 0 desbloqueada                                  |
| Estudiante    | carlos@correo.com | carlos123  | Grado 8  | Unidad 0 aprobada; unidades 0 y 1 abiertas                     |
| Estudiante    | laura@correo.com  | laura123   | Grado 11 | Unidades 0 y 1 aprobadas; 0, 1 y 2 abiertas (falta la última)  |

> Son credenciales de demostración.

## Progreso por unidades

- Cada usuario tiene `unidadesDesbloqueadas` y `ultimaUnidadCompletada`.
- Un usuario nuevo empieza con solo la unidad 0 desbloqueada.
- Al aprobar el parcial de una unidad se desbloquea la siguiente.
- Al aprobar la última unidad se puede generar el certificado.
- Los correos se guardan en minúsculas, por lo que el login no distingue mayúsculas en el email.

## `UnidadVideoActivity`

Recibe estos extras por `Intent`:

| Clave       | Tipo   | Descripción         |
|-------------|--------|---------------------|
| `titulo`    | String | Título de la unidad |
| `video_url` | String | Enlace del video    |
| `unidad_id` | String | ID de la unidad     |
| `order`     | Int    | Orden de la unidad  |

Algunos videos de YouTube no permiten ser incrustados y pueden mostrar "video no disponible".

## Requisitos

- Android Studio 
- Android SDK 28/35
- Permiso `INTERNET` en el `AndroidManifest.xml`

## Cómo ejecutarlo

1. Clona el repositorio:
   ```bash
   git clone https://github.com/Andresdroid2/Curso.git
   ```
2. Ábrelo en Android Studio y espera la sincronización de Gradle.
3. Conecta un dispositivo o inicia un emulador.
4. Pulsa **Run**.
5. Inicia sesión con alguno de los [usuarios de prueba](#usuarios-de-prueba).

## Autor

Andresdroid2 · [GitHub](https://github.com/Andresdroid2)