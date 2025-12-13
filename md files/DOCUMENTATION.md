# LifeList Project Documentation

## Project Overview
**LifeList** is a full-stack web application that allows users to securely track and manage their personal life goals. The application demonstrates essential web development concepts including authentication, CRUD operations, and user-specific data management.

---

## Design Decisions

### Architecture
- **Separation of Concerns**: Backend and frontend are completely separated, allowing independent development and deployment
- **RESTful API**: Backend exposes RESTful endpoints for clean, predictable interactions
- **Token-Based Authentication**: JWT tokens provide stateless authentication, improving scalability

### Technology Choices

#### Frontend: Next.js + TypeScript + Tailwind CSS
- **Next.js**: Provides server-side rendering, routing, and optimized performance
- **TypeScript**: Adds type safety, reducing runtime errors and improving code quality
- **Tailwind CSS**: Utility-first CSS framework enables rapid, consistent UI development
- **React Context API**: Manages global authentication state without external dependencies

#### Backend: Node.js + Express + MySQL
- **Node.js/Express**: Lightweight, fast, and perfect for RESTful APIs
- **MySQL**: Relational database ensures data integrity with foreign key constraints
- **bcryptjs**: Industry-standard password hashing (10 salt rounds)
- **JWT**: Secure token generation with 1-hour expiration for safety
- **CORS**: Enabled to allow secure cross-origin requests from frontend

---

## Data Model

### Database Schema

