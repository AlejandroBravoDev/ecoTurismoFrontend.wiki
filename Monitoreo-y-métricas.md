## Monitoreo y métricas

### Monitoreo del sistema

Se realizó monitoreo básico del comportamiento del frontend durante el desarrollo y pruebas:

- Verificación de la correcta renderización de componentes en el navegador.
- Revisión de errores en la consola del navegador (DevTools).
- Validación de las llamadas a la API desde la pestaña Network de DevTools.
- Verificación del funcionamiento completo en el entorno de producción.

### Métricas evaluadas

| Métrica | Descripción |
|---------|-------------|
| Disponibilidad | La interfaz carga correctamente desde el navegador. |
| Correctitud visual | Los componentes se renderizan como se espera. |
| Comunicación con la API | Las solicitudes al backend responden correctamente. |
| Navegación | El enrutamiento entre páginas funciona sin errores. |

### Herramientas utilizadas

- **Consola del navegador (DevTools)** — revisión de errores en el frontend.
- **Network (DevTools)** — revisión de solicitudes a la API.
- **Vite HMR** — recarga en caliente durante el desarrollo.

### Alcance del monitoreo

El monitoreo se realizó de forma básica y manual acorde al alcance académico del proyecto. En un entorno profesional se recomienda implementar herramientas como **Sentry** para seguimiento de errores en producción.
