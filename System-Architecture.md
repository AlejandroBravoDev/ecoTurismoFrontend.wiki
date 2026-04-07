## System Architecture

### Architectural Style

The frontend follows a **reusable component** architecture inherent to React. The application is a **SPA (Single Page Application)**: all navigation occurs client-side without full page reloads, and data is fetched dynamically from the backend API.

### Project Structure

```
src/
├── assets/          # Images, icons, and static resources
├── components/      # Reusable UI components
├── hooks/           # Custom React hooks (reusable logic)
├── pages/           # Main application pages
├── services/        # Backend API integration modules
├── utils/           # Utility functions
├── App.css          # Global application styles
├── App.jsx          # Root component and route definitions
├── index.css        # Base styles
└── main.jsx         # Application entry point
```

### Main Components

#### `pages/`
Contains the application's pages, each associated with a route:

| Page | Description |
|------|-------------|
| `Home` | Platform landing page |
| `Lugares` | Ecotourism locations listing |
| `Hospedajes` | Ecotourism accommodations listing |
| `Detalle` | Detail view for a location or accommodation |
| `Mapa` | Interactive map with markers |
| `Favoritos` | Locations saved by the user |
| `Login` | User login |
| `Register` | New user registration |
| `Perfil` | View and edit user profile |
| `Admin` | Administration panel |

#### `services/`
Modules that centralize API calls:

```javascript
// services/api.js — base Axios configuration
import axios from 'axios';

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Interceptor to automatically attach the auth token
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

export default api;
```

#### `hooks/`
Custom hooks for reusable logic:

- `useAuth` — manages user authentication state.
- `useFavoritos` — handles adding and removing favorites.
- `useLugares` — handles fetching and filtering of locations.

### Technologies Used

| Technology | Purpose |
|-----------|---------|
| React | Primary UI library |
| Vite | Development toolchain and bundler |
| React Router | SPA page navigation and routing |
| Axios | REST API consumption |
| JavaScript (ES6+) | Primary programming language |
| CSS | Interface styling |
| Node.js / npm | Dependency management |

### System Diagrams

### System Architecture Diagram

The system architecture diagram illustrates the overall structure of the EcoTurismoRisaralda platform, showing the communication between the React frontend, the REST API backend, and the relational database.

<img width="512" height="603" alt="System Architecture Diagram" src="https://github.com/user-attachments/assets/391fa364-36f8-4f5a-b491-0a4f3a0ff942" />

### Class Diagram

The class diagram represents the logical structure of the EcoTurismoRisaralda system, showing the main classes, their attributes, basic methods, and the relationships between them.

![WhatsApp Image 2026-02-17 at 10 41 41 AM](https://github.com/user-attachments/assets/e7197503-9d2f-4e72-b070-8ca2c282ab9d)

### Deployment Diagram

The deployment diagram shows the physical distribution of the EcoTurismoRisaralda platform, indicating how users access the system through a web browser, the execution of the frontend and backend on an application server, and the connection to the database server.

<img width="842" height="281" alt="Deployment Diagram" src="https://github.com/user-attachments/assets/928d2593-d109-4fa6-bb7b-9fed926590d2" />

### Sequence Diagram

The sequence diagram represents the interaction flow between the user, the frontend, the backend, and the database during an information query on the EcoTurismoRisaralda platform.

<img width="1116" height="485" alt="image" src="https://github.com/user-attachments/assets/02f7390f-4f43-46aa-a468-2febfb15fcd5" />
<img width="1116" height="485" alt="image" src="https://github.com/user-attachments/assets/02f7390f-4f43-46aa-a468-2febfb15fcd5" />

