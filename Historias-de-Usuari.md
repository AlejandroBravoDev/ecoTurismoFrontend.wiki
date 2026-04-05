## Historias de Usuario

### Índice general

| ID | Historia de Usuario | Responsable |
|----|---------------------|-------------|
| [HU-01](#hu-01---registro-de-usuario) | Como turista quiero registrarme en la plataforma para acceder a las funcionalidades del sistema. | Valentina Hernández Restrepo |
| [HU-02](#hu-02---inicio-de-sesión) | Como turista quiero iniciar sesión para acceder a mi cuenta de forma segura. | Valentina Hernández Restrepo |
| [HU-03](#hu-03---consultar-lugares-ecoturísticos) | Como turista quiero consultar los lugares ecoturísticos disponibles para conocer opciones de turismo sostenible en Risaralda. | Camilo Marín Zapata |
| [HU-04](#hu-04---consultar-hospedajes-ecoturísticos) | Como turista quiero consultar hospedajes ecoturísticos para planear mi estadía de manera responsable. | Camilo Marín Zapata |
| [HU-05](#hu-05---filtrar-por-municipio) | Como turista quiero filtrar los lugares y actividades por municipio para encontrar opciones específicas dentro de Risaralda. | Camilo Marín Zapata |
| [HU-06](#hu-06---ver-detalle-de-lugar-u-hospedaje) | Como turista quiero ver información detallada de cada lugar u hospedaje para tomar mejores decisiones. | Camilo Marín Zapata |
| [HU-07](#hu-07---ver-y-editar-perfil) | Como turista quiero ver y editar mi perfil para mantener mi información personal actualizada. | Camilo Marín Zapata |
| [HU-08](#hu-08---comentarios-y-reseñas) | Como turista quiero dejar comentarios y reseñas en los lugares y hospedajes que visité para compartir mi experiencia. | Valentina Hernández Restrepo |
| [HU-09](#hu-09---favoritos) | Como turista quiero guardar lugares en mis favoritos para acceder a ellos fácilmente después. | Valentina Hernández Restrepo |
| [HU-10](#hu-10---mapa-interactivo) | Como turista quiero ver los lugares y hospedajes en un mapa interactivo para ubicarlos fácilmente dentro de Risaralda. | Valentina Hernández Restrepo |
| [HU-11](#hu-11---cerrar-sesión) | Como turista quiero cerrar sesión para proteger mi información personal. | Valentina Hernández Restrepo |
| [HU-12](#hu-12---inicio-de-sesión-administrador) | Como administrador quiero iniciar sesión para gestionar la plataforma de forma segura. | Alejandro Bravo |
| [HU-13](#hu-13---gestión-de-usuarios) | Como administrador quiero administrar los usuarios del sistema para controlar el acceso a la plataforma. | Alejandro Bravo |
| [HU-14](#hu-14---registrar-lugares-ecoturísticos) | Como administrador quiero registrar nuevos lugares ecoturísticos para ampliar la oferta turística. | Alejandro Bravo |
| [HU-15](#hu-15---editareliminar-lugares-ecoturísticos) | Como administrador quiero editar o eliminar lugares ecoturísticos para mantener la información actualizada. | Alejandro Bravo |
| [HU-16](#hu-16---gestión-de-hospedajes) | Como administrador quiero registrar, editar y eliminar hospedajes ecoturísticos para ofrecer información confiable a los usuarios. | Alejandro Bravo |
| [HU-17](#hu-17---administración-general-del-contenido) | Como administrador quiero administrar todo el contenido del sistema para mantener la plataforma organizada y actualizada. | Alejandro Bravo |

---

## Valentina Hernández Restrepo

> Responsable de autenticación de usuario y funcionalidades de interacción: registro, sesión, comentarios, favoritos, mapa interactivo y cierre de sesión.

---

### HU-01 - Registro de usuario

| Campo | Detalle |
|-------|---------|
| **ID** | HU-01 |
| **Rol** | Usuario |
| **Responsable** | Valentina Hernández Restrepo |
| **Prioridad** | Alta |

**Historia:**
> Como turista quiero registrarme en la plataforma para acceder a las funcionalidades del sistema.

**Criterios de aceptación:**

- **Dado** que el usuario no está registrado en el sistema,
- **Cuando** ingresa sus datos personales correctamente (nombre, correo, contraseña),
- **Entonces** el sistema crea su cuenta y le permite acceder a la plataforma.

**Criterios adicionales:**
- El sistema valida que el correo no esté ya registrado.
- La contraseña debe cumplir con los requisitos mínimos de seguridad.
- Tras el registro exitoso, el usuario es redirigido al inicio de la plataforma.

**Mockup:**

<img width="730" height="557" alt="registro" src="https://github.com/user-attachments/assets/302e5055-be57-4a1c-937a-4b8c6afd3b73" />

---

### HU-02 - Inicio de sesión

| Campo | Detalle |
|-------|---------|
| **ID** | HU-02 |
| **Rol** | Usuario |
| **Responsable** | Valentina Hernández Restrepo |
| **Prioridad** | Alta |

**Historia:**
> Como turista quiero iniciar sesión para acceder a mi cuenta de forma segura.

**Criterios de aceptación:**

- **Dado** que el usuario está registrado en el sistema,
- **Cuando** ingresa credenciales válidas (correo y contraseña),
- **Entonces** accede al sistema con su cuenta.

**Criterios adicionales:**
- Si las credenciales son incorrectas, el sistema muestra un mensaje de error.
- El sistema mantiene la sesión activa hasta que el usuario decida cerrarla.

**Mockup:**

<img width="730" height="557" alt="login" src="https://github.com/user-attachments/assets/44591228-dcad-4535-95f0-2410fd55b98b" />

---

### HU-08 - Comentarios y reseñas

| Campo | Detalle |
|-------|---------|
| **ID** | HU-08 |
| **Rol** | Usuario |
| **Responsable** | Valentina Hernández Restrepo |
| **Prioridad** | Media |

**Historia:**
> Como turista quiero dejar comentarios y reseñas en los lugares y hospedajes que visité para compartir mi experiencia con otros usuarios.

**Criterios de aceptación:**

- **Dado** que el usuario está autenticado en el sistema,
- **Cuando** ingresa a la página de un lugar u hospedaje y envía su comentario,
- **Entonces** el sistema guarda y muestra la reseña públicamente.

**Criterios adicionales:**
- Solo los usuarios autenticados pueden publicar comentarios.
- El usuario puede ver sus propias reseñas en su perfil.
- Los comentarios se muestran ordenados por fecha de publicación.

**Mockup:**

<img width="557" height="730" alt="comentarios" src="https://github.com/user-attachments/assets/280279d7-2f48-41c2-9d51-07146223087a" />

---

### HU-09 - Favoritos

| Campo | Detalle |
|-------|---------|
| **ID** | HU-09 |
| **Rol** | Usuario |
| **Responsable** | Valentina Hernández Restrepo |
| **Prioridad** | Media |

**Historia:**
> Como turista quiero guardar lugares en mis favoritos para acceder a ellos fácilmente después.

**Criterios de aceptación:**

- **Dado** que el usuario está autenticado,
- **Cuando** marca un lugar o hospedaje como favorito,
- **Entonces** el sistema lo agrega a su lista personal de favoritos.

**Criterios adicionales:**
- El usuario puede ver todos sus favoritos en una sección dedicada.
- El usuario puede eliminar un lugar de sus favoritos en cualquier momento.
- El indicador de favorito (ícono) refleja el estado actual en tiempo real.

**Mockup:**

<img width="730" height="563" alt="favoritos" src="https://github.com/user-attachments/assets/d09987b3-82cf-45d0-ae7f-b2787811a25c" />

---

### HU-10 - Mapa interactivo

| Campo | Detalle |
|-------|---------|
| **ID** | HU-10 |
| **Rol** | Usuario |
| **Responsable** | Valentina Hernández Restrepo |
| **Prioridad** | Media |

**Historia:**
> Como turista quiero ver los lugares y hospedajes en un mapa interactivo para ubicarlos fácilmente dentro de Risaralda.

**Criterios de aceptación:**

- **Dado** que el usuario está en la plataforma,
- **Cuando** accede a la sección del mapa,
- **Entonces** visualiza los lugares y hospedajes ecoturísticos marcados geográficamente sobre el mapa de Risaralda.

**Criterios adicionales:**
- Al hacer clic en un marcador del mapa, el sistema muestra la información básica del lugar u hospedaje.
- El mapa permite hacer zoom y desplazarse libremente.
- La información del mapa es accesible sin necesidad de iniciar sesión.

**Mockup:**

> _Adjuntar imagen del mockup correspondiente a esta historia._

---

### HU-11 - Cerrar sesión

| Campo | Detalle |
|-------|---------|
| **ID** | HU-11 |
| **Rol** | Usuario |
| **Responsable** | Valentina Hernández Restrepo |
| **Prioridad** | Alta |

**Historia:**
> Como turista quiero cerrar sesión para proteger mi información personal.

**Criterios de aceptación:**

- **Dado** que el usuario ha iniciado sesión,
- **Cuando** selecciona la opción de cerrar sesión,
- **Entonces** el sistema finaliza la sesión y redirige al usuario a la página de inicio.

**Criterios adicionales:**
- Al cerrar sesión, el token de autenticación es invalidado en el backend.
- El usuario no puede acceder a rutas protegidas tras cerrar sesión.

**Mockup:**

<img width="775" height="120" alt="cerrar sesion" src="https://github.com/user-attachments/assets/1ce4dfe7-6cd0-4fd1-870f-f7f5b6393143" />

---

## Camilo Marín Zapata

> Responsable de toda la exploración y visualización de contenido: lugares, hospedajes, filtros, detalle y perfil de usuario.

---

### HU-03 - Consultar lugares ecoturísticos

| Campo | Detalle |
|-------|---------|
| **ID** | HU-03 |
| **Rol** | Usuario |
| **Responsable** | Camilo Marín Zapata |
| **Prioridad** | Alta |

**Historia:**
> Como turista quiero consultar los lugares ecoturísticos disponibles para conocer opciones de turismo sostenible en Risaralda.

**Criterios de aceptación:**

- **Dado** que el usuario está en la plataforma,
- **Cuando** accede a la sección de lugares,
- **Entonces** visualiza el listado completo de lugares ecoturísticos disponibles.

**Criterios adicionales:**
- Los lugares se muestran con nombre, imagen principal y municipio.
- La información es accesible sin necesidad de iniciar sesión.

**Mockup:**

<img width="720" height="704" alt="lista de lugares" src="https://github.com/user-attachments/assets/059e0963-1c12-4d1b-a057-626530e408b1" />

---

### HU-04 - Consultar hospedajes ecoturísticos

| Campo | Detalle |
|-------|---------|
| **ID** | HU-04 |
| **Rol** | Usuario |
| **Responsable** | Camilo Marín Zapata |
| **Prioridad** | Alta |

**Historia:**
> Como turista quiero consultar hospedajes ecoturísticos para planear mi estadía de manera responsable.

**Criterios de aceptación:**

- **Dado** que el usuario navega en la plataforma,
- **Cuando** accede a la sección de hospedajes,
- **Entonces** visualiza las opciones de hospedaje ecoturístico disponibles.

**Criterios adicionales:**
- Cada hospedaje muestra nombre, ubicación e imagen representativa.
- La información es accesible sin necesidad de iniciar sesión.

**Mockup:**

<img width="720" height="704" alt="lista de hospedajes" src="https://github.com/user-attachments/assets/059e0963-1c12-4d1b-a057-626530e408b1" />

---

### HU-05 - Filtrar por municipio

| Campo | Detalle |
|-------|---------|
| **ID** | HU-05 |
| **Rol** | Usuario |
| **Responsable** | Camilo Marín Zapata |
| **Prioridad** | Media |

**Historia:**
> Como turista quiero filtrar los lugares y actividades por municipio para encontrar opciones específicas dentro de Risaralda.

**Criterios de aceptación:**

- **Dado** que el usuario está en la sección de búsqueda o exploración,
- **Cuando** selecciona un municipio del listado disponible,
- **Entonces** el sistema muestra únicamente los resultados correspondientes a ese municipio.

**Criterios adicionales:**
- El filtro aplica tanto para lugares como para hospedajes y actividades.
- El usuario puede limpiar el filtro para volver al listado completo.
- Los 14 municipios de Risaralda están disponibles como opciones de filtro.

**Mockup:**

> _Adjuntar imagen del mockup correspondiente a esta historia._

---

### HU-06 - Ver detalle de lugar u hospedaje

| Campo | Detalle |
|-------|---------|
| **ID** | HU-06 |
| **Rol** | Usuario |
| **Responsable** | Camilo Marín Zapata |
| **Prioridad** | Alta |

**Historia:**
> Como turista quiero ver información detallada de cada lugar u hospedaje para tomar mejores decisiones.

**Criterios de aceptación:**

- **Dado** que el usuario selecciona un lugar u hospedaje del listado,
- **Cuando** accede a su página de detalle,
- **Entonces** visualiza la información completa: nombre, descripción, municipio, imágenes y reseñas.

**Criterios adicionales:**
- La página de detalle incluye las reseñas de otros usuarios.
- El usuario autenticado puede agregar el lugar a favoritos desde esta vista.

**Mockup:**

> _Adjuntar imagen del mockup correspondiente a esta historia._

---

### HU-07 - Ver y editar perfil

| Campo | Detalle |
|-------|---------|
| **ID** | HU-07 |
| **Rol** | Usuario |
| **Responsable** | Camilo Marín Zapata |
| **Prioridad** | Media |

**Historia:**
> Como turista quiero ver y editar mi perfil para mantener mi información personal actualizada.

**Criterios de aceptación:**

- **Dado** que el usuario está autenticado en el sistema,
- **Cuando** accede a la sección de su perfil,
- **Entonces** puede ver y editar su información personal.

**Criterios adicionales:**
- El usuario puede actualizar su nombre y foto de perfil.
- Los cambios se reflejan de inmediato en la plataforma.
- Solo el propio usuario puede editar su perfil.

**Mockup:**

> _Adjuntar imagen del mockup correspondiente a esta historia._

---

## Alejandro Bravo

> Responsable del panel administrativo completo: autenticación, gestión de usuarios, lugares, hospedajes y contenido general.

---

### HU-12 - Inicio de sesión administrador

| Campo | Detalle |
|-------|---------|
| **ID** | HU-12 |
| **Rol** | Administrador |
| **Responsable** | Alejandro Bravo |
| **Prioridad** | Alta |

**Historia:**
> Como administrador quiero iniciar sesión para gestionar la plataforma de forma segura.

**Criterios de aceptación:**

- **Dado** que el administrador tiene credenciales registradas,
- **Cuando** ingresa su correo y contraseña correctamente,
- **Entonces** accede al panel de administración del sistema.

**Criterios adicionales:**
- Si las credenciales son incorrectas, el sistema muestra un mensaje de error.
- El acceso al panel administrativo está restringido únicamente al rol administrador.

**Mockup:**

> 📌 _Adjuntar imagen del mockup correspondiente a esta historia._

---

### HU-13 - Gestión de usuarios

| Campo | Detalle |
|-------|---------|
| **ID** | HU-13 |
| **Rol** | Administrador |
| **Responsable** | Alejandro Bravo |
| **Prioridad** | Alta |

**Historia:**
> Como administrador quiero administrar los usuarios del sistema para controlar el acceso a la plataforma.

**Criterios de aceptación:**

- **Dado** que el administrador accede al módulo de usuarios,
- **Cuando** gestiona los registros,
- **Entonces** puede crear, editar o eliminar usuarios del sistema.

**Criterios adicionales:**
- El administrador puede ver el listado completo de usuarios registrados.
- Puede cambiar el rol de un usuario si es necesario.
- La eliminación de un usuario requiere confirmación previa.

**Mockup:**

> _Adjuntar imagen del mockup correspondiente a esta historia._

---

### HU-14 - Registrar lugares ecoturísticos

| Campo | Detalle |
|-------|---------|
| **ID** | HU-14 |
| **Rol** | Administrador |
| **Responsable** | Alejandro Bravo |
| **Prioridad** | Alta |

**Historia:**
> Como administrador quiero registrar nuevos lugares ecoturísticos para ampliar la oferta turística de la plataforma.

**Criterios de aceptación:**

- **Dado** que el administrador está en el panel de gestión,
- **Cuando** completa el formulario de registro de un nuevo lugar,
- **Entonces** el sistema guarda la información y el lugar queda disponible en la plataforma.

**Criterios adicionales:**
- El formulario incluye: nombre, descripción, municipio e imágenes.
- Los campos obligatorios son validados antes de guardar.

**Mockup:**

> _Adjuntar imagen del mockup correspondiente a esta historia._

---

### HU-15 - Editar/eliminar lugares ecoturísticos

| Campo | Detalle |
|-------|---------|
| **ID** | HU-15 |
| **Rol** | Administrador |
| **Responsable** | Alejandro Bravo |
| **Prioridad** | Alta |

**Historia:**
> Como administrador quiero editar o eliminar lugares ecoturísticos para mantener la información actualizada.

**Criterios de aceptación:**

- **Dado** que existen lugares registrados en el sistema,
- **Cuando** el administrador edita o elimina uno,
- **Entonces** el sistema actualiza o elimina la información correctamente.

**Criterios adicionales:**
- La eliminación de un lugar requiere confirmación previa.
- Los cambios editados se reflejan de inmediato en la plataforma.

**Mockup:**

> _Adjuntar imagen del mockup correspondiente a esta historia._

---

### HU-16 - Gestión de hospedajes

| Campo | Detalle |
|-------|---------|
| **ID** | HU-16 |
| **Rol** | Administrador |
| **Responsable** | Alejandro Bravo |
| **Prioridad** | Alta |

**Historia:**
> Como administrador quiero registrar, editar y eliminar hospedajes ecoturísticos para ofrecer información confiable a los usuarios.

**Criterios de aceptación:**

- **Dado** que el administrador accede a la sección de hospedajes,
- **Cuando** gestiona los registros (crear, editar o eliminar),
- **Entonces** el sistema actualiza los datos correctamente y los refleja en la plataforma.

**Criterios adicionales:**
- El administrador puede subir imágenes representativas de cada hospedaje.
- Los campos obligatorios son validados antes de guardar cualquier cambio.

**Mockup:**

> _Adjuntar imagen del mockup correspondiente a esta historia._

---

### HU-17 - Administración general del contenido

| Campo | Detalle |
|-------|---------|
| **ID** | HU-17 |
| **Rol** | Administrador |
| **Responsable** | Alejandro Bravo |
| **Prioridad** | Alta |

**Historia:**
> Como administrador quiero administrar todo el contenido del sistema para mantener la plataforma organizada y actualizada.

**Criterios de aceptación:**

- **Dado** que el administrador accede al panel del sistema,
- **Cuando** gestiona el contenido general (lugares, hospedajes, usuarios),
- **Entonces** la información se mantiene actualizada y correctamente organizada en la plataforma.

**Criterios adicionales:**
- El administrador tiene acceso a todos los módulos del sistema desde el panel principal.
- Cualquier cambio realizado se refleja de inmediato para los usuarios de la plataforma.

**Mockup:**

> _Adjuntar imagen del mockup correspondiente a esta historia._
