![FreelaTracker — Gestión de propuestas freelance por AnduxTech](./freelatracker-banner.webp)

<p align="center"><a href="./README.md">English</a> · <strong>Español</strong></p>

# FreelaTracker

**Organiza tus oportunidades freelance, desde la primera propuesta hasta la decisión final.**

FreelaTracker es un panel web de uso personal desarrollado bajo [AnduxTech](https://github.com/AnduxTech) para hacer seguimiento a propuestas enviadas mediante plataformas freelance como Workana y Freelancer. Centraliza el registro de propuestas, sus estados e indicadores básicos de desempeño.

El proyecto responde a un problema práctico: gestionar múltiples postulaciones sin perder de vista los clientes, las ofertas, el seguimiento y los resultados.

## Funcionalidades

- Registro y autenticación de usuarios independientes de las plataformas freelance.
- Registro de propuestas con cliente, plataforma, título del proyecto, enlace a la publicación, monto ofertado, moneda, estado y notas internas.
- Gestión de propuestas y tabla asociada al usuario autenticado, según la documentación del proyecto.
- Seguimiento de estados: borrador, enviada, en negociación, aceptada y rechazada.
- Indicadores básicos: total de propuestas, aceptadas, rechazadas, pendientes y tasa de cierre.
- Interfaz web oscura y compacta, diseñada para el uso cotidiano.

El proyecto permite registrar propuestas manualmente; no se afirma que tenga integración con las API de las plataformas ni que envíe propuestas automáticamente.

## Interfaz

El [directorio de capturas](./docs/screenshots) contiene vistas del panel existente: inicio de sesión, formulario de propuestas, tabla e indicadores de resumen. Estas imágenes pueden conservar la identidad anterior de AnduX Dev.

## Stack tecnológico

| Capa | Tecnología |
| --- | --- |
| Backend | Python · FastAPI |
| Frontend | HTML · CSS |
| Capa de datos | SQLAlchemy |
| Esquemas de solicitud y respuesta | Pydantic |
| Base de datos de desarrollo | SQLite |
| Configuración PostgreSQL | Neon |
| Autenticación | Tokens de acceso JWT y revocación |
| Servidor ASGI | Uvicorn |

## Estructura del proyecto

```text
freelatracker/
├── .github/workflows/   # Configuración de flujos de GitHub
├── app/
│   ├── main.py          # Punto de entrada de FastAPI
│   ├── config.py        # Configuración de la aplicación
│   ├── database.py      # Motor de base de datos y sesiones
│   ├── models.py        # Modelos ORM
│   ├── schemas.py       # Esquemas Pydantic
│   ├── auth.py          # Lógica de autenticación
│   ├── routers/
│   │   ├── auth.py      # Rutas de cuentas y autenticación
│   │   └── proposals.py # Rutas de propuestas y estadísticas
│   └── static/
│       ├── index.html   # Interfaz del panel
│       └── styles.css   # Estilos del panel
├── docs/screenshots/    # Capturas de la interfaz
├── migrations/          # Archivos de migración
├── tests/               # Archivos de pruebas
├── .env.example         # Ejemplo de configuración
├── requirements.txt     # Dependencias de Python
└── test_db.py           # Script de prueba de base de datos
```

Tablas principales documentadas en el proyecto original: `users`, `proposals` y `revoked_tokens`.

## Ejecutar en local

La siguiente configuración sigue la documentación de desarrollo existente. Se requiere Python, pip y Git.

### 1. Clonar el repositorio

```bash
git clone https://github.com/AnduX100/freelatracker.git
cd freelatracker
```

### 2. Crear y activar un entorno virtual

Windows (PowerShell):

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

Linux o macOS:

```bash
python -m venv venv
source venv/bin/activate
```

### 3. Instalar dependencias

```bash
python -m pip install -r requirements.txt
```

### 4. Configurar el entorno

Windows (PowerShell):

```powershell
Copy-Item .env.example .env
```

Linux o macOS:

```bash
cp .env.example .env
```

Revisa la configuración del archivo local `.env` antes de ejecutar la aplicación. La configuración de desarrollo documentada utiliza SQLite.

### 5. Iniciar la aplicación

```bash
uvicorn app.main:app --reload
```

Abre [http://127.0.0.1:8000](http://127.0.0.1:8000) en tu navegador.

## Configuración de PostgreSQL

El repositorio documenta una configuración alternativa para pruebas o producción mediante PostgreSQL en Neon. Estas instrucciones describen la configuración, no confirman que exista un despliegue público activo.

1. Crea una base de datos PostgreSQL y obtén su cadena de conexión.
2. Configura las variables de entorno localmente. Ejemplo para PowerShell:

```powershell
$env:FREELATRACKER_ENV = "prod"
$env:FREELATRACKER_SECRET_KEY = "<reemplazar-por-una-clave-aleatoria-larga>"
$env:FREELATRACKER_DATABASE_URL = "postgresql+psycopg2://USER:PASS@HOST/dbname"
$env:FREELATRACKER_AUTO_CREATE_TABLES = "false"
```

3. Revisa los scripts de base de datos en [migrations](./migrations) y aplica el esquema correspondiente antes de iniciar el servidor con la creación automática de tablas deshabilitada. El esquema documentado incluye `users`, `proposals` y `revoked_tokens`.
4. Para validar la configuración localmente, ejecuta:

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Utiliza los parámetros de conexión exigidos por el proveedor de base de datos, incluyendo la configuración TLS. Mantén las credenciales fuera del control de versiones. Antes de exponer la aplicación públicamente, revisa la autenticación, los controles de acceso, la base de datos y el despliegue mediante HTTPS.

## Seguridad y estado del proyecto

- Utiliza una contraseña propia de la aplicación, no tu contraseña real de Workana o Freelancer.
- No publiques credenciales activas, tokens, archivos de entorno privados ni bases de datos con información real de usuarios o clientes.
- Revisa las bases SQLite versionadas y el historial del repositorio antes de compartir o desplegar el proyecto; utiliza datos ficticios para demostraciones.

FreelaTracker es un proyecto personal de portafolio en desarrollo. La presencia de [pruebas](./tests) y [flujos de trabajo](./.github/workflows) no demuestra por sí sola que las pruebas estén aprobadas actualmente ni que la aplicación haya superado una revisión de seguridad. No se ha confirmado una demostración pública.

## Hoja de ruta

Mejoras previstas en el proyecto original:

- [ ] Filtros por rango de fechas y plataforma.
- [ ] Exportación a CSV y Excel.
- [ ] Etiquetas por tipo de proyecto.
- [ ] Gráficas e indicadores ampliados del panel.
- [ ] Interfaz disponible en inglés y español.

Estas funcionalidades están previstas, no se presentan como implementadas.

## Licencia

La documentación original indica que la licencia prevista es MIT. Es necesario confirmar la existencia de un archivo de licencia independiente antes de confiar en esos términos.

## Autor

**Jorge Alejandro Marín Gallego** (Alejandro Marín) · Colombia  
Fundador de [AnduxTech](https://github.com/AnduxTech).

[Perfil de GitHub](https://github.com/AnduX100) · [AnduxTech](https://github.com/AnduxTech)

<p align="center"><sub>AnduxTech · From Circuits to Code.</sub></p>
