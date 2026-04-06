## Monitoring and Metrics

### System Monitoring

Basic monitoring of frontend behavior was performed during development and testing:

- Verification of correct component rendering in the browser.
- Review of errors in the browser console (DevTools).
- Validation of API calls from the DevTools Network tab.
- Full functionality verification in the production environment.

### Evaluated Metrics

| Metric | Description |
|--------|-------------|
| Availability | The interface loads correctly from the browser. |
| Visual Correctness | Components render as expected. |
| API Communication | Requests to the backend respond correctly. |
| Navigation | Routing between pages works without errors. |

### Tools Used

- **Browser Console (DevTools)** — frontend error review.
- **Network (DevTools)** — API request inspection.
- **Vite HMR** — hot module replacement during development.

### Monitoring Scope

Monitoring was performed in a basic and manual manner consistent with the academic scope of the project. In a production environment, it is recommended to implement tools such as **Sentry** for error tracking in production.

---
