# GeoShield AI

A hazard dashboard for exploring risk areas, affected populations and past events across seven hazard types. It includes a standalone map for quick demos and a React project for development.

[Standalone guide](public/app/README.md) · [Full setup](SETUP.md) · [Vercel notes](VERCEL_DEPLOY.md)

> [!IMPORTANT]
> This is a demonstration. Layers may contain scenarios, cached observations or estimates. Use official emergency channels for real alerts and evacuation decisions.

## Preview the map

The [standalone app](public/app/) uses HTML, CSS and JavaScript. With Python 3 available, start a local server from the repository root.

```sh
python -m http.server 5500 --bind 127.0.0.1 --directory public/app
```

Open [localhost:5500](http://localhost:5500) and choose the [citizen](public/app/citizen.html) or [authority](public/app/authority.html) dashboard. External map tiles may require a connection.

## Choose the right project files

| Task | Starting point |
| --- | --- |
| Change a map interaction | [Standalone JavaScript](public/app/js/) |
| Review page layout | [Standalone CSS](public/app/css/) |
| Follow the app entry route | [Router entry](src/routes/index.tsx) |
| Inspect the database design | [Supabase schema](supabase-schema.sql) |

The standalone preview can be explored without applying the database schema.

## Work on the full app

The [package scripts](package.json) run from this directory. The development stack uses React, TypeScript, TanStack Start, Tailwind CSS and Vite.

```sh
npm install
npm run dev
```

Use the URL printed by Vite. Run `npm run lint` and `npm run build` before previewing the bundle with `npm run preview`.

The project was built with Lovable. See the [Firebase notes](FIREBASE_SETUP.md) for integration details. Use a separate test project and fictional data when trying connected features.
