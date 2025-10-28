# 📡 API Documentation - Book Inventory System

Complete API reference for the Book Inventory backend.

## Base URL

```
http://localhost:5000/api
```

## Content Type

All requests and responses use JSON format:

```
Content-Type: application/json
```

---

## Endpoints

### 📚 Books

#### 1. Get All Books

Retrieve all books from the database.

**Endpoint:**
```
GET /books
```

**Query Parameters:** None

**Request Example:**
```http
GET http://localhost:5000/api/books
```

**Success Response (200 OK):**
```json
[
  {
    "_id": "507f1f77bcf86cd799439011",
    "title": "The Great Gatsby",
    "author": "F. Scott Fitzgerald",
    "genre": "Fiction",
    "price": 14.99,
    "stock": 25,
    "publishedYear": 1925,
    "createdAt": "2025-10-28T10:30:00.000Z",
    "__v": 0
  },
  {
    "_id": "507f1f77bcf86cd799439012",
    "title": "1984",
    "author": "George Orwell",
    "genre": "Dystopian",
    "price": 13.99,
    "stock": 0,
    "publishedYear": 1949,
    "createdAt": "2025-10-28T09:15:00.000Z",
    "__v": 0
  }
]
```

**Empty Response (200 OK):**
```json
[]
```

**Error Response (500 Internal Server Error):**
```json
{
  "message": "Server error"
}
```

**Notes:**
- Books are sorted by `createdAt` in descending order (newest first)
- Returns empty array if no books exist
- All books include MongoDB `_id` field

---

#### 2. Add New Book

Create a new book in the database.

**Endpoint:**
```
POST /books
```

**Request Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "title": "The Alchemist",
  "author": "Paulo Coelho",
  "genre": "Fiction",
  "price": 16.99,
  "stock": 10,
  "publishedYear": 1988
}
```

**Required Fields:**
- `title` (String) - Book title
- `author` (String) - Author name
- `genre` (String) - Book genre/category
- `price` (Number) - Book price (decimal allowed)

**Optional Fields:**
- `stock` (Number) - Number of copies in stock (default: 0)
- `publishedYear` (Number) - Year of publication

**Success Response (201 Created):**
```json
{
  "_id": "507f1f77bcf86cd799439013",
  "title": "The Alchemist",
  "author": "Paulo Coelho",
  "genre": "Fiction",
  "price": 16.99,
  "stock": 10,
  "publishedYear": 1988,
  "createdAt": "2025-10-28T11:00:00.000Z",
  "__v": 0
}
```

**Error Response - Missing Required Fields (400 Bad Request):**
```json
{
  "message": "title, author, genre and price are required"
}
```

**Error Response - Server Error (500 Internal Server Error):**
```json
{
  "message": "Server error"
}
```

**Example with cURL:**
```bash
curl -X POST http://localhost:5000/api/books \
  -H "Content-Type: application/json" \
  -d '{
    "title": "The Alchemist",
    "author": "Paulo Coelho",
    "genre": "Fiction",
    "price": 16.99,
    "stock": 10,
    "publishedYear": 1988
  }'
```

**Example with Axios (Frontend):**
```javascript
import axios from 'axios';

const newBook = {
  title: "The Alchemist",
  author: "Paulo Coelho",
  genre: "Fiction",
  price: 16.99,
  stock: 10,
  publishedYear: 1988
};

const response = await axios.post('http://localhost:5000/api/books', newBook);
console.log(response.data);
```

---

#### 3. Update Book

Update an existing book's details.

**Endpoint:**
```
PUT /books/:id
```

**URL Parameters:**
- `id` (String) - MongoDB ObjectId of the book

**Request Headers:**
```
Content-Type: application/json
```

**Request Body (Partial Update Allowed):**
```json
{
  "price": 19.99,
  "stock": 5
}
```

**All Fields (Optional for Update):**
- `title` (String)
- `author` (String)
- `genre` (String)
- `price` (Number)
- `stock` (Number)
- `publishedYear` (Number)

**Success Response (200 OK):**
```json
{
  "_id": "507f1f77bcf86cd799439013",
  "title": "The Alchemist",
  "author": "Paulo Coelho",
  "genre": "Fiction",
  "price": 19.99,
  "stock": 5,
  "publishedYear": 1988,
  "createdAt": "2025-10-28T11:00:00.000Z",
  "__v": 0
}
```

**Error Response - Invalid ID (400 Bad Request):**
```json
{
  "message": "Invalid book id"
}
```

**Error Response - Empty Title (400 Bad Request):**
```json
{
  "message": "title cannot be empty"
}
```

**Error Response - Book Not Found (404 Not Found):**
```json
{
  "message": "Book not found"
}
```

**Error Response - Server Error (500 Internal Server Error):**
```json
{
  "message": "Server error"
}
```

**Example with cURL:**
```bash
curl -X PUT http://localhost:5000/api/books/507f1f77bcf86cd799439013 \
  -H "Content-Type: application/json" \
  -d '{
    "price": 19.99,
    "stock": 5
  }'
