
## Arquitectura del sistema

### Estilo arquitectónico

El frontend sigue una arquitectura de **componentes reutilizables** propia de React. La aplicación es una **SPA (Single Page Application)**: toda la navegación ocurre en el cliente sin recargar la página, y los datos se obtienen dinámicamente desde la API del backend.

### Estructura del proyecto

```
src/
├── assets/          # Imágenes, íconos y recursos estáticos
├── components/      # Componentes reutilizables de la interfaz
├── hooks/           # Custom hooks de React (lógica reutilizable)
├── pages/           # Páginas principales de la aplicación
├── services/        # Módulos de conexión con la API del backend
├── utils/           # Funciones utilitarias
├── App.css          # Estilos globales de la aplicación
├── App.jsx          # Componente raíz y definición de rutas
├── index.css        # Estilos base
└── main.jsx         # Punto de entrada de la aplicación
```

### Componentes principales

#### `pages/`
Contiene las páginas de la aplicación, cada una asociada a una ruta:

| Página | Descripción |
|--------|-------------|
| `Home` | Página de inicio de la plataforma |
| `Lugares` | Listado de lugares ecoturísticos |
| `Hospedajes` | Listado de hospedajes ecoturísticos |
| `Detalle` | Detalle de un lugar u hospedaje |
| `Mapa` | Mapa interactivo con marcadores |
| `Favoritos` | Lugares guardados por el usuario |
| `Login` | Inicio de sesión |
| `Register` | Registro de nuevo usuario |
| `Perfil` | Ver y editar perfil de usuario |
| `Admin` | Panel de administración |

#### `services/`
Módulos que centralizan las llamadas a la API:

```javascript
// services/api.js — configuración base de Axios
import axios from 'axios';

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Interceptor para agregar el token automáticamente
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

export default api;
```

#### `hooks/`
Custom hooks para lógica reutilizable:

- `useAuth` — manejo del estado de autenticación del usuario.
- `useFavoritos` — lógica de agregar y quitar favoritos.
- `useLugares` — carga y filtrado de lugares.

### Tecnologías utilizadas

| Tecnología | Uso |
|-----------|-----|
| React | Librería principal de interfaz |
| Vite | Herramienta de desarrollo y build |
| React Router | Navegación entre páginas (SPA) |
| Axios | Consumo de la API REST |
| JavaScript (ES6+) | Lenguaje principal |
| CSS | Estilos de la interfaz |
| Node.js / npm | Gestión de dependencias |

### Diagramas del sistema

### Diagrama de arquitectura del sistema

El diagrama de arquitectura del sistema muestra la estructura general de la plataforma EcoTurismoRisaralda, evidenciando la comunicación entre el frontend desarrollado en React, el backend basado en una API REST y la base de datos relacional.

<img width="512" height="603" alt="Diagrama de Arquitectura del Sistema" src="https://github.com/user-attachments/assets/391fa364-36f8-4f5a-b491-0a4f3a0ff942" />

### Diagrama de clases

El diagrama de clases representa la estructura lógica del sistema EcoTurismoRisaralda, mostrando las clases principales, sus atributos, métodos básicos y las relaciones existentes entre ellas.

![WhatsApp Image 2026-02-17 at 10 41 41 AM](https://github.com/user-attachments/assets/e7197503-9d2f-4e72-b070-8ca2c282ab9d)

### Diagrama de despliegue

El diagrama de despliegue muestra la distribución física de la plataforma EcoTurismoRisaralda, indicando cómo los usuarios acceden al sistema a través de un navegador web, la ejecución del frontend y backend en un servidor de aplicaciones y la conexión con el servidor de base de datos.

<img width="842" height="281" alt="Diagrama de Despliegue" src="https://github.com/user-attachments/assets/928d2593-d109-4fa6-bb7b-9fed926590d2" />

### Diagrama de secuencia

El diagrama de secuencia representa el flujo de interacción entre el usuario, el frontend, el backend y la base de datos durante la consulta de información en la plataforma EcoTurismoRisaralda.

<img width="837" height="425" alt="Diagrama de Secuencia" src="https://github.com/user-attachments/assets/0366d705-a6c3-4670-a6f4-0cb7a34b04d5" />