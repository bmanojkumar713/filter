# File Manager (Search & Upload)

Simple client-side file manager built with React + Vite. Supports uploading images, videos, audio and other documents; search by filename, type filters, preview, download and delete. Files persist in `localStorage`.

Getting started

```bash
npm install
npm run dev
```

Open the URL printed by Vite (usually http://localhost:5173).

Notes

- This is a client-only demo. Uploaded files are stored in `localStorage` as Data URLs — not suitable for large production uploads. For persistent storage and large files, add a backend (S3, server filesystem, or similar) and upload via XHR/Fetch.