```

**Example with Axios (Frontend):**
```javascript
const bookId = "507f1f77bcf86cd799439013";
const updates = {
  price: 19.99,
  stock: 5
};

const response = await axios.put(
  `http://localhost:5000/api/books/${bookId}`,
  updates
);
console.log(response.data);
```

**Notes:**
- Only sends fields you want to update
- Returns updated document with new values
- Runs Mongoose validators on update
- `createdAt` timestamp doesn't change

---

#### 4. Delete Book

Remove a book from the database.

**Endpoint:**
```
DELETE /books/:id
```

**URL Parameters:**
- `id` (String) - MongoDB ObjectId of the book

**Request Example:**
```http
DELETE http://localhost:5000/api/books/507f1f77bcf86cd799439013
```

**Success Response (200 OK):**
```json
{
  "message": "Book deleted",
  "id": "507f1f77bcf86cd799439013"
}
```

**Error Response - Invalid ID (400 Bad Request):**
```json
{
  "message": "Invalid book id"
}
```

**Error Response - Book Not Found (404 Not Found):**
```json
{
  "message": "Book not found"
}
```

**Error Response - Server Error (500 Internal Server Error):**
```json
{
  "message": "Server error"
}
```

**Example with cURL:**
```bash
curl -X DELETE http://localhost:5000/api/books/507f1f77bcf86cd799439013
```

**Example with Axios (Frontend):**
```javascript
const bookId = "507f1f77bcf86cd799439013";

const response = await axios.delete(
  `http://localhost:5000/api/books/${bookId}`
);
console.log(response.data);
```

**Notes:**
- Permanently removes book from database
- Cannot be undone
- Returns the deleted book's ID for confirmation

---

## Data Models

### Book Schema

```javascript
{
  title: {
    type: String,
    required: true,
    description: "Book title"
  },
  author: {
    type: String,
    required: true,
    description: "Author name"
  },
  genre: {
    type: String,
    required: true,
    description: "Book genre/category"
  },
  price: {
    type: Number,
    required: true,
    description: "Book price in USD"
  },
  stock: {
    type: Number,
    default: 0,
    description: "Number of copies in stock"
  },
  publishedYear: {
    type: Number,
    required: false,
    description: "Year of publication"
  },
  createdAt: {
    type: Date,
    default: Date.now,
    description: "Timestamp of when book was added"
  }
}
```

**MongoDB Collection Name:** `books`

**Example Document:**
```json
{
  "_id": ObjectId("507f1f77bcf86cd799439011"),
  "title": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "genre": "Fiction",
  "price": 14.99,
  "stock": 25,
  "publishedYear": 1925,
  "createdAt": ISODate("2025-10-28T10:30:00.000Z"),
  "__v": 0
}
```

---

## HTTP Status Codes

| Code | Meaning | When Used |
|------|---------|-----------|
| 200 | OK | Successful GET, PUT, DELETE |
| 201 | Created | Successful POST |
| 400 | Bad Request | Invalid data or missing required fields |
| 404 | Not Found | Book ID doesn't exist |
| 500 | Internal Server Error | Database or server error |

---

## Error Handling

All endpoints follow consistent error response format:

```json
{
  "message": "Human-readable error message"
}
```

**Common Errors:**

1. **Missing Required Fields**
   - Status: 400
   - Message: "title, author, genre and price are required"

2. **Invalid MongoDB ID**
   - Status: 400
   - Message: "Invalid book id"

3. **Book Not Found**
   - Status: 404
   - Message: "Book not found"

4. **Server/Database Error**
   - Status: 500
   - Message: "Server error"

---

## CORS Configuration

The API allows cross-origin requests from any origin.

**Configured in:** `backend/server.js`

```javascript
app.use(cors());
```

This enables the React frontend (port 3000) to communicate with the backend (port 5000).

---

## Rate Limiting

Currently, there are **no rate limits** on API endpoints.

For production, consider implementing rate limiting using packages like `express-rate-limit`.

---

## Testing with Postman

### Import Collection

Create a new Postman collection with these requests:

1. **Get All Books**
   - Method: GET
   - URL: `http://localhost:5000/api/books`

