# ORBIS SIGN

A mobile-first, Liquid Glass-inspired IPA signing workspace. This repository replaces the original OpenSign PDF e-signature product with the ORBIS SIGN concept.

## Stack
- React + Vite frontend
- Firebase Authentication (Google provider)
- Firebase Admin ID-token verification on the API
- Per-Firebase-UID private server-side storage
- AES-256-GCM encryption for P12, MobileProvision and P12 password
- IPA metadata extraction from `Payload/*.app/Info.plist`
- Optional real signing through a server-installed `zsign` executable

## Run locally
1. Install Node.js 20 or 22.
2. `npm install`
3. Copy `.env.example` to `.env`.
4. Fill in the Firebase Web app values (`VITE_FIREBASE_*`).
5. Put the Firebase Admin service-account JSON in `FIREBASE_SERVICE_ACCOUNT` (or its base64 encoding).
6. Generate a stable encryption key, e.g. `openssl rand -base64 32`, and set it as `CERT_ENCRYPTION_KEY`.
7. `npm run dev`

The Vite frontend runs on port 5173 and proxies `/api` to the Express API on port 8787.

## Firebase setup
- Create a Firebase project.
- Enable Authentication > Google.
- Add the development and production domains to Authorized domains.
- Create a service account for the backend and configure `FIREBASE_SERVICE_ACCOUNT`.
- Do not commit `.env` or service-account credentials.

The API verifies Firebase ID tokens. User records are stored in server-side folders keyed by the verified Firebase UID, not by email. For multi-instance/production deployments, replace the local `DATA_DIR` filesystem store with private object storage and a transactional database.

## Signing setup
Actual signing is deliberately not simulated. Install and configure a compatible `zsign` binary on the server, set `ZSIGN_PATH`, and ensure the server is allowed to execute it. The current backend invokes zsign with the selected P12, its encrypted-at-rest password, and the MobileProvision imported together with that certificate.

A shared PHP-only hosting plan generally cannot run this Node API or execute zsign. Use a Node-capable VPS/container/host for the backend. Static frontend hosting alone is insufficient for secure certificate storage and actual signing.

## Uploads and HTTP 413
- Multer has a configurable `MAX_UPLOAD_MB` limit (default 1024 MB).
- IPA analysis uploads are temporary and deleted after extraction.
- For production with very large files, move IPA upload to private resumable object storage; do not route multi-GB payloads through a serverless request body.
- Configure the reverse proxy's body-size limit consistently with `MAX_UPLOAD_MB`.

## Security notes
- P12 bytes, MobileProvision bytes and password are encrypted with AES-256-GCM before persistent storage.
- The 32-byte `CERT_ENCRYPTION_KEY` must remain stable and backed up securely. If lost, stored certificates cannot be decrypted.
- Keep `DATA_DIR` outside the public web root, restrict filesystem permissions, use HTTPS, and back up encrypted data.
- The certchecker integration sends the selected certificate files and password to `sideloading.net` only when the validation endpoint is explicitly called.
- The signing endpoint requires an authenticated Firebase user and only accesses that user's certificate directory.
- Configure rate limits, file retention, malware scanning and audit logging before public production use.

## Current implementation boundaries
- Certificate records currently show imported status; detailed certificate parsing/expiry/team metadata is not yet implemented.
- Signing history is written after a successful zsign exit.
- Account deletion from Firebase Authentication is not implemented in this initial conversion; use Firebase Console/admin tooling until a verified deletion workflow is added.
- The PWA manifest is present; add app icons and a service worker before publishing as an installable production PWA.
