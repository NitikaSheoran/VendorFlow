# VendorFlow: vendor onboarding (India: PAN, GSTIN, IFSC)

FastAPI + SQLAlchemy backend, React + Vite frontend. Rule-based validation, explainable decisions (Approved / Pending / Rejected), full submission history.
Sign-in is handled by [Clerk](https://clerk.com) (free tier is enough for an MVP). Checks are automated comparisons between the form and the documents. **No government, GST or bank verification service is called.**

## Authentication (Clerk)
- Vendors sign up/in through Clerk's hosted components; the backend never sees passwords. Every API call except `/health` and `/meta` needs a Clerk session token, which the backend verifies (RS256 signature via Clerk's JWKS, issuer, expiry, authorised party).
- Each vendor sees only their own submissions (other users get 404). Reviewers listed in `ADMIN_USER_IDS` can view all submissions but cannot resubmit for a vendor.
- Setup: create a Clerk application, then copy the **Publishable key** into `VITE_CLERK_PUBLISHABLE_KEY` (frontend) and the **Frontend API URL** into `CLERK_ISSUER` (backend). Find your own user id (`user_...`) in the Clerk dashboard > Users and put it in `ADMIN_USER_IDS` to act as a reviewer. No Clerk secret key is needed by this app.
- The backend refuses to start without `CLERK_ISSUER`. For quick local work without a Clerk account, set `AUTH_DISABLED=true` on the backend and leave the Clerk key unset in `npm run dev` (everyone is then an admin; this is refused on Render/Vercel).
- Add each deployed frontend origin to Clerk's allowed origins and to `CORS_ORIGINS`.

## Run locally
Backend (needs Python 3.11+ and the Tesseract engine: `sudo apt install tesseract-ocr`, `brew install tesseract`, or the Windows installer):
```bash
cd backend
python -m venv .venv && source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt                       # use requirements.txt for runtime only
cp ../.env.example .env                                   # optional; defaults work locally
uvicorn main:app --reload --port 8000
```
Check `http://localhost:8000/health`: `ocr.available` must be `true` for scanned files/images.
Frontend (Node 18+):
```bash
cd frontend
npm install
npm run dev            # http://localhost:5173, /api is proxied to localhost:8000
npm run build          # production build into dist/
```

## Tests
```bash
cd backend && python -m unittest discover -s tests -t .    # or: pytest
```
API tests need the dev requirements (httpx); without them they are skipped automatically.

## Environment variables
Backend (`.env.example`): `DATA_DIR`, `DATABASE_URL`, `UPLOAD_DIR`, `TESSERACT_CMD`, `CORS_ORIGINS`, `MAX_UPLOAD_MB`, `MAX_PDF_PAGES`, `OCR_TIMEOUT_S`, `LOG_LEVEL`, `SMTP_HOST/PORT/USER/PASS/FROM`.
Backend adds `CLERK_ISSUER`, `CLERK_JWKS_URL`, `ADMIN_USER_IDS`, `AUTH_DISABLED`.
Frontend (`frontend/.env.example`): `VITE_API_BASE_URL` (production backend URL, no trailing slash; unset locally), `VITE_CLERK_PUBLISHABLE_KEY`.

## Deploy
**Backend on Render** (Docker image already installs Tesseract):
1. Push the repo to GitHub. In Render: New > Blueprint, pick the repo; it reads `render.yaml`.
2. Set `CLERK_ISSUER`, `ADMIN_USER_IDS`, and `CORS_ORIGINS` to your Vercel URL (e.g. `https://vendorflow.vercel.app`; several origins comma-separated), and SMTP variables if you want email.
3. The blueprint attaches a persistent disk at `/data` (SQLite DB and uploads live there). Disks need a paid plan and limit you to one instance. Without a disk, data is lost on every deploy and restart.
4. Verify `https://<service>.onrender.com/health` returns `"database":"ok"` and `ocr.available: true`.

**Frontend on Vercel:** import the repo, set Root Directory to `frontend`, add `VITE_API_BASE_URL=https://<service>.onrender.com` and `VITE_CLERK_PUBLISHABLE_KEY`, deploy. Then put the Vercel URL into the backend `CORS_ORIGINS` if you have not yet.

Scaling beyond one instance: use a managed Postgres (`DATABASE_URL=postgresql://...`, add `psycopg2-binary`) and S3-compatible object storage for uploads. Upload storage is currently the local disk only; object storage is not implemented.

## How decisions work (`backend/validation.py`)
- **Approved**: every check passes: all fields, all four documents read and recognised, formats valid, identifiers and names consistent.
- **Pending**: anything else: missing or unreadable document (OCR failed/unavailable, encrypted, corrupt), unrecognised or wrong document type, format errors, PAN/GSTIN/state/name/bank mismatches.
- **Rejected**: only when the Certificate of Incorporation and the GST Certificate both clearly name a different company, agree with each other, and were read reliably (text, or OCR confidence >= 60). One mismatch, a low-quality scan, or disagreeing documents give Pending.
- Names ignore legal suffixes (Pvt/Private, Ltd/Limited, "M/s"). A PAN card for an individual (4th character P) is not compared with the business name.
- Document type uses weighted indicators; weak evidence means "needs manual review", not "wrong document".

## Extraction (`backend/extract.py`)
File type is detected from content (not extension). Text PDFs use PyMuPDF; pages without usable text are rendered at 200 DPI and OCR'd. Images are grayscaled, upscaled if small, contrast-normalised, and tried as grayscale then Otsu-binarised; if the result is poor, 90/180/270 degree rotations are tried. Results carry a status (`ok`, `empty_file`, `unsupported`, `corrupt`, `encrypted`, `ocr_unavailable`, `ocr_failed`) and a user-facing message; none of these means "invalid document". Tesseract is located through `TESSERACT_CMD` or PATH and reported at startup and on `/health`. Logs contain statuses and counts, never document text.

## API
`GET /health`, `GET /meta`, `POST /submissions`, `GET /submissions`, `GET /submissions/{id}`, `GET /submissions/{id}/results`, `POST /submissions/{id}/resubmit` (documents not re-uploaded carry over; a new version is created).
PAN, GSTIN, account number and email are masked in responses; a masked value sent back on resubmit means "keep the stored value".

## Known limitations
- Authentication is Clerk's; there is no rate limiting on the API itself and no audit log of who viewed what.
- Upgrading: the `vendors` table gained `owner_id`; delete the old database (no migrations). Existing submissions have no owner.
- Extracted text and form values are stored unencrypted in the database for re-validation.
- OCR runs inside the request (a few seconds per scanned document). No background queue.
- OCR digit/letter confusions (O/0 etc.) in identifiers produce Pending, not a fuzzy match.
- English-only OCR. No PAN/GSTIN checksum or live verification.
