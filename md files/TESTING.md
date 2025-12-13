# Testing Checklist

## Pre-Testing Setup
- [ ] MySQL server is running
- [ ] Database schema has been created (run `backend/database.sql`)
- [ ] Backend `.env` file is configured with correct MySQL credentials
- [ ] Backend server is running on port 4000
- [ ] Frontend server is running on port 3000

## Authentication Testing

### Registration
- [ ] Navigate to http://localhost:3000
- [ ] Click "Get Started" button
- [ ] Fill in email (e.g., test@example.com) and password
- [ ] Verify passwords match
- [ ] Submit registration form
- [ ] Should redirect to dashboard automatically
- [ ] Verify user email appears in header

### Login
- [ ] Logout from dashboard
- [ ] Navigate to http://localhost:3000/login
- [ ] Enter registered email and password
- [ ] Click "Sign In"
- [ ] Should redirect to dashboard
- [ ] Verify user is authenticated

### Logout
- [ ] Click "Logout" button in dashboard header
- [ ] Should redirect to login page
- [ ] Verify cannot access /dashboard without logging in

## CRUD Operations Testing

### Create (Add New Goal)
- [ ] Login to dashboard
- [ ] Click "+ Add New Goal" button
- [ ] Modal should open
- [ ] Fill in "Goal Title" (e.g., "Learn Spanish")
- [ ] Fill in "Notes" (e.g., "Practice 30 minutes daily")
- [ ] Click "Create" button
- [ ] Modal should close
- [ ] New goal should appear in the dashboard
- [ ] Create 2-3 more goals for testing

### Read (View Goals)
- [ ] All created goals are visible on dashboard
- [ ] Each goal shows title and notes correctly
- [ ] Goals are displayed in a grid layout
- [ ] Verify responsive design on different screen sizes

### Update (Edit Goal)
- [ ] Click "Edit" button on a goal
- [ ] Modal should open with existing data pre-filled
- [ ] Modify the title (e.g., "Learn Spanish Fluently")
- [ ] Modify the notes (e.g., "Practice 1 hour daily")
- [ ] Click "Update" button
- [ ] Modal should close
- [ ] Updated goal should reflect changes immediately

### Delete (Remove Goal)
- [ ] Click "Delete" button on a goal
- [ ] Confirmation dialog should appear
- [ ] Click "OK" to confirm
- [ ] Goal should be removed from dashboard
- [ ] Verify goal is permanently deleted (refresh page)

## Data Isolation Testing

### User-Specific Data
- [ ] Create a second user account with different email
- [ ] Add some goals for the second user
- [ ] Logout and login as first user
- [ ] Verify first user only sees their own goals
- [ ] Logout and login as second user
- [ ] Verify second user only sees their own goals
- [ ] Confirm users cannot access each other's data

## Security Testing

### Protected Routes
- [ ] Logout from application
- [ ] Try to access http://localhost:3000/dashboard directly
- [ ] Should redirect to login page
- [ ] Login and verify dashboard is accessible

### Token Expiration
- [ ] Login to the application
- [ ] Wait for token to expire (1 hour) or manually remove token from localStorage
- [ ] Try to perform CRUD operation
- [ ] Should get 401/403 error
- [ ] Should redirect to login

## UI/UX Testing

### Responsive Design
- [ ] Test on desktop (full screen)
- [ ] Test on tablet size (resize browser)
- [ ] Test on mobile size (resize browser to < 768px)
- [ ] All elements should be properly sized and accessible

### Error Handling
- [ ] Try to register with existing email (should show error)
- [ ] Try to login with wrong password (should show error)
- [ ] Try to create goal with empty title (should prevent submission)
- [ ] Verify error messages are clear and helpful

### Loading States
- [ ] Observe loading spinner on initial page load
- [ ] Observe loading state during login/registration
- [ ] Observe loading state while fetching items

## Browser Testing
- [ ] Test in Chrome
- [ ] Test in Firefox
- [ ] Test in Edge
- [ ] Test in Safari (if available)

## Final Verification
- [ ] All CRUD operations work correctly
- [ ] Authentication is secure
- [ ] Data is properly isolated per user
- [ ] UI is responsive and user-friendly
- [ ] No console errors in browser
- [ ] No server errors in backend terminal
- [ ] Application meets all project requirements

## Known Issues / Notes
_Document any issues found during testing here_

---

## Quick Test Scenario

1. **Register**: Create account `user1@test.com` with password `password123`
2. **Add Goal**: "Learn Guitar" - "Practice chords daily"
3. **Add Goal**: "Run Marathon" - "Train 5 days a week"
4. **Edit Goal**: Change "Learn Guitar" to "Master Guitar"
5. **Delete Goal**: Remove "Run Marathon"
6. **Logout**: Sign out
7. **Login**: Sign back in with same credentials
8. **Verify**: "Master Guitar" goal still exists

If all steps complete successfully, the application is working correctly!  
