## Instalación y configuración

> Esta guía es para ejecución **local** en ambiente de desarrollo. El proyecto ya se encuentra desplegado en producción.

### Requisitos previos

| Herramienta | Versión recomendada |
|-------------|---------------------|
| Node.js | >= 18.x |
| npm | >= 9.x |

> El backend debe estar corriendo antes de iniciar el frontend. Consulte el repositorio del backend para su configuración.

### 1. Clonar el repositorio

```bash
git clone <https://github.com/AlejandroBravoDev/ecoTurismoFrontend.git>
cd ecoturismorisaralda-frontend
```

### 2. Configuración del Frontend (React)

#### 2.1 Instalar dependencias

```bash
npm install
```

> - `npm install` solo se ejecuta:
> - La primera vez que se clona el proyecto.
> - Cuando se eliminan las carpetas `node_modules`.
> - Cuando se agregan nuevas dependencias.

#### 3.2 Configurar el entorno

Copie el archivo de ejemplo y configúrelo con la URL del backend:

```bash
cp .env.example .env
```

```env
VITE_API_URL=http://localhost:8000/api
```

#### 3.3 Iniciar el servidor frontend

```bash
npm run dev
```

Frontend disponible en: `http://localhost:5173`

### 4. Flujo de ejecución correcto

```
Terminal 1 — Backend (debe estar activo primero)
────────────────────────────────────────────────
cd ecoturismorisaralda-backend
php artisan serve → http://localhost:8000

Terminal 2 — Frontend
──────────────────────
cd ecoturismorisaralda-frontend
npm run dev → http://localhost:5173
```

Abra `http://localhost:5173` en su navegador.

### 5. Consideraciones importantes

- El backend debe estar activo para que el frontend funcione correctamente.
- Si hay errores de conexión con la API, verifique que `VITE_API_URL` apunta a la URL correcta del backend.
- Si hay errores de dependencias, ejecute `npm install` nuevamente.
