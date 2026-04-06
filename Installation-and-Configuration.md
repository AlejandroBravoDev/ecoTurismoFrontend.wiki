## Installation and Configuration

> This guide is for **local** execution in a development environment. The project is already deployed in production.

### Prerequisites

| Tool | Recommended Version |
|------|---------------------|
| Node.js | >= 18.x |
| npm | >= 9.x |

> The backend must be running before starting the frontend. Refer to the backend repository for its setup instructions.

### 1. Clone the Repository

```bash
git clone <https://github.com/AlejandroBravoDev/ecoTurismoFrontend.git>
cd ecoturismorisaralda-frontend
```

### 2. Frontend Setup (React)

#### 2.1 Install Dependencies

```bash
npm install
```

> - `npm install` should only be run:
> - The first time the project is cloned.
> - When the `node_modules` folder is deleted.
> - When new dependencies are added.

#### 3.2 Configure the Environment

Copy the example file and configure it with the backend URL:

```bash
cp .env.example .env
```

```env
VITE_API_URL=http://localhost:8000/api
```

#### 3.3 Start the Frontend Server

```bash
npm run dev
```

Frontend available at: `http://localhost:5173`

### 4. Correct Execution Flow

```
Terminal 1 — Backend (must be running first)
────────────────────────────────────────────────
cd ecoturismorisaralda-backend
php artisan serve → http://localhost:8000

Terminal 2 — Frontend
──────────────────────
cd ecoturismorisaralda-frontend
npm run dev → http://localhost:5173
```

Open `http://localhost:5173` in your browser.

### 5. Important Considerations

- The backend must be active for the frontend to function correctly.
- If there are API connection errors, verify that `VITE_API_URL` points to the correct backend URL.
- If there are dependency errors, run `npm install` again.

---