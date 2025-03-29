The following environment variables are available:

| Name | Description |
| -------------------------- | ------------ |
| `VITE_BACKEND_BASEURL`     | Gibt die Base URL vom Backend an. <br/> **default:** `/api-local`|
| `VITE_FRONTEND_VERSION`    | Gibt die Version vom Frontend an <br/> **default:** `development`|
| `VITE_FRONTEND_COMMIT_SHA` | Gibt den Git Commit sha an <br/> **default:** `<current sha>`|
| `VITE_FRONTEND_BRANCH`     | Gibt den Git Commit sha an <br/> **default:** `<current git branch>`|
| `VITE_FRONTEND_BUILD_TIME` | Angabe, wann das Frontend gebaut wurde <br/> **default:** `<current time>`|
| `NODE_ENV`                 | Gibt die Entwicklungsumgebung an. Kann `production`, `staging` oder `development` sein. |


- Aktuell verwendet VITE_BACKEND_BASEURL und NODE_ENV