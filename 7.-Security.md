
## Security

### Authentication and Access Control

The frontend manages authentication by storing the token issued by the backend and attaching it to every request:

```javascript
// Axios interceptor — attaches the token to every request
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});
```

### Route Protection

Private routes are protected in the frontend. If the user is not authenticated, they are redirected to the login page:

```jsx
// Protected route component
const PrivateRoute = ({ children }) => {
  const token = localStorage.getItem('token');
  return token ? children : <Navigate to="/login" />;
};

// Usage in App.jsx
<Route path="/favoritos" element={<PrivateRoute><Favoritos /></PrivateRoute>} />
<Route path="/admin" element={<PrivateRoute><Admin /></PrivateRoute>} />
```

### Implemented Best Practices

- The authentication token is stored securely and automatically included in all requests.
- Administrative frontend routes are only accessible to users with the administrator role.
- Environment variables (`VITE_API_URL`) keep the API URL out of the source code.

---