#### Users Table
```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(255) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Purpose**: Stores user accounts with hashed passwords

#### Items Table
```sql
CREATE TABLE items (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  title VARCHAR(255) NOT NULL,
  note TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  INDEX idx_user_id (user_id)
);
```

**Purpose**: Stores life goals/items for each user with automatic timestamp tracking

**Key Features**:
- Foreign key constraint ensures data integrity
- CASCADE delete removes all user items when user is deleted
- Index on user_id optimizes query performance
- Automatic timestamp tracking for audit trails

### Entity Relationship
```
Users (1) ----< (Many) Items
```
- One user can have many items
- Each item belongs to exactly one user
- User deletion cascades to their items

---

## Key Challenges & Solutions

### Challenge 1: Secure Password Storage
**Problem**: Storing passwords in plain text is a critical security vulnerability.

**Solution**: Implemented bcryptjs with 10 salt rounds to hash passwords before storage. Passwords are never stored or transmitted in plain text.

```javascript
const hashed = await bcrypt.hash(password, 10);
```

### Challenge 2: User Data Isolation
**Problem**: Ensuring users can only access their own data.

**Solution**: 
1. JWT tokens contain user ID
2. All CRUD endpoints verify user ownership with SQL queries:
```javascript
WHERE user_id = ? AND id = ?
```
3. Protected routes on frontend check authentication status

### Challenge 3: Session Management
**Problem**: Maintaining user sessions across page refreshes.

**Solution**: 
- Store JWT token in localStorage
- AuthContext checks for token on app initialization
- Token is included in all API requests via Authorization header
- Token expires after 1 hour for security

### Challenge 4: CORS Configuration
**Problem**: Browser blocks requests from frontend (localhost:3000) to backend (localhost:4000).

**Solution**: Enabled CORS middleware in Express with proper configuration:
```javascript
app.use(cors());
```

### Challenge 5: Form Validation
**Problem**: Preventing invalid data submission.

**Solution**:
- Frontend: HTML5 validation (required fields, email format)
- Backend: Validation checks before database operations
- Clear error messages returned to user

### Challenge 6: Loading States
**Problem**: Poor UX during async operations.

**Solution**: Implemented loading states and spinners for:
- Initial app load
- Authentication operations
- Data fetching
- CRUD operations

---

## Security Features

1. **Password Hashing**: bcrypt with salt rounds
2. **JWT Authentication**: Signed tokens with expiration
3. **Protected Routes**: Middleware verification on all sensitive endpoints
4. **SQL Injection Prevention**: Parameterized queries with mysql2
5. **User Data Isolation**: Server-side enforcement of data ownership
6. **Client-Side Protection**: Protected routes component prevents unauthorized access

---

## Application Features

### Authentication System
-   User Registration with email/password
-   User Login with JWT token generation
-   User Logout (token removal)
-   Automatic redirect after authentication
-   Protected routes that require authentication

### CRUD Operations
-   **Create**: Add new life goals with title and notes
-   **Read**: View all personal goals in a grid layout
-   **Update**: Edit existing goals via modal form
-   **Delete**: Remove goals with confirmation

### User Experience
-   Responsive design (mobile, tablet, desktop)
-   Loading indicators during operations
-   Error handling with user-friendly messages
-   Modern, clean UI with Tailwind CSS
-   Smooth animations and transitions

---

## API Endpoints

### Authentication
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | /api/auth/register | Create new user account | No |
| POST | /api/auth/login | Login and receive JWT token | No |
| POST | /api/auth/logout | Logout (client removes token) | Yes |

### Items (CRUD)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | /api/items | Get all items for authenticated user | Yes |
| POST | /api/items | Create a new item | Yes |
| PUT | /api/items/:id | Update an item (must own it) | Yes |
| DELETE | /api/items/:id | Delete an item (must own it) | Yes |

---

## Testing Strategy

### Manual Testing
- User registration and login flows
- CRUD operations for items
- Data isolation between users
- Protected route access control
- Responsive design across devices
- Error handling scenarios

### Test Scenarios
1. Create multiple users and verify data isolation
2. Test all CRUD operations
3. Verify authentication token expiration
4. Test responsive design breakpoints
5. Verify error messages for invalid inputs

See [TESTING.md](TESTING.md) for complete testing checklist.

---

## Future Enhancements

1. **Password Reset**: Email-based password recovery
2. **Email Verification**: Confirm email during registration
3. **Categories/Tags**: Organize goals by categories
4. **Progress Tracking**: Mark goals as in-progress or completed
5. **Due Dates**: Add deadlines to goals
6. **Search/Filter**: Search and filter goals
7. **Profile Management**: Update email, change password
8. **Data Export**: Export goals to PDF/CSV
9. **Social Features**: Share public goals
10. **Mobile App**: React Native version

---

## Project Structure

```
lifelist/
├── backend/
│   ├── server.js           # Express server & API routes
│   ├── database.sql        # MySQL schema
│   ├── .env               # Environment variables
│   └── package.json
│
├── frontend/
│   ├── app/
│   │   ├── context/
│   │   │   └── AuthContext.tsx      # Auth state management
│   │   ├── components/
│   │   │   └── ProtectedRoute.tsx   # Route protection
│   │   ├── dashboard/
│   │   │   └── page.tsx             # Dashboard with CRUD
│   │   ├── login/
│   │   │   └── page.tsx             # Login page
│   │   ├── register/
│   │   │   └── page.tsx             # Registration page
│   │   ├── layout.tsx               # Root layout
│   │   ├── page.tsx                 # Landing page
│   │   └── globals.css              # Global styles
│   ├── .env.local                   # Frontend environment
│   └── package.json
│
├── README.md                        # Project overview
├── SETUP.md                         # Setup instructions
├── TESTING.md                       # Testing checklist
└── DOCUMENTATION.md                 # This file
```

---

## Deployment Considerations

### Backend Deployment
- Use environment variables for all sensitive data
- Set secure JWT_SECRET in production
- Configure MySQL with proper credentials
- Enable HTTPS for API endpoints
- Set appropriate CORS origins

### Frontend Deployment
- Update NEXT_PUBLIC_API_URL to production API
- Enable production optimizations
- Configure CDN for static assets
- Set up SSL certificate

### Recommended Platforms
- **Backend**: Heroku, AWS EC2, DigitalOcean
- **Database**: AWS RDS, PlanetScale, DigitalOcean
- **Frontend**: Vercel, Netlify, AWS Amplify

---

## Team Contributions

_Add team member names and their contributions here_

- **[Member 1]**: Backend development, database design
- **[Member 2]**: Frontend development, UI/UX design  
- **[Member 3]**: Authentication system, testing
- **[Member 4]**: Documentation, deployment

---

## Conclusion

LifeList successfully demonstrates a complete full-stack web application with secure authentication, CRUD operations, and user-specific data management. The project meets all requirements and showcases best practices in modern web development.

### Requirements Met
-   Secure login system using Node.js authentication
-   CRUD functionality with user-specific data access
-   Clean, intuitive, responsive UI
-   Next.js frontend with Tailwind CSS
-   MySQL database with proper schema
-   JWT-based session management

---

**Last Updated**: December 13, 2025  
**Version**: 1.0.0
