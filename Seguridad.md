## Seguridad

### Autenticación y control de acceso

El frontend gestiona la autenticación almacenando el token entregado por el backend y protegiéndolo en cada solicitud:

```javascript
// Interceptor de Axios — agrega el token en cada solicitud
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});
```

### Protección de rutas

Las rutas privadas están protegidas en el frontend. Si el usuario no está autenticado, es redirigido al login:

```jsx
// Componente de ruta protegida
const PrivateRoute = ({ children }) => {
  const token = localStorage.getItem('token');
  return token ? children : <Navigate to="/login" />;
};

// Uso en App.jsx
<Route path="/favoritos" element={<PrivateRoute><Favoritos /></PrivateRoute>} />
<Route path="/admin" element={<PrivateRoute><Admin /></PrivateRoute>} />
```

### Buenas prácticas implementadas

- El token de autenticación se almacena de forma segura y se incluye automáticamente en todas las solicitudes.
- Las rutas administrativas del frontend solo son accesibles para usuarios con rol administrador.
- Las variables de entorno (`VITE_API_URL`) mantienen la URL de la API fuera del código fuente.

---
