## Pruebas

### Tipos de pruebas realizadas

#### Pruebas funcionales

Se verificó que cada pantalla y flujo del frontend cumpliera con los criterios de aceptación definidos:

- Registro e inicio de sesión de usuarios.
- Navegación entre secciones (lugares, hospedajes, detalle).
- Filtrado por municipio.
- Publicación y visualización de reseñas.
- Agregar y quitar favoritos.
- Visualización del mapa interactivo.
- Panel de administración (CRUD).

#### Pruebas manuales

Las pruebas se ejecutaron manualmente desde el navegador, simulando el flujo real de uso de cada tipo de usuario.

### Casos de prueba

| ID | Funcionalidad | Resultado esperado | Resultado |
|----|---------------|--------------------|-----------|
| CP-01 | Registro de usuario | Cuenta creada, redirige al inicio | Correcto |
| CP-02 | Inicio de sesión | Acceso al sistema | Correcto |
| CP-03 | Login con credenciales incorrectas | Mensaje de error visible | Correcto |
| CP-04 | Listado de lugares | Tarjetas de lugares visibles | Correcto |
| CP-05 | Filtrar por municipio | Solo resultados del municipio | Correcto |
| CP-06 | Ver detalle de lugar | Información completa visible | Correcto |
| CP-07 | Publicar reseña | Comentario visible en el lugar | Correcto |
| CP-08 | Agregar a favoritos | Lugar en sección favoritos | Correcto |
| CP-09 | Mapa interactivo | Marcadores visibles en Risaralda | Correcto |
| CP-10 | Cerrar sesión | Sesión finalizada, redirige al inicio | Correcto |
| CP-11 | Ruta protegida sin sesión | Redirige al login | Correcto |

### Resultados generales

- Todos los flujos principales funcionaron correctamente en el navegador.
- Se identificaron y corrigieron errores durante el desarrollo antes de la entrega final.
- La interfaz cumple con los criterios de aceptación definidos en las historias de usuario.

---
