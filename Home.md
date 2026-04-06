## Home

### EcoTurismoRisaralda — Frontend

This repository contains the **frontend** of the EcoTurismoRisaralda platform, built with **React + Vite**. It is responsible for the visual interface with which users interact, consuming the backend REST API to display and manage ecotourism data for the department of Risaralda, Colombia.

This project is **academic in nature**.

> Backend repository: `[https://github.com/AlejandroBravoDev/ecoTurismoBackend.git]`

---

### System Users

| Role | Description |
|------|-------------|
| **Tourist / User** | Browses locations, accommodations, leaves reviews, saves favorites, and uses the interactive map. |
| **Administrator** | Accesses the management panel to administer system content. |

### Authentication

The frontend handles sessions using tokens issued by the backend:

- **Administrator** — accesses the management panel after successful authentication.
- **User (Tourist)** — accesses interactive features after logging in.
- **Unauthenticated** — can browse and view public content.

### Repositories

| Component | Repository |
|-----------|------------|
| Frontend (this repository) | `[https://github.com/AlejandroBravoDev/ecoTurismoFrontend.git]` |
| Backend | `[https://github.com/AlejandroBravoDev/ecoTurismoBackend.git]` |
