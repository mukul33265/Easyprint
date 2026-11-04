# EasyPrint

<p align="center">
  <strong>A smart digital printing platform that connects customers with local printing shops.</strong>
</p>

<p align="center">
  <a href="https://github.com/mukul33265/easyprint">GitHub Repository</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express.js-5-000000?logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Socket.IO-Realtime-010101?logo=socketdotio&logoColor=white" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/Cloudinary-File%20Storage-3448C5?logo=cloudinary&logoColor=white" alt="Cloudinary" />
</p>

---

## Overview

**EasyPrint** is a web-based printing platform designed to simplify the process of getting documents printed at local shops.

Customers can access a shop using its QR code, upload documents, choose printing preferences, and submit a print job. Shop owners receive incoming jobs on a real-time dashboard and can manage job status. The platform connects the customer-facing upload flow with the shop's printing workflow, including browser-to-printer communication through **QZ Tray**.

## The Problem

Getting documents printed often involves carrying files on a USB drive, sharing them manually, or waiting while shop staff receive and configure each document.

EasyPrint streamlines this workflow by allowing customers to submit print-ready documents digitally and giving shop owners a central place to manage incoming requests.

## Key Features

### Customer

- **QR-based shop access:** Open a shop-specific page by scanning its QR code.
- **Google authentication:** Sign in using Google OAuth.
- **Document uploads:** Upload PDF, JPG, and PNG files.
- **Print customisation:** Configure colour mode, number of copies, single- or double-sided printing, page orientation, pages per sheet, and custom page ranges.
- **Automatic page and price calculation:** Determine document page counts and calculate job prices using the shop's configured rates.
- **Job tracking:** View submitted jobs and receive live status updates.
- **Temporary job lifecycle:** Print jobs are created with an expiry timestamp.

### Shop Owner

- **Dedicated owner authentication:** Separate Google sign-in flow for shop owners.
- **Real-time dashboard:** Receive new print jobs without manually refreshing the page.
- **Job management:** View customer submissions and update print status.
- **Shop pricing:** Configure black-and-white and colour printing rates.
- **QR code access:** Provide customers with a shop-specific QR code.
- **Direct printing workflow:** Retrieve documents and communicate with locally configured printers through QZ Tray.

### Platform

- **Real-time communication:** Socket.IO events notify customers and shop owners about job creation and print-status changes.
- **Cloud document storage:** Upload documents to Cloudinary rather than storing file contents in the application server.
- **Role-based access:** Authentication and owner-specific middleware protect shop management and printing operations.
- **QZ Tray signing:** Backend endpoints provide the certificate and digital signatures required by the QZ Tray integration.

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite, React Router 7 |
| Styling | Tailwind CSS 4 |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Authentication | Google OAuth, JSON Web Tokens, cookie-based sessions |
| Real-time | Socket.IO |
| File uploads | Multer |
| Cloud storage | Cloudinary |
| Printing integration | QZ Tray, QZ Tray JavaScript library |
| Document processing | pdf-lib |
| HTTP client | Axios |
| QR codes | qrcode.react, html5-qrcode |

## Application Architecture

EasyPrint uses a client-server architecture with separate customer and shop-owner workflows.

1. The React application provides customer pages, owner pages, dashboards, and QR-code access.
2. Customers upload documents and print preferences through the frontend.
3. The Express API authenticates the request, validates the shop, processes uploaded files, and stores them in Cloudinary.
4. MongoDB stores users, shop owners, print jobs, document metadata, print preferences, and job status.
5. Socket.IO notifies the relevant shop and customer when a job is created or its status changes.
6. The shop owner retrieves the document through a protected endpoint and uses the QZ Tray integration to communicate with the local printer.

## Repository Structure

```text
easyprint/
├── Backend/
│   ├── controllers/
│   ├── db/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   ├── .env.example
│   ├── app.js
│   └── package.json
│
├── Frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── api.js
│   │   ├── socket.js
│   │   └── App.jsx
│   └── package.json
│
└── README.md
```

## Getting Started

### Prerequisites

- Node.js and npm
- MongoDB (local instance or MongoDB Atlas)
- Cloudinary account
- Google OAuth 2.0 client credentials
- QZ Tray installed on the shop computer for local printing
- A printer configured and accessible from the shop computer

### 1. Clone the repository

```bash
git clone https://github.com/mukul33265/easyprint.git
cd easyprint
```

### 2. Set up the backend

```bash
cd Backend
npm install
```

Create a `.env` file in the `Backend/` directory. Use `.env.example` as a starting point.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
CLIENT_URL=http://localhost:5173

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

