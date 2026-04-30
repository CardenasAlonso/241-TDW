# Gestor de Items - CRUD con Flask y SQL Server

Aplicación web CRUD (Create, Read, Update, Delete) desarrollada con Flask que utiliza SQL Server como base de datos y Tailwind CSS para los estilos.

## Características

✅ Gestión completa de items (Crear, Leer, Actualizar, Eliminar)
✅ Búsqueda de items por nombre
✅ Interfaz responsiva con Tailwind CSS v4
✅ Conexión a SQL Server con pyodbc
✅ Arquitectura escalable siguiendo estándares de Flask
✅ Manejo de errores y validaciones
✅ Configuración por entorno (desarrollo, producción, testing)

## Requisitos Previos

- Python 3.8+
- SQL Server 2016+ (o Azure SQL Database)
- ODBC Driver 17 for SQL Server
- Node.js (para compilar Tailwind CSS)

## Instalación

### 1. Clonar el repositorio

```bash
git clone <repository-url>
cd 241-TDW
```

### 2. Crear entorno virtual

```bash
python3 -m venv venv
```

### 3. Activar entorno virtual

**Windows:**
```bash
.\venv\Scripts\activate
```

**macOS/Linux:**
```bash
source venv/bin/activate
```

### 4. Instalar dependencias de Python

```bash
pip install -r requirements.txt
```

### 5. Configurar variables de entorno

Copiar `.env.example` a `.env` y actualizar con tus credenciales de SQL Server:

```bash
cp .env.example .env
```

Editar `.env` con tu configuración:
```
SQLSERVER_HOST=localhost
SQLSERVER_PORT=1433
SQLSERVER_DATABASE=items_db
SQLSERVER_USER=sa
SQLSERVER_PASSWORD=YourPassword123!
```

### 6. Instalar dependencias de Node.js

```bash
npm install
```

### 7. Compilar CSS con Tailwind

```bash
npm run build
```

O en modo observador (watch):
```bash
npm run watch
```

## Ejecutar la Aplicación

```bash
python app.py
```

La aplicación estará disponible en `http://localhost:5000`

## Estructura del Proyecto

```
241-TDW/
├── app.py                 # Aplicación principal
├── config.py              # Configuraciones por entorno
├── db.py                  # Gestor de base de datos
├── requirements.txt       # Dependencias de Python
├── .env.example          # Ejemplo de variables de entorno
├── .gitignore            # Archivos ignorados por Git
├── package.json          # Dependencias de Node.js
├── tailwind.config.js    # Configuración de Tailwind
├── postcss.config.js     # Configuración de PostCSS
├── input.css             # Archivo de entrada de Tailwind
├── static/
│   └── css/
│       ├── input.css     # Archivo de entrada CSS
│       └── output.css    # CSS compilado
└── templates/
    ├── index.html        # Página principal
    ├── form.html         # Página de edición
    ├── 404.html          # Página de error 404
    └── 500.html          # Página de error 500
```

## Scripts Disponibles

### Python
```bash
python app.py              # Ejecutar la aplicación
```

### Node.js
```bash
npm run build              # Compilar CSS una vez
npm run watch              # Compilar CSS en modo observador
```

## Configuración de SQL Server

Si no tienes SQL Server instalado, puedes:

### Opción 1: Usar SQL Server Express (Gratis)
[Descargar SQL Server Express](https://www.microsoft.com/es-es/sql-server/sql-server-editions-express)

### Opción 2: Usar Docker

```bash
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=YourPassword123!" \
  -p 1433:1433 -d mcr.microsoft.com/mssql/server:2022-latest
```

### Opción 3: Usar Azure SQL Database
[Crear Azure SQL Database](https://azure.microsoft.com/es-es/services/sql-database/)

## Instalación de ODBC Driver

### Windows
[Descargar ODBC Driver 17 for SQL Server](https://www.microsoft.com/download/details.aspx?id=56567)

### macOS
```bash
brew tap microsoft/mssql-release https://github.com/Microsoft/homebrew-mssql-release
brew install mssql-tools
```

### Linux
[Ver documentación oficial](https://docs.microsoft.com/en-us/sql/connect/odbc/linux-mac/installing-the-microsoft-odbc-driver-for-sql-server)

## Desarrollo

### Modo Debug
La aplicación corre en modo debug por defecto en desarrollo:
```bash
FLASK_ENV=development python app.py
```

### Hot Reload de CSS
En otra terminal, ejecuta:
```bash
npm run watch
```

Esto recompilará automáticamente el CSS cuando hagas cambios en `input.css`.

## Producción

Para ejecutar en producción, usa un servidor WSGI como Gunicorn:

```bash
pip install gunicorn
gunicorn app:app
```

## Troubleshooting

### Error: "ODBC Driver 17 for SQL Server" not found
Instala el driver de ODBC según tu sistema operativo (ver sección anterior).

### Error: "Can't open lib 'SQLOLEDB'"
Usa el driver correcto en la connection string: `ODBC Driver 17 for SQL Server`

### Error: Connection refused
Verifica que SQL Server está corriendo y que las credenciales en `.env` son correctas.

## Contribuir

Para contribuir al proyecto, por favor:

1. Fork el repositorio
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## Licencia

Distribuido bajo la licencia MIT. Ver archivo `LICENSE` para más información.

## Contacto

Para consultas o problemas, por favor abre un Issue en el repositorio.

---

**Desarrollado con ❤️ usando Flask y Tailwind CSS**