# LifeList - Personal Life Goals Tracker

A full-stack web application built with Next.js, Node.js, Express, and MySQL that allows users to manage their personal life goals securely.

## Features

- 🔐 **Secure Authentication**: JWT-based user authentication with bcrypt password hashing
- 📝 **CRUD Operations**: Create, Read, Update, and Delete personal life goals
- 🔒 **User-Specific Data**: Each user can only access and manage their own data
- 🎨 **Modern UI**: Built with Next.js and Tailwind CSS for a responsive design
- ⚡ **Fast & Efficient**: MySQL database for reliable data storage

## Tech Stack

### Frontend
- Next.js 16
- TypeScript
- Tailwind CSS
- React Context API for state management

### Backend
- Node.js
- Express.js
- MySQL2
- JWT for authentication
- bcryptjs for password hashing

## Getting Started

### Prerequisites
- **Node.js** (v18 or higher) - [Download here](https://nodejs.org/)
- **XAMPP** (for MySQL Server) - [Download here](https://www.apachefriends.org/)
- **npm** (comes with Node.js)

---

## 📦 Quick Setup (Recommended)

### Step 1: Install Dependencies

Run the provided setup script:
```bash
setup.bat
```

Or manually install:
```bash
# Install backend dependencies
cd backend
npm install
cd ..

# Install frontend dependencies
cd frontend
npm install
cd ..
```

---

## 🗄️ Database Setup with XAMPP

### Option 1: Using phpMyAdmin (Easiest)

1. **Start XAMPP**
   - Open XAMPP Control Panel
   - Click **"Start"** next to **MySQL** (wait for it to turn green)

2. **Open phpMyAdmin**
   - Click **"Admin"** button next to MySQL in XAMPP
   - Or go to: http://localhost/phpmyadmin

3. **Create Database**
   - Click **"SQL"** tab at the top
   - Copy the entire contents of `backend/database.sql`
   - Paste into the SQL query box
   - Click **"Go"** button

4. **Verify Database**
   - You should see `crud_db` in the left sidebar
   - Click it to see `users` and `items` tables

### Option 2: Using MySQL Command Line

```bash
# Navigate to XAMPP MySQL bin folder
cd C:\xampp\mysql\bin

# Login to MySQL (press Enter if no password)
mysql -u root -p

# Run the SQL file
source D:/codes/crud/backend/database.sql

# Exit MySQL
exit
```

---

## ⚙️ Backend Configuration

1. **Open `backend/.env` file**

2. **Update MySQL Password**
   ```env
   DB_HOST=localhost
   DB_USER=root
   DB_PASS=
   DB_NAME=crud_db
   JWT_SECRET=YourStrongSecretHere
   PORT=4000
   ```

   **Note:** 
   - If XAMPP MySQL has **no password** (default), leave `DB_PASS=` empty
   - If you set a password, enter it: `DB_PASS=your_password`

3. **Start Backend Server**

   **Option A:** Using batch file
   ```bash
   start-backend.bat
   ```

   **Option B:** Manual start
   ```bash
   cd backend
   npm run dev
   ```

   ✅ **Backend running on:** http://localhost:4000

---

## 🎨 Frontend Configuration

1. **The `.env.local` file is already configured**
   ```env
   NEXT_PUBLIC_API_URL=http://localhost:4000
   ```

2. **Start Frontend Server**

   **Option A:** Using batch file
   ```bash
   start-frontend.bat
   ```

   **Option B:** Manual start
   ```bash
   cd frontend
   npm run dev
   ```

   ✅ **Frontend running on:** http://localhost:3000

---

## 🚀 Running the Application

### Method 1: Using Batch Files (Easiest)

1. Double-click `start-backend.bat` (opens in one terminal)
2. Double-click `start-frontend.bat` (opens in another terminal)
3. Open browser: http://localhost:3000

### Method 2: Manual (Two Terminals)

**Terminal 1 (Backend):**
```bash
cd backend
npm run dev
```

**Terminal 2 (Frontend):**
```bash
cd frontend
npm run dev
```

**Open Browser:**
```
http://localhost:3000
```

---

## ✅ Testing the Application

1. **Register a New Account**
   - Click "Get Started" or "Sign Up"
   - Enter email (e.g., test@example.com)
   - Create password (min 6 characters)

2. **Login**
   - You'll be auto-logged in after registration
   - Or use login page with your credentials

3. **Use Dashboard**
   - Add new life goals with "Add New Goal"
   - Edit existing goals
   - Delete completed goals
   - Logout when done

---

## 🔧 Troubleshooting

### ❌ MySQL Connection Error
**Problem:** `Error: connect ECONNREFUSED`

**Solutions:**
1. Make sure XAMPP MySQL is running (green in control panel)
2. Check `backend/.env` - ensure `DB_PASS` is correct (empty for default XAMPP)
3. Verify database `crud_db` exists in phpMyAdmin
4. Port 3306 should not be blocked

### ❌ Backend Port Already in Use
**Problem:** `Error: listen EADDRINUSE: address already in use :::4000`

**Solutions:**
1. Close any other app using port 4000
2. Change port in `backend/.env`: `PORT=5000`
3. Update `frontend/.env.local`: `NEXT_PUBLIC_API_URL=http://localhost:5000`

### ❌ Frontend Port Already in Use
**Problem:** Port 3000 is already in use

**Solution:**
- Next.js will automatically suggest port 3001
- Press `Y` to accept, or change manually

### ❌ CORS Error
**Problem:** Cross-origin request blocked

**Solutions:**
1. Make sure backend is running on port 4000
2. Check `frontend/.env.local` has correct URL
3. Restart both servers

### ❌ Database Tables Don't Exist
**Problem:** `Table 'crud_db.users' doesn't exist`

**Solution:**
- Run `backend/database.sql` in phpMyAdmin again
- Check database name is `crud_db`

---

## 📊 XAMPP Configuration Summary

| Setting | Value |
|---------|-------|
| MySQL Port | 3306 (default) |
| Username | root |
| Password | (empty by default) |
| Database Name | crud_db |
| phpMyAdmin URL | http://localhost/phpmyadmin |

---

## 🌐 Access URLs

| Service | URL |
|---------|-----|
| **Frontend** | http://localhost:3000 |
| **Backend API** | http://localhost:4000 |
| **phpMyAdmin** | http://localhost/phpmyadmin |

---

## 📝 Environment Files Reference

### `backend/.env`
```env
DB_HOST=localhost
DB_USER=root
DB_PASS=              # Empty for default XAMPP
DB_NAME=crud_db
JWT_SECRET=YourStrongSecretHere
PORT=4000
```

### `frontend/.env.local`
```env
NEXT_PUBLIC_API_URL=http://localhost:4000
```

## Usage

1. **Register**: Create a new account with your email and password
2. **Login**: Sign in with your credentials
3. **Dashboard**: View all your life goals
4. **Add Goal**: Click "Add New Goal" to create a new item
5. **Edit**: Modify existing goals
6. **Delete**: Remove goals you've completed or no longer want to track
7. **Logout**: Securely log out when done

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user (authenticated)

### Items (CRUD)
- `GET /api/items` - Get all items for authenticated user
- `POST /api/items` - Create a new item
- `PUT /api/items/:id` - Update an item
- `DELETE /api/items/:id` - Delete an item

## Project Structure

```
├── backend/
│   ├── server.js          # Express server and API routes
│   ├── database.sql       # MySQL schema
│   ├── .env              # Environment variables
│   └── package.json
│
└── frontend/
    ├── app/
    │   ├── context/
    │   │   └── AuthContext.tsx    # Authentication context
    │   ├── components/
    │   │   └── ProtectedRoute.tsx # Route protection
    │   ├── dashboard/
    │   │   └── page.tsx           # Dashboard page
    │   ├── login/
    │   │   └── page.tsx           # Login page
    │   ├── register/
    │   │   └── page.tsx           # Register page
    │   ├── layout.tsx             # Root layout
    │   └── page.tsx               # Landing page
    └── package.json

## Security Features

- Password hashing with bcrypt
- JWT token-based authentication
- Protected API routes
- User-specific data isolation
- CORS enabled for frontend-backend communication

## License

MIT

## Contributors

[Add your team member names here]
