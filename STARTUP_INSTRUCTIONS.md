# 🚀 Quick Start Instructions

## Backend Connection Issues Fix

If you're seeing "Failed to fetch" errors, follow these steps:

### 1. Start the Backend Server

```bash
# Navigate to backend directory
cd backend

# Install dependencies (if not already done)
npm install

# Start the development server
npm run dev
```

You should see:
```
🚀 Server running on port 3001
📊 Environment: development
🔗 Health check: http://localhost:3001/health
```

### 2. Verify Frontend Configuration

Ensure your `.env` file in the project root contains:
```env
VITE_API_URL=http://localhost:3001
```

### 3. Test the Connection

1. Open your browser to: http://localhost:3001/health
2. You should see a JSON response with status "ok"
3. If this works, your backend is running correctly

### 4. Start the Frontend

```bash
# In the project root directory
npm run dev
```

### 5. Troubleshooting

**Port 3001 already in use:**
```bash
# Find what's using port 3001
lsof -i :3001

# Kill the process (replace <PID> with actual process ID)
kill -9 <PID>
```

**Database connection issues:**
```bash
# Make sure PostgreSQL is running
brew services start postgresql  # macOS
sudo service postgresql start   # Linux

# Test database connection
psql -h localhost -p 5432 -U postgres -d project_management -c "SELECT 1;"
```

**CORS errors:**
- Ensure `ALLOWED_ORIGINS` in `backend/.env` includes your frontend URL
- Default includes: `http://localhost:3000,http://localhost:5173,http://localhost:8080`

### 6. Environment Switching

**To use local backend:**
```env
# In .env file
VITE_API_URL=http://localhost:3001
```

**To use Supabase backend:**
```env
# In .env file - comment out or remove VITE_API_URL
# VITE_API_URL=http://localhost:3001
```

## Success Indicators

✅ Backend health check responds at http://localhost:3001/health
✅ Frontend loads without "Failed to fetch" errors
✅ User authentication works
✅ Dashboard loads user role and projects

If you're still having issues, check the browser console and backend terminal for specific error messages.