2. **Add Book**
   - Method: POST
   - URL: `http://localhost:5000/api/books`
   - Body: raw JSON
   ```json
   {
     "title": "Test Book",
     "author": "Test Author",
     "genre": "Test Genre",
     "price": 9.99,
     "stock": 5,
     "publishedYear": 2025
   }
   ```

3. **Update Book**
   - Method: PUT
   - URL: `http://localhost:5000/api/books/{{bookId}}`
   - Body: raw JSON
   ```json
   {
     "price": 12.99,
     "stock": 10
   }
   ```

4. **Delete Book**
   - Method: DELETE
   - URL: `http://localhost:5000/api/books/{{bookId}}`

---

## Testing with Browser Console

### Fetch API Examples

**Get All Books:**
```javascript
fetch('http://localhost:5000/api/books')
  .then(res => res.json())
  .then(data => console.log(data));
```

**Add Book:**
```javascript
fetch('http://localhost:5000/api/books', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    title: "Console Test",
    author: "Developer",
    genre: "Testing",
    price: 5.99
  })
})
.then(res => res.json())
.then(data => console.log(data));
```

**Update Book:**
```javascript
const bookId = "507f1f77bcf86cd799439013";

fetch(`http://localhost:5000/api/books/${bookId}`, {
  method: 'PUT',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    price: 15.99
  })
})
.then(res => res.json())
.then(data => console.log(data));
```

**Delete Book:**
```javascript
const bookId = "507f1f77bcf86cd799439013";

fetch(`http://localhost:5000/api/books/${bookId}`, {
  method: 'DELETE'
})
.then(res => res.json())
.then(data => console.log(data));
```

---

## Database Queries

Direct MongoDB queries (using `mongosh` or Compass):

**Find All Books:**
```javascript
db.books.find().pretty()
```

**Find Books by Author:**
```javascript
db.books.find({ author: "George Orwell" }).pretty()
```

**Find Out of Stock Books:**
```javascript
db.books.find({ stock: { $lte: 0 } }).pretty()
```

**Count Total Books:**
```javascript
db.books.countDocuments()
```

**Update Book Price:**
```javascript
db.books.updateOne(
  { _id: ObjectId("507f1f77bcf86cd799439011") },
  { $set: { price: 19.99 } }
)
```

**Delete Book:**
```javascript
db.books.deleteOne({ _id: ObjectId("507f1f77bcf86cd799439011") })
```

---

## Security Considerations

**Current Implementation:**
- No authentication/authorization
- No input sanitization
- No SQL injection protection (MongoDB is NoSQL, but still vulnerable to NoSQL injection)

**For Production:**
- Implement JWT authentication
- Add input validation/sanitization (e.g., `express-validator`)
- Add rate limiting
- Use environment variables for sensitive data
- Enable HTTPS
- Implement proper error logging
- Add request validation middleware

---

## Performance Tips

1. **Indexing**: Create indexes on frequently queried fields
   ```javascript
   db.books.createIndex({ author: 1 })
   db.books.createIndex({ genre: 1 })
   db.books.createIndex({ createdAt: -1 })
   ```

2. **Pagination**: For large datasets, implement pagination
   ```javascript
   router.get('/', async (req, res) => {
     const page = parseInt(req.query.page) || 1;
     const limit = parseInt(req.query.limit) || 10;
     const skip = (page - 1) * limit;
     
     const books = await Book.find()
       .sort({ createdAt: -1 })
       .skip(skip)
       .limit(limit);
     
     const total = await Book.countDocuments();
     
     res.json({
       books,
       currentPage: page,
       totalPages: Math.ceil(total / limit),
       totalBooks: total
     });
   });
   ```

3. **Caching**: Implement Redis caching for frequently accessed data

---

## Changelog

### Version 1.1.0
- Initial API implementation
- CRUD operations for books
- MongoDB integration
- CORS enabled
- Error handling

---

**For questions or issues, refer to the main README.md or SETUP_GUIDE.md**
