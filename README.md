# Helna - Full Stack Book Inventory System 📚

A complete MERN (MongoDB, Express, React, Node.js) stack application for managing book inventory with full CRUD operations.

## 🎯 Features

### Core Requirements ✅
- **MongoDB Database**: `book_inventory` database with complete Book schema
- **Backend API**: RESTful API with Express.js and Mongoose
- **Frontend UI**: React.js with Bootstrap for clean, responsive design
- **CRUD Operations**: Create, Read, Update, and Delete books
- **Dynamic UI Updates**: Real-time UI updates without manual refresh

### Bonus Features ⭐
- **Search & Filter**: Search by title, author, or genre with filter options
- **Statistics Dashboard**: Display total books and out-of-stock count
- **Dark Mode**: Toggle dark/light theme with localStorage persistence
- **Toast Notifications**: Success/error messages for all operations
- **Input Validation**: Frontend and backend validation
- **Responsive Design**: Mobile-friendly Bootstrap layout

## 📁 Project Structure

```
Helna/
├── backend/                # Node.js + Express + MongoDB
│   ├── config/
│   │   └── db.js          # MongoDB connection
│   ├── models/
│   │   └── Book.js        # Book schema with Mongoose
│   ├── routes/
│   │   └── books.js       # API routes (CRUD)
│   ├── .env               # Environment variables
│   ├── server.js          # Express server setup
│   └── package.json
│
└── frontend/              # React.js application
    ├── public/
    │   └── index.html
    ├── src/
    │   ├── components/
    │   │   ├── AddBookForm.js      # Add new books
    │   │   ├── BookList.js         # Display all books
    │   │   ├── EditBookModal.js    # Edit book details
    │   │   ├── DeleteConfirm.js    # Delete confirmation
    │   │   └── Toasts.js           # Toast notifications
    │   ├── api.js         # Axios API configuration
    │   ├── App.js         # Main app component
    │   ├── index.css      # Custom styles
    │   └── index.js       # React entry point
    └── package.json
```

## 🗄️ Database Schema

**Book Model:**
```javascript
{
  title: { type: String, required: true },
  author: { type: String, required: true },
  genre: { type: String, required: true },
  price: { type: Number, required: true },
  stock: { type: Number, default: 0 },
  publishedYear: { type: Number },
  createdAt: { type: Date, default: Date.now }
}
```

## 🚀 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/books` | Add a new book |
| GET | `/api/books` | Get all books |
| PUT | `/api/books/:id` | Update a book |
| DELETE | `/api/books/:id` | Delete a book |

## 💻 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local installation or MongoDB Atlas account)
- npm or yarn

### Backend Setup

1. **Navigate to backend folder:**
   ```bash
   cd backend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables:**
   Create a `.env` file in the backend folder:
   ```env
   MONGO_URI=mongodb://127.0.0.1:27017/book_inventory
   PORT=5000
   NODE_ENV=development
   ```
   
   For MongoDB Atlas (cloud):
   ```env
   MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/book_inventory?retryWrites=true&w=majority
   PORT=5000
   NODE_ENV=development
   ```

4. **Start the backend server:**
   ```bash
   npm run dev
   ```
   Server will run on `http://localhost:5000`

### Frontend Setup

1. **Navigate to frontend folder:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure API URL (optional):**
   Create a `.env` file in the frontend folder:
   ```env
   REACT_APP_API_URL=http://localhost:5000/api
   ```

4. **Start the React app:**
   ```bash
   npm start
   ```
   App will run on `http://localhost:3000`

## 🎮 Usage

1. **Add Books**: Use the "Add New Book" form to create new entries
2. **View Books**: All books are displayed in a table format
3. **Search**: Use the search bar to filter by title, author, or genre
4. **Edit**: Click "Edit" button to modify book details in a modal
5. **Delete**: Click "Delete" button and confirm to remove a book
6. **Dark Mode**: Toggle the switch in the top-right corner
7. **Statistics**: View total books and out-of-stock count in the sidebar

## 🛠️ Technologies Used

### Backend
- **Node.js**: JavaScript runtime
- **Express.js**: Web framework
- **MongoDB**: NoSQL database
- **Mongoose**: ODM for MongoDB
- **CORS**: Cross-origin resource sharing
- **dotenv**: Environment variable management

### Frontend
- **React.js**: UI library
- **Axios**: HTTP client for API calls
- **Bootstrap 5**: CSS framework
- **React Hooks**: State management (useState, useEffect, useMemo, useContext)

## ✨ Features in Detail

### Dynamic UI Updates
- All CRUD operations update the UI immediately
- No manual page refresh required
- Optimistic UI updates with error handling

### Search & Filter
- Search across title, author, and genre
- Filter specifically by author or genre
- Real-time filtering as you type

### Toast Notifications
- Success messages for add/edit/delete operations
- Error messages for failed operations
- Auto-dismiss after 3.5 seconds

### Dark Mode
- Smooth theme toggle
- Persists preference in localStorage
- Applies to all components

## 📝 License

This project is created for educational purposes.

## 👤 Author

Helna

---

**Note**: Make sure MongoDB is running before starting the backend server. For local MongoDB, use:
```bash
mongod
```

For any issues, check that:
- MongoDB is running
- Backend server is running on port 5000
- Frontend is running on port 3000
- No port conflicts exist
