# Library Backend

JSON Server demo API for the Library Management React application.

## Run locally

Install Node.js 24, then run:

```powershell
git clone https://github.com/Yash301201/Library-backend.git
cd Library-backend
npm ci
npm start
```

The API runs at http://localhost:3000. Stop any other backend using port 3000 before starting this one. Run the React frontend separately with `npm run dev` in its own project directory. Its API base URL should be `http://localhost:3000`.

## Endpoints

- `/users`: fictional demo accounts
- `/books`: all 12 books, preserving original IDs and book details
- `/bookings`: library reservations (initially empty)

JSON Server supports GET, POST, PATCH, PUT, and DELETE for these resources. Changes are saved to `db.json`.

## Demo accounts

| Role | Email | Password |
| --- | --- | --- |
| Admin | admin@library.demo | AdminDemo123 |
| User | user@library.demo | UserDemo123 |

These credentials are public test data. This mock API exposes user records and does not enforce authentication or role permissions. Use only fictional data for local learning; it is not a production authentication or payment backend.

## Database and frontend assets

The published database contains two fictional users and 12 books with their original IDs. Test bookings have been cleared and available copies reset to total copies. Personal accounts and backup files are excluded. The original local project database is not changed.

The four `/book-covers/...` image paths are served by the React frontend's existing `public/book-covers` folder. Keep those files in the frontend. Other covers use their existing external URLs.

Book prices have not been invented: this source database has no price fields. Add numeric rupee prices to individual book records to replace the frontend's sample price fallback.

Shopping carts and demo purchase orders currently use browser localStorage in the frontend. They are separate from library bookings and are not stored by this backend. No real payments are processed.

Keep `db.backup.json`, personal data, environment secrets, and `node_modules` out of Git. The committed `db.json` is a clean starting dataset; review future database changes before committing.

## Render deployment

Use `npm ci` as the build command and `npm start` as the start command. The server reads Render's `PORT` environment variable; locally it defaults to 3000. The start command specifies host `0.0.0.0`. The tracked `public/.gitkeep` preserves the directory required by JSON Server in production mode. Node.js is constrained to 24.x in package.json; remove any conflicting NODE_VERSION override in Render settings.

Database writes on an ephemeral filesystem are not durable across restarts or deployments. This repository is a demo API, not a production authentication or payment service.
