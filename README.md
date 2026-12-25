# MyShop frontend

The React storefront uses Vite. Start the API using the [backend instructions](https://github.com/kopa90210/backend-arc), then run these commands from the frontend repository root using Node.js 22.12 or later and npm.

```powershell
npm ci
npm run dev
```

Open the local URL printed by Vite, normally `http://localhost:5173`. To select another API, create `.env.local` in this directory and restart Vite. These example values point at the local backend.

```dotenv
VITE_API_URL=http://localhost:5000/api
VITE_API_HOST=http://localhost:5000
```

Vite embeds these values in browser code. Use public endpoint URLs here and keep credentials on the backend. Run `npm run lint` for static checks, `npm run build` to generate `dist/`, and `npm run preview` to serve that build locally.