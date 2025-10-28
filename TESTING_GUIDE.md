# 🧪 Testing Guide - Book Inventory System

This guide provides step-by-step instructions for testing all features of the application.

## ⚙️ Prerequisites

Before testing, ensure:
- [ ] MongoDB is running
- [ ] Backend server is running (`npm run dev` in backend folder)
- [ ] Frontend app is running (`npm start` in frontend folder)
- [ ] No console errors in backend terminal
- [ ] No console errors in browser developer tools

## 🗄️ Optional: Import Sample Data

For easier testing, import sample data:

```powershell
# Navigate to backend folder
cd backend

# Import sample data (keeps existing data)
npm run import

# OR clear existing data and import fresh
npm run import:clear
```

This adds 15 sample books to your database.

## 📋 Test Cases

### Test 1: View All Books

**Steps:**
1. Open `http://localhost:3000` in browser
2. Wait for books to load

**Expected Results:**
- ✅ Books display in a table
- ✅ Table has columns: Title, Author, Genre, Price, Stock, Actions
- ✅ Books are sorted by creation date (newest first)
- ✅ Statistics show correct total count
- ✅ Statistics show correct out-of-stock count
- ✅ No loading spinner after data loads

**If No Books:**
- Message "No books yet" should display
- Add books using Test 2

---

### Test 2: Add New Book

**Steps:**
1. Locate "Add New Book" form on left side
2. Fill in the form:
   - Title: `"The Alchemist"`
   - Author: `"Paulo Coelho"`
   - Genre: `"Fiction"`
   - Price: `16.99`
   - Stock: `10`
   - Published Year: `1988`
3. Click "Add Book" button

**Expected Results:**
- ✅ Button changes to "Adding..." briefly
- ✅ Green toast notification: "Book added"
- ✅ Book appears at TOP of the table immediately
- ✅ Form fields clear automatically
- ✅ Total books count increases by 1
- ✅ No page refresh

**Test Validation:**
4. Try adding without required fields:
   - Leave Title blank
   - Click "Add Book"

**Expected:**
- ✅ Red toast notification: "Please fill required fields"
- ✅ Book not added

---

### Test 3: Search Functionality

**Setup:** Ensure you have multiple books with different authors/genres

**Test 3.1: Search by Title**
1. Type `"Gatsby"` in search box

**Expected:**
- ✅ Only "The Great Gatsby" shows (if present)
- ✅ Other books hidden
- ✅ Search is case-insensitive

**Test 3.2: Search by Author**
1. Clear search box
2. Select "Author" from dropdown
3. Type `"Orwell"`

**Expected:**
- ✅ Only books by George Orwell show
- ✅ Filter is case-insensitive

**Test 3.3: Search by Genre**
1. Clear search box
2. Select "Genre" from dropdown
3. Type `"Fantasy"`

**Expected:**
- ✅ Only Fantasy books show
- ✅ Multiple books with same genre all display

**Test 3.4: Clear Search**
1. Clear the search box

**Expected:**
- ✅ All books reappear

---

### Test 4: Edit Book

**Steps:**
1. Click "Edit" button on any book
2. Modal dialog opens

**Expected - Modal Display:**
- ✅ Modal appears with overlay
- ✅ All current book data is pre-filled
- ✅ Title, Author, Genre, Price, Stock fields are editable

**Steps - Make Changes:**
3. Change Price from `14.99` to `19.99`
4. Change Stock from `10` to `5`
5. Click "Save" button

**Expected Results:**
- ✅ Button changes to "Saving..." briefly
- ✅ Modal closes automatically
- ✅ Green toast: "Book updated"
- ✅ Table shows new price: `19.99`
- ✅ Table shows new stock: `5`
- ✅ No page refresh

**Test - Cancel Edit:**
6. Click "Edit" on another book
7. Make some changes
8. Click "Cancel" or X button

**Expected:**
- ✅ Modal closes
- ✅ No changes saved
- ✅ No toast notification

---

### Test 5: Delete Book

**Steps:**
1. Note the current total book count
2. Click "Delete" button on any book
3. Confirmation dialog appears

