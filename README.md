# MyShop · React storefront

React 19 · Vite · JavaScript · Axios · SignalR

MyShop lets shoppers browse products, build outfits from wardrobe items and share looks with other users. Vendors can manage products and follow incoming orders from their dashboard.

[ASP.NET Core API](https://github.com/kopa90210/backend-arc) · [Application routes](src/App.jsx) · [Run locally](#run-locally)

## Explore the code

| User journey | Where to start |
| --- | --- |
| Browse products and manage a cart | [Cart page](src/pages/Cart.jsx) and [cart hook](src/hooks/usecart.js) |
| Combine wardrobe items into outfits | [Outfit builder hook](src/hooks/useoutfitbuilder.js) and [public routes](src/App.jsx) |
| Manage a vendor catalog | [Vendor products](src/pages/VendorProducts.jsx) and [product form](src/components/VendorProductForm.jsx) |
| Receive order updates | [Vendor orders](src/pages/VendorOrders.jsx) and [SignalR hook](src/hooks/usevendororder.js) |

## How the storefront talks to the API

```mermaid
flowchart TD
    A[React routes] --> B[Shopper pages]
    A --> C[Vendor dashboard]
    B --> D[HTTP services]
    C --> D
    D -->|REST| E[ASP.NET Core API]
    E -->|SignalR newOrder| F[Vendor order hook]
    F --> C
```

The [vendor order hook](src/hooks/usevendororder.js) loads order data through the [vendor API client](src/services/vendorApi.js) and listens for `newOrder` events at `/hubs/orders`. It configures automatic reconnection after a dropped connection. The [server-side hub](https://github.com/kopa90210/backend-arc/blob/main/src/Myshop.Api/Hubs/OrderHubs.cs) handles group membership.

## Run locally

1. Start the [MyShop backend](https://github.com/kopa90210/backend-arc#run-locally) and confirm that Swagger opens at `http://localhost:5000/swagger`.
2. Install Node.js 22.12 or later. From the frontend repository root, run the following commands.

```sh
npm ci
npm run dev
```

3. Open the URL printed by Vite, normally [localhost:5173](http://localhost:5173). The backend ships without sample accounts.

### Connect to another API

Create `.env.local` at the project root and restart Vite after changes.

```dotenv
VITE_API_URL=http://localhost:5000/api
```

Keep the trailing `/api` segment. [env.js](src/config/env.js) derives the host for images and SignalR from this URL. A separate `VITE_API_HOST` value has no effect in this module. Values bundled by Vite are public, so keep credentials on the server.

## Checks and troubleshooting

| Command | Purpose |
| --- | --- |
| `npm run lint` | Run ESLint |
| `npm run build` | Generate the production bundle in `dist/` |
| `npm run preview` | Serve the built files locally after a successful build |

If the page loads but requests fail, compare the browser origin with the backend’s allowed origins. Vite can select a different port when 5173 is busy. If orders load but live updates stop, inspect the hub connection in the browser’s Network panel and check the signed-in vendor account.
