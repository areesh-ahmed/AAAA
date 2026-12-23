# Xalveriq Pharmacy Portal

[Live demo](https://xalveriq-pharmacy-portal.vercel.app/) · [Owner sign-in](https://xalveriq-pharmacy-portal.vercel.app/login)

This private repository contains the compiled portal deployed to Vercel in `dpl_2pRmzSrLHsSPLbL8fLFrEPF1bax7`. All 51 imported application and configuration files match the deployment file IDs. The original TypeScript development project and its Git history were absent from the deployment.

| Path | Contents |
| --- | --- |
| `api/index.mjs` | Bundled Node.js API, including the demo handler |
| `public/` | Storefront, dashboard, styles, images, fonts and fictional sample inventory |
| `package.json` | Node.js 24 runtime and module settings |
| `vercel.json` | Static output, routes, function settings and headers |

## Before running a preview

The handler copies **`data/portal.db`** to temporary storage when it starts. The database and local secrets are intentionally excluded from version control. Supply a compatible, sanitised SQLite seed privately before starting the app. A fresh clone alone cannot start the API. Changes to the temporary copy can disappear when the function instance is replaced.

The bundled handler uses demo mode, the Sharma demo store and the existing portal origin. Review those settings in the original source before using a different domain or real customer data. Keep the current production deployment separate until a preview has passed sign-in, catalogue search and stock publication checks.

## Verify JavaScript syntax

With Node.js 24, run `node --check api/index.mjs` from the repository root. This is a syntax check only. The deployment has prebuilt frontend assets and no frontend build script.