**Expected - Confirmation:**
- ✅ Modal shows book title
- ✅ Message: "Are you sure you want to delete [Book Title]?"
- ✅ Cancel and Delete buttons visible

**Test - Cancel Delete:**
4. Click "Cancel"

**Expected:**
- ✅ Modal closes
- ✅ Book still in table
- ✅ No toast notification

**Test - Confirm Delete:**
5. Click "Delete" on same book again
6. Click "Delete" button in modal

**Expected:**
- ✅ Modal closes
- ✅ Book removed from table immediately
- ✅ Green toast: "Book deleted"
- ✅ Total book count decreases by 1
- ✅ If deleted book was out of stock, out-of-stock count decreases
- ✅ No page refresh

---

### Test 6: Statistics Dashboard

**Setup:** Have books with varying stock levels (some 0, some > 0)

**Test 6.1: Total Books Count**
1. Count books manually in table
2. Compare with "Total books" in dashboard

**Expected:**
- ✅ Counts match exactly

**Test 6.2: Out of Stock Count**
1. Count books with stock = 0 manually
2. Compare with "Out of stock" in dashboard

**Expected:**
- ✅ Counts match exactly

**Test 6.3: Dynamic Updates**
1. Add a new book with stock = 0
2. Check statistics

**Expected:**
- ✅ Total books increases by 1
- ✅ Out of stock increases by 1

3. Edit the book, set stock = 10
4. Check statistics

**Expected:**
- ✅ Total books stays same
- ✅ Out of stock decreases by 1

---

### Test 7: Dark Mode

**Steps:**
1. Locate "Dark Mode" toggle switch (top-right)
2. Current state should be OFF (light mode)
3. Click the toggle switch

**Expected - Dark Mode ON:**
- ✅ Background changes to dark color
- ✅ Text changes to light color
- ✅ All cards/components have dark theme
- ✅ Toggle shows as ON

**Test - Persistence:**
4. Refresh the page (F5)

**Expected:**
- ✅ Dark mode persists (still enabled)

**Test - Toggle Off:**
5. Click toggle again

**Expected:**
- ✅ Returns to light mode
- ✅ Background is light
- ✅ Text is dark

6. Refresh the page

**Expected:**
- ✅ Light mode persists

---

### Test 8: Toast Notifications

**Test 8.1: Success Toasts**
1. Add a book
2. Edit a book
3. Delete a book

**Expected:**
- ✅ Green toast appears for each action
- ✅ Toast auto-dismisses after ~3.5 seconds
- ✅ Toast appears in bottom-right corner

**Test 8.2: Error Toasts**
1. Try adding book without required fields
2. (Optional) Stop backend server and try any action

**Expected:**
- ✅ Red toast appears
- ✅ Error message is clear
- ✅ Toast auto-dismisses

**Test 8.3: Multiple Toasts**
1. Quickly add 3 books (fill form, submit, repeat)

**Expected:**
- ✅ Multiple toasts stack vertically
- ✅ Each toast dismisses independently
- ✅ No overlap or visual glitches

---

### Test 9: Input Validation

**Test 9.1: Frontend Validation**
1. Try to submit add form with:
   - Empty title
   - Empty author
   - Empty genre
   - Empty price

**Expected:**
- ✅ Error toast: "Please fill required fields"
- ✅ Book not added

**Test 9.2: Type Validation**
1. Enter non-numeric value in Price field (if possible)
2. Enter non-numeric value in Stock field

**Expected:**
- ✅ Input type="number" prevents non-numeric input
- ✅ Or shows validation error

**Test 9.3: Backend Validation**
Using a tool like Postman or browser console:

```javascript
// In browser console
fetch('http://localhost:5000/api/books', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ title: 'Test' }) // Missing required fields
})
.then(r => r.json())
.then(console.log);
```

**Expected:**
- ✅ Response: 400 Bad Request
- ✅ Error message about missing fields

---

### Test 10: Responsive Design

**Test 10.1: Desktop (> 768px)**
1. Resize browser to full width

**Expected:**
- ✅ Form on left (col-md-4)
- ✅ Table on right (col-md-8)
- ✅ Side-by-side layout
- ✅ Table columns all visible

