# UniCore: University Student Services Platform

UniCore is a full-stack web application that brings everyday student services into one place: accommodation, food ordering, education programs and study tools. It was built as a university group project by a team of four (February to April 2026).

**Live demo (frontend only):** https://shaknarizath.github.io/UniCore/

The demo shows the interface. Login and data features need the backend and database, which are not hosted.

## My Contribution

I worked as a full-stack developer, mainly on the **accommodation module**:

- Room listings, where house owners can add, edit and delete rooms with image uploads
- Booking requests and inquiries between students and house owners
- Promotional offers for rooms
- Owner analytics with PDF report export
- Interactive maps showing room locations, using Leaflet
- Student notifications and form validation

## Platform Features

- **User roles:** student, house owner, shop owner, education provider and admin
- **Accounts:** registration, admin approval and password reset by email
- **Accommodation:** room browsing, map view, booking requests and offers
- **Food ordering:** restaurant menus, combo meals, offers, orders and polls
- **Education:** programs, study materials and lecture requests
- **Study tools:** study tracker, timetable and to-do list
- **Student support:** lost and found, financial support and budget tracking
- **AI assistant:** chat assistant for signed-in users, with saved chat history and rate limiting

## Tech Stack

| Area | Technologies |
|---|---|
| Frontend | React 19, React Router, Tailwind CSS, Axios |
| UI and tools | Leaflet, Lucide icons, React Hot Toast, jsPDF, Yup |
| Backend | Node.js, Express 5, REST API |
| Database | MongoDB, Mongoose |
| Security | JWT authentication, bcrypt password hashing, role-based access control |
| Files and email | Multer, Cloudinary, Nodemailer |
| Validation | Joi, Yup |
| AI | Ollama or Groq API |

## Project Structure

```
backend/    Express API, MongoDB models, controllers and routes
frontend/   React application
```

## Run Locally

**Requirements:** Node.js and a MongoDB database (local or MongoDB Atlas).

### 1. Backend

```bash
cp backend/.env.example backend/.env
```

Set at least these values in `backend/.env`:

- `MONGO_URI`: your MongoDB connection string
- `JWT_SECRET`: a long random string

Then run:

```bash
cd backend
npm install
npm run seed   # creates sample accounts
npm run dev
```

If the connection fails on a brand new database, create an empty collection named `roomrequests` and try again.

### 2. Frontend

In a second terminal:

```bash
cd frontend
npm install
npm start
```

The app opens at `http://localhost:3000` and expects the API on port `5000`. On macOS, AirPlay Receiver may already be using that port.

### Optional Services

- **AI assistant:** run Ollama locally, or set `AI_PROVIDER=groq` and `GROQ_API_KEY`
- **Password reset emails:** set the `EMAIL_*` values
- **Cloud image storage:** set `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY` and `CLOUDINARY_API_SECRET`
