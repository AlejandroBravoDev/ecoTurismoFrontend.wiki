## Home

### EcoTurismoRisaralda — Frontend

Este repositorio contiene el **frontend** de la plataforma EcoTurismoRisaralda, desarrollado con **React + Vite**. Se encarga de la interfaz visual con la que interactúan los usuarios, consumiendo la API REST del backend para mostrar y gestionar la información ecoturística del departamento de Risaralda, Colombia.

El proyecto es de carácter **formativo académico**.

> Repositorio backend: `[https://github.com/AlejandroBravoDev/ecoTurismoBackend.git]`

---

### Usuarios del sistema

| Rol | Descripción |
|-----|-------------|
| **Turista / Usuario** | Explora lugares, hospedajes, deja reseñas, guarda favoritos y usa el mapa interactivo. |
| **Administrador** | Accede al panel de gestión para administrar el contenido del sistema. |

### Autenticación

El frontend maneja sesiones mediante tokens entregados por el backend:

- **Administrador** — accede al panel de gestión tras autenticarse.
- **Usuario (Turista)** — accede a funcionalidades de interacción tras iniciar sesión.
- **No autenticado** — puede navegar y consultar el contenido público.

### Repositorios

| Componente | Repositorio |
|------------|-------------|
| Frontend (este repositorio) | `[https://github.com/AlejandroBravoDev/ecoTurismoFrontend.git]` |
| Backend | `[https://github.com/AlejandroBravoDev/ecoTurismoBackend.git]` |

---