QZ_PRIVATE_KEY_PATH=./certs/private-key.pem
QZ_CERT_PATH=./certs/digital-certificate.txt
```

Place your QZ Tray signing private key and digital certificate in the configured locations. Keep the private key secret and do not commit it to Git.

Start the backend development server:

```bash
npm run dev
```

The backend uses port `5000` by default.

### 3. Set up the frontend

Open a second terminal:

```bash
cd Frontend
npm install
```

Create a `.env` file in the `Frontend/` directory:

```env
VITE_API_URL=http://localhost:5000
VITE_GOOGLE_CLIENT_ID=your_google_oauth_client_id
```

Start the frontend:

```bash
npm run dev
```

Vite will display the local development URL in your terminal (usually `http://localhost:5173`).

### 4. Configure Google OAuth

Create a Google OAuth client ID in the Google Cloud Console and add the local frontend origin to the authorised JavaScript origins. Use the same client ID for the backend and frontend environment variables.

### 5. Configure QZ Tray

Install and run QZ Tray on the computer connected to the printer. Configure the QZ Tray certificate and private-key paths in the backend environment.

The backend exposes protected endpoints for retrieving the certificate and signing QZ Tray requests. The private key must remain on the server; never expose it in frontend code or commit it to the repository.

## Environment Variables

| Variable | Location | Purpose |
|---|---|---|
| `PORT` | Backend | Express server port |
| `MONGO_URI` | Backend | MongoDB connection string |
| `JWT_SECRET` | Backend | Secret used for JWT signing and verification |
| `CLIENT_URL` | Backend | Frontend origin allowed by CORS and Socket.IO |
| `CLOUDINARY_CLOUD_NAME` | Backend | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Backend | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Backend | Cloudinary API secret |
| `QZ_PRIVATE_KEY_PATH` | Backend | Path to QZ Tray signing private key |
| `QZ_CERT_PATH` | Backend | Path to QZ Tray digital certificate |
| `VITE_API_URL` | Frontend | Backend base URL for API and Socket.IO |
| `VITE_GOOGLE_CLIENT_ID` | Frontend | Google OAuth client ID |

Never commit real credentials, private keys, or production environment files.

## Important API Routes

The backend exposes REST endpoints for authentication, uploads, shop management, print jobs, and QZ Tray integration.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/user/auth/google` | Authenticate a customer with Google |
| POST | `/owner/auth/google` | Authenticate a shop owner with Google |
| GET | `/auth/me` | Retrieve the current authenticated account |
| POST | `/auth/logout` | Log out the current account |
| POST | `/user/file/:shopCode` | Upload documents and create a print job |
| GET | `/checkShop?shopCode=:shopCode` | Check whether a shop code exists |
| GET | `/get-my-jobs` | Retrieve jobs for the authenticated shop owner |
| GET | `/user/get-my-jobs` | Retrieve the customer's jobs |
| PUT | `/update-pricing` | Update shop printing rates |
| GET | `/get-pricing` | Retrieve shop printing rates |
| PATCH | `/jobs/:jobId/print-status` | Update a print job's status |
| GET | `/qz/certificate` | Retrieve the QZ Tray certificate |
| GET | `/qz/sign` | Sign a QZ Tray request |
| GET | `/qz/document/:jobId/:documentIndex` | Retrieve a protected document URL for printing |

Feedback routes are mounted under `/api/v1`. Refer to the files in `Backend/routes/` for request payloads, middleware requirements, and response formats.

## Real-Time Events

Socket.IO keeps the customer and shop-owner interfaces in sync.

| Event | Direction | Purpose |
|---|---|---|
| `join-shop` | Client → Server | Join a shop-specific room |
| `new-job` | Server → Shop room | Notify the shop about a new print request |
| `job-created` | Server → User room | Notify the customer that a job was created |
| `job-status-update` | Server → User and Shop rooms | Broadcast print-status changes |

## Security and File Handling

- Keep Cloudinary credentials and QZ Tray private keys on the backend.
- Protect owner operations with authentication and owner-role middleware.
- Use HTTPS in production and configure CORS for trusted frontend origins.
- Uploaded files are handled in memory before being transferred to Cloudinary.
- The upload middleware currently accepts PDF, JPEG, and PNG files and limits each uploaded file to 800 KB.
- QZ Tray certificate and signing endpoints are protected by authentication and owner authorization.

## Future Improvements

- Add more detailed print-job analytics for shop owners.
- Improve document preview and print-setting validation.
- Expand automated tests for upload, pricing, and job-status workflows.
- Add deployment and operational monitoring.

## Author

**Mukul Kumar**  
B.Tech, Computer Science and Engineering  
[GitHub](https://github.com/mukul33265) · [LinkedIn](https://www.linkedin.com/in/mukul-kumar-nitj)

---

<p align="center">
  Built to make local document printing simpler, faster, and more connected.
</p>
