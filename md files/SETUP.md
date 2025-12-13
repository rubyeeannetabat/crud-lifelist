# Setup Instructions

Follow these steps to get the LifeList application running:

## Step 1: Database Setup

1. Make sure MySQL is installed and running on your system
2. Open MySQL command line or MySQL Workbench
3. Run the following commands:

```bash
cd backend
mysql -u root -p
```

Then paste the contents of `backend/database.sql` or run:
```bash
mysql -u root -p < database.sql
```

4. Update `backend/.env` with your MySQL password:
   - Open `backend/.env`
   - Replace `YOUR_MYSQL_PASSWORD_HERE` with your actual MySQL password

## Step 2: Start the Backend

Open a terminal and run:

```bash
cd backend
npm install
npm run dev
```

Backend should now be running on http://localhost:4000

## Step 3: Start the Frontend

Open a NEW terminal window and run:

```bash
cd frontend
npm install
npm run dev
```

Frontend should now be running on http://localhost:3000

## Step 4: Test the Application

1. Open your browser to http://localhost:3000
2. Click "Get Started" to register a new account
3. Create an account with email and password
4. You'll be automatically logged in and redirected to the dashboard
5. Try adding, editing, and deleting life goals

## Troubleshooting

### MySQL Connection Error
- Check if MySQL is running
- Verify credentials in `backend/.env`
- Make sure the database `lifelist_db` exists

### Port Already in Use
- Backend: Change PORT in `backend/.env`
- Frontend: Next.js will automatically suggest a different port

### CORS Error
- Make sure backend is running on port 4000
- Check `frontend/.env.local` has correct API URL

## Project Demo Flow

1. **Landing Page** - Shows welcome screen with features
2. **Register** - Create a new account
3. **Login** - Sign in (auto-login after registration)
4. **Dashboard** - View/Add/Edit/Delete your life goals
5. **Logout** - Sign out securely

All set! Your LifeList application is now ready to use. 🎉
