# VendorFlow

VendorFlow is a full-stack vendor onboarding application for Indian businesses. It collects company, PAN, GSTIN, IFSC and bank details; accepts company, PAN, GST and bank documents; extracts text with Tesseract OCR; and produces an explainable **Approved**, **Pending** or **Rejected** decision.

The application compares submitted data with uploaded documents. It does not call government, GST or bank verification APIs.

## Features

- Clerk sign-in and protected API requests
- Vendor-specific submission history and reviewer access
- PDF, JPG, PNG and TXT uploads
- PyMuPDF text extraction and Tesseract OCR
- PAN, GSTIN, GST state code, IFSC and bank-detail validation
- Company-name and identifier comparison across documents
- Submission versioning and resubmission with retained documents
- Masked sensitive fields in API responses
- Optional email notifications
- Reviewer dashboard and explainable validation results

## Tech Stack

- Frontend: React 18, Vite, Clerk
- Backend: FastAPI, SQLAlchemy, Uvicorn
- Database: SQLite
- Documents: PyMuPDF, Pillow and Tesseract OCR
- Deployment configuration: Docker, Render Blueprint and Vercel
**The backend could not be deployed on Render because Render Blueprint deployment is not free.**

## Project Structure

```text
backend/   FastAPI API, authentication, database, OCR and validation
frontend/  React and Vite user interface
render.yaml  Render Docker deployment configuration
```

## Run Locally

Requirements: Python 3.11+, Node.js 18+, and Tesseract OCR.

### Backend

```powershell
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements-dev.txt
uvicorn main:app --reload --port 8000
```

Set `AUTH_DISABLED=true` in `backend/.env` for local development without Clerk. This mode makes every local request an admin request and is rejected in hosted environments.

Check the backend at `http://localhost:8000/health`.

### Frontend

```powershell
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. Vite proxies `/api` to `http://localhost:8000` during local development.


## Validation Rules

- **Approved:** required fields are complete, formats are valid, documents are readable and recognised, and identifiers and names match.
- **Pending:** a document is missing or unreadable, document type is uncertain, or a mismatch needs manual review.
- **Rejected:** the incorporation certificate and GST certificate reliably and consistently identify a different company.

OCR extraction failures are treated as unreadable documents, not as proof that a document is invalid.

## Deployment

The frontend is configured for deployment on Vercel. 

The backend is Docker-ready and includes a `render.yaml` Blueprint. **The backend could not be deployed on Render because Render Blueprint deployment is not free.** The Blueprint uses the Starter plan and a persistent disk for SQLite data and uploaded files.

Without a persistent disk, SQLite and uploaded documents may be lost when the service restarts or redeploys. For production scaling, use managed PostgreSQL and external object storage; these integrations are not currently implemented.

## Main API Routes

```text
GET  /health
GET  /meta
GET  /me
POST /submissions
GET  /submissions
GET  /submissions/{id}
GET  /submissions/{id}/results
POST /submissions/{id}/resubmit
```
