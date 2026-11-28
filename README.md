# Face Attendance: Browser Demo (v1)

**The first version of my face-recognition attendance system: detection and matching run entirely in the browser with `face-api.js`.**

> This version is superseded. The current system, with server-side ArcFace recognition, passive liveness (anti-spoofing) and a measured matching threshold, is **[attendance-face-recognition (BioAccess)](https://github.com/Krishna-3334/attendance-face-recognition)**.

## What it does

- Enrol faces from the webcam and mark attendance by face match
- Face detection and descriptors computed client-side with `face-api.js` (models in `public/models`, stored via Git LFS)
- React + Vite UI with attendance charts

## Run it locally

```bash
npm install
npm run dev
```

Build for production:

```bash
npm run build
```

If you run into dependency conflicts, try `npm install --legacy-peer-deps`, or delete `node_modules` and `package-lock.json` and reinstall.

## Stack

React 18 · Vite · face-api.js · Framer Motion · Recharts
