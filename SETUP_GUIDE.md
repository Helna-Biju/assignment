# 🚀 Quick Setup Guide - Helna Book Inventory

This guide will help you set up and run the complete book inventory application.

## 📋 Prerequisites Checklist

Before starting, ensure you have:

- [ ] **Node.js** (v14 or higher) - [Download here](https://nodejs.org/)
- [ ] **MongoDB** - Choose one:
  - Local: [MongoDB Community Server](https://www.mongodb.com/try/download/community)
  - Cloud: [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) (free tier available)
- [ ] **Git** (for cloning/uploading to GitHub)
- [ ] **Code Editor** (VS Code recommended)

## 🔧 Step-by-Step Setup

### Step 1: MongoDB Setup

#### Option A: Local MongoDB
```bash
# Start MongoDB service
# Windows (run as administrator):
net start MongoDB

# macOS/Linux:
sudo systemctl start mongod
# or
mongod
```

#### Option B: MongoDB Atlas (Cloud)
1. Create account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a new cluster (free tier M0)
3. Create a database user with username and password
4. Whitelist your IP address (or use 0.0.0.0/0 for all IPs during development)
5. Get your connection string from "Connect" > "Connect your application"

### Step 2: Backend Setup

```bash
# Navigate to backend folder
cd backend

# Install dependencies
npm install

# The dependencies include:
# - express: Web framework
# - mongoose: MongoDB ODM
# - cors: Enable cross-origin requests
# - dotenv: Environment variables
# - nodemon: Auto-restart server (dev dependency)
```

**Configure Environment:**

Create/edit `.env` file in `backend/` folder:

For **Local MongoDB**:
```env
MONGO_URI=mongodb://127.0.0.1:27017/book_inventory
PORT=5000
NODE_ENV=development
```

For **MongoDB Atlas**:
```env
MONGO_URI=mongodb+srv://your-username:your-password@cluster0.xxxxx.mongodb.net/book_inventory?retryWrites=true&w=majority
PORT=5000
NODE_ENV=development
```

**Start Backend Server:**
```bash
# Development mode (with auto-restart)
npm run dev

# Production mode
npm start
```

✅ **Expected Output:**
```
Server running on port 5000
MongoDB connected
```

### Step 3: Frontend Setup

**Open a new terminal** (keep backend running), then:

```bash
# Navigate to frontend folder
cd frontend

# Install dependencies
npm install

# The dependencies include:
# - react: UI library
# - react-dom: React rendering
# - axios: HTTP client
# - bootstrap: CSS framework
# - react-scripts: Create React App scripts
```

**Configure API URL (Optional):**

Create `.env` file in `frontend/` folder:
```env
REACT_APP_API_URL=http://localhost:5000/api
```

**Start React App:**
```bash
npm start
```

✅ **Expected Output:**
- Browser automatically opens to `http://localhost:3000`
- You should see the Book Inventory interface

## 🧪 Testing the Application

### 1. Add a Book
- Fill in the "Add New Book" form
- Required fields: Title, Author, Genre, Price
- Click "Add Book"
- ✅ Book should appear in the table immediately
- ✅ Toast notification: "Book added"

### 2. View Books
- All books display in table format
- Check the statistics: "Total books" and "Out of stock" count

### 3. Search/Filter
- Type in the search box to filter by title, author, or genre
- Use dropdown to filter specifically by author or genre

### 4. Edit a Book
- Click "Edit" on any book
- Modal opens with current details
- Modify fields and click "Save"
- ✅ Book updates in table
- ✅ Toast notification: "Book updated"

### 5. Delete a Book
- Click "Delete" on any book
- Confirm deletion in the popup
- ✅ Book removed from table
- ✅ Toast notification: "Book deleted"

### 6. Dark Mode
- Toggle the "Dark Mode" switch
- ✅ Theme changes immediately
- ✅ Preference persists after page reload

## 🐛 Troubleshooting

### Backend Issues

**Problem:** `MongoDB connection error`
```bash
# Solution 1: Check if MongoDB is running
# Windows:
sc query MongoDB

# macOS/Linux:
systemctl status mongod

# Solution 2: Verify MONGO_URI in .env file
# Solution 3: For Atlas, check network access settings
```

**Problem:** `Port 5000 already in use`
```bash
# Solution: Change PORT in backend/.env
PORT=5001
```

**Problem:** `Module not found`
```bash
# Solution: Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
```

### Frontend Issues

**Problem:** `Cannot connect to backend`
- Check if backend is running on port 5000
- Verify `REACT_APP_API_URL` in frontend/.env
- Check browser console for CORS errors

**Problem:** `Port 3000 already in use`
```bash
# Solution: The terminal will ask if you want to use another port
# Type 'y' to use port 3001
```

**Problem:** `Module not found` or build errors
```bash
# Solution: Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Database Issues

**Problem:** Books not saving
- Check MongoDB connection in backend console
- Verify database name is `book_inventory`
- Check backend terminal for error messages

**Problem:** Can't see data in MongoDB
```bash
# Use MongoDB Compass or command line
mongosh
use book_inventory
db.books.find()
```

## 📦 Verifying Database

### Using MongoDB Compass (GUI)
1. Download [MongoDB Compass](https://www.mongodb.com/products/compass)
2. Connect to `mongodb://127.0.0.1:27017`
3. Navigate to `book_inventory` database
4. Check `books` collection

### Using Command Line
```bash
# Connect to MongoDB
mongosh

# Switch to database
use book_inventory

# View all books
db.books.find().pretty()

# Count books
db.books.countDocuments()

# Delete all books (if needed)
db.books.deleteMany({})
```

## 🌐 Preparing for GitHub

### Initialize Git Repository
```bash
# In the Helna folder
git init

# Add all files (respecting .gitignore)
git add .

# Commit
git commit -m "Initial commit: Full-stack Book Inventory System"

# Create repository on GitHub, then:
git remote add origin https://github.com/YOUR-USERNAME/book-inventory.git
git branch -M main
git push -u origin main
```

### Important: Don't Commit .env Files
The `.gitignore` file is already configured to exclude:
- `.env` files (contains sensitive data)
- `node_modules/` (large dependency folders)
- Build files

Users will need to create their own `.env` files using the `.env.example` templates.

## 🎯 Project Checklist

Before submitting, verify:

- [ ] Backend running on port 5000
- [ ] Frontend running on port 3000
- [ ] MongoDB database `book_inventory` exists
- [ ] Can add books (POST /api/books)
- [ ] Can view all books (GET /api/books)
- [ ] Can edit books (PUT /api/books/:id)
- [ ] Can delete books (DELETE /api/books/:id)
- [ ] Search/filter works
- [ ] Statistics display correctly
- [ ] Dark mode toggle works
- [ ] Toast notifications appear
- [ ] No console errors
- [ ] Responsive design on mobile
- [ ] Code uploaded to GitHub
- [ ] README.md is complete

## 📞 Need Help?

Common commands reference:

```bash
# Check Node.js version
node --version

# Check npm version
npm --version

# Check MongoDB version
mongod --version

# Kill process on port (if needed)
# Windows:
netstat -ano | findstr :5000
taskkill /PID <PID> /F

# macOS/Linux:
lsof -ti:5000 | xargs kill -9
```

## 🎓 Learning Resources

- [Express.js Documentation](https://expressjs.com/)
- [React Documentation](https://react.dev/)
- [MongoDB Manual](https://docs.mongodb.com/)
- [Mongoose Guide](https://mongoosejs.com/docs/guide.html)
- [Axios Documentation](https://axios-http.com/)
- [Bootstrap 5 Docs](https://getbootstrap.com/docs/5.3/)

---

**Good luck with your project! 🚀**
