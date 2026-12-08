# Taller de Base de Datos: Integración NoSQL (MongoDB + Redis)

Aplicación web desarrollada en **Streamlit** para consultar y cruzar datos provenientes de dos motores NoSQL:

- **MongoDB:** reportes de felicidad mundial (*World Happiness Report*, 2015–2019).
- **Redis:** encuestas de salud mental (*Mental Health Dataset*) almacenadas como estructuras *hash*.

---

## Tabla de contenidos

- [Funcionalidades](#funcionalidades)
- [Requisitos previos](#requisitos-previos)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Instalación](#instalación)
- [Carga de datos](#carga-de-datos)
- [Ejecución](#ejecución)
- [Configuración](#configuración)
- [Solución de problemas](#solución-de-problemas)

---

## Funcionalidades

La aplicación (`aplicacion.py`) está organizada en cinco secciones principales para facilitar la exploración y evaluación de los datos:

1. **Presentación del proyecto:** vista general de la arquitectura y verificación en tiempo real del estado de conexión con ambas bases.
2. **Consultas en MongoDB:** cálculo del promedio global de felicidad, listado de países con puntaje superior a 7.5, ranking de los 10 países con mayor PIB per cápita y evolución histórica de Chile.
3. **Consultas en Redis:** análisis de la tasa de tratamiento según ocupación, relación entre encierro y niveles de estrés, top 5 de países con mayor participación e identificación de casos críticos.
4. **Análisis cruzado (MongoDB + Redis):** gráfico de dispersión que cruza el puntaje de felicidad con el porcentaje de estrés creciente por país.
5. **Código fuente:** sección de referencia que expone las consultas implementadas en cada motor.

---

## Requisitos previos

Para levantar el entorno de manera local necesitarás tener instalado lo siguiente:

- **Python:** versión 3.10 o superior (se recomienda 3.12).
- **MongoDB:** servidor en ejecución en `localhost:27017` junto con [MongoDB Database Tools](https://www.mongodb.com/try/download/database-tools) (`mongoimport`) disponible en el `PATH` del sistema.
- **Redis:** servidor en ejecución en `localhost:6379`.

---

## Estructura del proyecto

```text
.
├── aplicacion.py                          # Aplicación principal (Streamlit)
├── README.md                              # Documentación del proyecto
├── World Happiness Reporty/               # Datasets CSV de felicidad mundial
│   ├── 2015.csv
│   ├── 2016.csv
│   ├── 2017.csv
│   ├── 2018.csv
│   └── 2019.csv
├── scrips_de_redis/
│   ├── Mental Health Dataset.csv          # Dataset de salud mental
│   ├── scrib subir datos redis.py         # Script de ingesta hacia Redis
│   └── ...                                # Scripts de consultas y gráficos
├── script_de_mongo/                       # Consultas independientes para MongoDB
└── mongo_redis_consultas/                 # Consultas cruzadas de ejemplo
```

> **Nota:** Algunos directorios y archivos conservan sus nombres originales (`World Happiness Reporty`, `scrips_de_redis`, `scrib subir datos redis.py`) para evitar romper las rutas internas referenciadas en el código.

---

## Instalación

1. Abre una terminal en la carpeta raíz del proyecto.
2. Crea y activa un entorno virtual para aislar las dependencias:

   - **Windows (PowerShell):**
     ```powershell
     python -m venv .venv
     .\.venv\Scripts\Activate.ps1
     ```
   - **Windows (CMD):**
     ```bat
     python -m venv .venv
     .venv\Scripts\activate.bat
     ```
   - **Linux / macOS:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```

3. Instala las librerías necesarias:

   ```bash
   pip install streamlit pymongo redis plotly
   ```

---

## Carga de datos

Antes de iniciar la interfaz web, asegúrate de que ambos servicios estén activos y poblados con sus respectivos conjuntos de datos.

### 1. Verificar servicios activos

Ejecuta estos comandos para confirmar que tanto MongoDB como Redis responden correctamente:

```bash
mongosh --eval "db.runCommand({ ping: 1 })"
redis-cli ping
```

### 2. Importar datos en MongoDB

La aplicación busca la base de datos `añosdeinvestigacion` con una colección por cada año (`2015` a `2019`). Desde la raíz del proyecto, carga cada archivo CSV:

```bash
mongoimport --db añosdeinvestigacion --collection 2015 --type csv --headerline --file "World Happiness Reporty/2015.csv"
mongoimport --db añosdeinvestigacion --collection 2016 --type csv --headerline --file "World Happiness Reporty/2016.csv"
mongoimport --db añosdeinvestigacion --collection 2017 --type csv --headerline --file "World Happiness Reporty/2017.csv"
mongoimport --db añosdeinvestigacion --collection 2018 --type csv --headerline --file "World Happiness Reporty/2018.csv"
mongoimport --db añosdeinvestigacion --collection 2019 --type csv --headerline --file "World Happiness Reporty/2019.csv"
```

### 3. Importar datos en Redis

Ejecuta el script de carga para procesar `Mental Health Dataset.csv` e insertar cada fila como un *hash* bajo el formato de clave `encuesta:<id>`:

```bash
python "scrips_de_redis/scrib subir datos redis.py"
```

Al terminar, la consola confirmará la cantidad total de encuestas almacenadas en memoria.

---

## Ejecución

Con los servicios levantados y los datos importados, inicia la aplicación desde la raíz del proyecto:

```bash
streamlit run aplicacion.py
```

Abre en tu navegador la dirección local que indique la terminal (por defecto `http://localhost:8501`).

---

## Configuración

Los parámetros de conexión se encuentran definidos directamente en `aplicacion.py`:

| Servicio | URI / Host | Puerto | Base de datos |
| :--- | :--- | :--- | :--- |
| **MongoDB** | `mongodb://localhost:27017/` | `27017` | `añosdeinvestigacion` |
| **Redis** | `localhost` | `6379` | `0` |

Si trabajas con puertos distintos o credenciales personalizadas, actualiza estas constantes en el archivo principal antes de correr la app.

---

## Solución de problemas

| Síntoma | Causa probable | Solución |
| :--- | :--- | :--- |
| **Error de conexión a MongoDB** | El servicio está detenido o la base no existe. | Inicia el servicio `mongod` y verifica que existan las colecciones `2015`–`2019` en `añosdeinvestigacion`. |
| **Datos vacíos en MongoDB** | Nombres de colección incorrectos. | Revisa que las colecciones se llamen exactamente `2015`, `2016`, `2017`, `2018` y `2019`. |
| **Error al cargar datos de Redis** | El servidor está apagado o la base está vacía. | Verifica con `redis-cli DBSIZE` si hay claves cargadas o vuelve a ejecutar `scrib subir datos redis.py`. |
| **`ModuleNotFoundError`** | Las dependencias se instalaron fuera del entorno activo. | Activa tu entorno virtual y ejecuta `pip install streamlit pymongo redis plotly`. |
| **Datos desactualizados en pantalla** | Caché persistente de Streamlit (`@st.cache_data`). | Utiliza los botones **Limpiar Cache** o **Reconectar** disponibles en la barra lateral. |

---

## Notas adicionales

Los directorios `script_de_mongo/`, `scrips_de_redis/` y `mongo_redis_consultas/` reúnen scripts independientes que puedes ejecutar por separado para probar consultas puntuales fuera de la aplicación web.
