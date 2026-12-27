# SupplySense
Low-Data Supplier Reliability Prediction & Procurement Risk Intelligence for Micro-Manufacturers (frontend).

## Run in VS Code
1. Install Node.js 22 LTS or newer from https://nodejs.org
2. Unzip, then in VS Code choose File > Open Folder and select `supplysense`.
3. Open Terminal > New Terminal and run:

```
npm install
npm run dev
```
4. The app opens at http://localhost:5173

`npm run build` type-checks and creates a production build.

## First use
1. Create an account (the first account of a business is the Administrator).
2. Fill in your profile and business details.
3. Add suppliers, or import a CSV using the template.
4. Create orders (or import past orders), confirm deliveries and rate them.
5. Admins add Procurement Managers from the Users page.

## Data needed to see each feature
| Feature | Needs |
|---|---|
| Reliability score | 1 delivered order (a range is shown below 10) |
| Deterioration alert | 10 delivered orders from one supplier |
| Price / quantity anomaly | 5 earlier orders of the same material |

## Important
- There is no preset data. Without a backend, everything is stored in this browser only.
- Browser-side login is for demonstration and is NOT secure. The backend must handle passwords, sessions and permissions.
- Scores are rule-based (`src/lib/analytics.ts`). This is not yet machine learning.

## Folders
- `src/pages` screens
- `src/components` shared UI
- `src/services` all data access (mock or real API)
- `src/lib` scoring, anomaly and recommendation logic
- `src/types` TypeScript types

## Connecting the backend
Set in `.env`, then restart:
```
VITE_USE_MOCK=false
VITE_API_URL=http://localhost:8000
```
Implement the endpoints in `API_CONTRACT.md`. Enable CORS for http://localhost:5173.
Recommendation ranking runs in the browser; move it to the server later if required.