**Test 10.2: Tablet (~768px)**
1. Resize browser to 768px width

**Expected:**
- ✅ Layout still looks good
- ✅ Table might scroll horizontally

**Test 10.3: Mobile (< 768px)**
1. Resize browser to 375px width
2. Or use browser DevTools device emulation

**Expected:**
- ✅ Form stacks on top
- ✅ Table stacks below
- ✅ Table scrolls horizontally if needed
- ✅ All buttons accessible
- ✅ Modals are responsive

---

### Test 11: Performance

**Test 11.1: Large Dataset**
1. Import sample data multiple times to have 50+ books
2. Try search/filter

**Expected:**
- ✅ Search results appear instantly
- ✅ No lag when typing
- ✅ Table renders smoothly

**Test 11.2: Rapid Actions**
1. Quickly open and close edit modal
2. Rapidly toggle dark mode
3. Quickly type in search box

**Expected:**
- ✅ No errors in console
- ✅ UI remains responsive
- ✅ No visual glitches

---

### Test 12: Error Handling

**Test 12.1: Backend Down**
1. Stop the backend server
2. Try to add a book

**Expected:**
- ✅ Red toast: "Failed to add book"
- ✅ Frontend doesn't crash
- ✅ Console shows network error

**Test 12.2: Invalid Book ID**
Using browser console:

```javascript
fetch('http://localhost:5000/api/books/invalid-id', {
  method: 'DELETE'
})
.then(r => r.json())
.then(console.log);
```

**Expected:**
- ✅ Response: 400 Bad Request
- ✅ Error: "Invalid book id"

**Test 12.3: Database Connection Lost**
1. Stop MongoDB service
2. Try any operation

**Expected:**
- ✅ Backend logs connection error
- ✅ API returns 500 error
- ✅ Frontend shows error toast

---

## 🎯 Final Checklist

Run through this checklist before submission:

- [ ] ✅ Can add books
- [ ] ✅ Can view all books
- [ ] ✅ Can edit books
- [ ] ✅ Can delete books
- [ ] ✅ Search works (title, author, genre)
- [ ] ✅ Filter dropdown works
- [ ] ✅ Statistics accurate
- [ ] ✅ Dark mode toggles
- [ ] ✅ Dark mode persists
- [ ] ✅ Toasts appear for all actions
- [ ] ✅ Toasts auto-dismiss
- [ ] ✅ Validation prevents bad data
- [ ] ✅ Responsive on mobile
- [ ] ✅ No console errors
- [ ] ✅ Database saves data
- [ ] ✅ UI updates without refresh

## 📊 Test Results Template

Use this to document your testing:

```
Testing Date: ___________
Tester Name: ___________

| Test Case | Status | Notes |
|-----------|--------|-------|
| View All Books | ✅ | Works perfectly |
| Add New Book | ✅ | Toast appears |
| Search by Title | ✅ | Case-insensitive |
| Search by Author | ✅ | Filters correctly |
| Search by Genre | ✅ | Multiple results |
| Edit Book | ✅ | Updates immediately |
| Delete Book | ✅ | Confirmation works |
| Statistics | ✅ | Counts accurate |
| Dark Mode Toggle | ✅ | Smooth transition |
| Dark Mode Persist | ✅ | Survives refresh |
| Toast Notifications | ✅ | Auto-dismiss works |
| Input Validation | ✅ | Prevents bad data |
| Responsive Design | ✅ | Works on mobile |
| Error Handling | ✅ | Graceful failures |

Overall Status: ✅ PASS
```

## 🐛 Troubleshooting During Testing

### Books not loading
- Check backend console for errors
- Verify MongoDB is running
- Check browser console for CORS errors

### Toast not appearing
- Check if ToastContainer is rendered in App.js
- Check browser console for errors
- Verify CSS is loaded

### Search not working
- Check if query state is updating
- Verify useMemo is re-calculating
- Check filter logic

### Dark mode not persisting
- Check localStorage in browser DevTools
- Verify useEffect dependencies
- Check if localStorage is enabled

---

**Happy Testing! 🎉**

If you find any bugs during testing, fix them before submission!
