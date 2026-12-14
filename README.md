# Event Manager

A web application for managing event information, registrations, and event reminders. The repository pairs a React frontend with a Node.js and Express service that integrates with Firebase and Cloudinary.

## Interface preview

<p align="center">
  <img src="frontend/public/calendrier.png" alt="Event calendar interface" width="32%">
  <img src="frontend/public/evenement.png" alt="Event management interface" width="32%">
  <img src="frontend/public/un-evenement.png" alt="Event details interface" width="32%">
</p>

## Features

- Web interface organized into pages, components, services, and shared context.
- Firebase-backed event and registration data.
- Upload and deletion of event images through Cloudinary.
- Email reminders for registered attendees when an event is scheduled for the following day.
- Separate frontend and backend applications.

## Technology

- **Frontend:** React, TypeScript, Vite
- **Backend:** Node.js, Express
- **Integrations:** Firebase Admin / Firestore, Cloudinary, Nodemailer
- **Scheduling dependency:** node-cron is included in the backend dependencies.

## Repository structure

```text
.
├── backend/
│   ├── server.js
│   ├── reminderEvents.js
│   └── package.json
├── frontend/
│   ├── public/              # Interface preview images
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── services/
│   │   └── types/
│   └── package.json
└── README.md
```

## Run locally

### Backend

```bash
cd backend
npm install
npm start
```

The service listens on port `3000` by default. Configure the Firebase service-account values, Cloudinary credentials, Gmail credentials, and any other environment variables read by the backend before starting it. Keep secrets in a local `.env` file and never commit them.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

The frontend package also provides `npm run build`, `npm run lint`, and `npm run preview`.

## API routes visible in the backend

- `POST /api/upload/images` — upload an image to Cloudinary.
- `DELETE /api/delete` — delete a Cloudinary image by its public ID.
- `GET /api/test/reminder` — invoke the reminder routine manually.

The reminder routine reads event, registration, and user documents from Firestore and emails attendees for events dated the next day. Protect the manual reminder route before exposing the service publicly.

## Configuration

The backend currently contains a frontend origin in its CORS configuration. Update that origin for your own deployment. Deploy frontend and backend with their required environment variables configured separately.

## License

No license is currently specified in this repository.
