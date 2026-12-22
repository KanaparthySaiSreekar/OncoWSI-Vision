# OncoWSI Vision

A React front end for looking at whole-slide pathology images and reviewing AI biomarker detections on them.

> Research and design prototype. Not a medical device, and not for diagnosis.

## Status

**This repository is the front end only.** The interface, state management and API client are written, against the backend described in [docs/API_SPEC.md](docs/API_SPEC.md). That backend and the detection models are not included, so login, upload and inference need a server that implements the spec.

**Known issue:** `npm run build` stops on strict TypeScript errors such as unused imports.

## What the interface covers

- **Viewer:** deep-zoom slides with OpenSeadragon, detection and region overlays
- **Upload:** drag-and-drop slide upload
- **Inference console:** start a run and follow its progress over WebSocket
- **Reports:** build a report and export it to PDF
- **Workspaces:** save and reopen a review session
- **Login:** form, token handling and session state

## Stack

React, TypeScript, Vite, Redux Toolkit, React Query, OpenSeadragon, Recharts, Socket.IO client, jsPDF.

## Run it

```bash
cd frontend
npm install
npm run dev                    # http://localhost:5173
```

Set `VITE_API_BASE_URL` and `VITE_WS_URL` in `frontend/.env.local` to point at your backend.

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [API specification](docs/API_SPEC.md)
- [Component contracts](docs/COMPONENT_CONTRACTS.md)
- [Wireframes](docs/WIREFRAMES.md)

## License

All rights reserved.
