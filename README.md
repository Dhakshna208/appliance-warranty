# Appliance Warranty Tracker

A full-stack MERN application to track appliance warranties, generate QR codes, and log service history.

## Features
- **Dashboard**: Track all appliances and view expiry status.
- **QR Codes**: Generate printable stickers for appliances. Scan to view details.
- **Service Logs**: Keep track of repairs and costs.
- **Reminders**: Automated email alerts for expiring warranties.
- **Mobile Friendly**: Designed for easy scanning on mobile devices.

## Setup Locally

### Prerequisites
- Node.js installed
- MongoDB URI (local or Atlas)

### 1. Server Setup
```bash
cd server
npm install
# Create .env file with:
# MONGO_URI=...
# JWT_SECRET=...
# EMAIL_USER=... (for notifications)
npm run dev
```

### 2. Client Setup
```bash
cd client
npm install
npm run dev
```

## Deployment

### Backend (Render/Vercel)
- Push `server` folder.
- Set environment variables (`MONGO_URI`, `JWT_SECRET`, `FRONTEND_URL`).

### Frontend (Vercel)
- Push `client` folder.
- Set build command: `npm run build`.
- Set output directory: `dist`.

## Usage
1. Register an account.
2. Add an appliance with warranty date.
3. Print the QR code sticker.
4. Scan scanning with phone camera using the app's scanner or native camera (public link).
