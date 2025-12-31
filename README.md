# Blood Donation Backend

Node.js + Express backend API for the LifeDrop blood donation platform.

## Setup

1. Install dependencies:
```bash
npm install
```

2. Create a `.env` file in the backend directory:
```env
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=blood_donation
DB_PORT=3306
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
ALLOWED_ORIGINS=http://localhost:3000
```

For production on Render, update:
```env
PORT=5000
DB_HOST=your-database-host
DB_USER=your-database-user
DB_PASSWORD=your-database-password
DB_NAME=blood_donation
DB_PORT=3306
JWT_SECRET=your-strong-random-secret-key
ALLOWED_ORIGINS=https://your-frontend-url.onrender.com
```

3. Set up your MySQL database using `database.sql`

## Development

Run the development server:
```bash
npm run dev
```

The API will be available at `http://localhost:5000`

## Production

Run the production server:
```bash
npm start
```

## Deploy to Render

1. Create a new **Web Service** on Render
2. Connect your repository
3. Set the root directory: `backend`
4. Set the build command: `npm install`
5. Set the start command: `npm start`
6. Add environment variables:
   - `PORT` = `5000` (or let Render assign it)
   - `DB_HOST` = Your database host
   - `DB_USER` = Your database user
   - `DB_PASSWORD` = Your database password
   - `DB_NAME` = `blood_donation`
   - `DB_PORT` = `3306`
   - `JWT_SECRET` = A strong random secret key
   - `ALLOWED_ORIGINS` = `https://your-frontend-url.onrender.com`

## Environment Variables

- `PORT` - Server port (default: 5000)
- `DB_HOST` - Database host
- `DB_USER` - Database user
- `DB_PASSWORD` - Database password
- `DB_NAME` - Database name
- `DB_PORT` - Database port (default: 3306)
- `JWT_SECRET` - Secret key for JWT tokens (required)
- `ALLOWED_ORIGINS` - Comma-separated list of allowed CORS origins

## API Endpoints

- `GET /api/health` - Health check
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user
- `POST /api/donations/schedule` - Schedule a donation (requires auth)
- `GET /api/donations/my-donations` - Get user's donations (requires auth)
- `GET /api/donations/all` - Get all donations (requires auth)

