# Library Management System

A beginner-friendly **Library Management System** built in Python. It helps manage library books and day-to-day operations through a clean, menu-driven workflow.

## Key Features

- **Book Management:** Add new books, view available books, and keep track of records easily.
- **Issue & Return Workflow:** Borrow/issue books to users and process returns smoothly.
- **Search & Lookup:** Quickly check book availability and details.
- **Simple & Local Workflow:** Runs locally in Python with clear prompts and structured code.

## Project Screenshots / Images

> Replace `image1.png` – `image5.png` with your actual image file names (for example, `screenshots/img1.png` or your GitHub image URLs).

1. **Main Menu / Home Screen:**
  Notes 1.(https://github.com/rohitkumar6202309632-design/Library-Managment-System/blob/main/IMG_20261230_162618.jpg)

2. **Adding / Viewing Books:**
  Notes 2.(https://github.com/rohitkumar6202309632-design/Library-Managment-System/blob/main/IMG_20261230_162707.jpg)

3. **Issuing a Book:**
  Notes 3.(https://github.com/rohitkumar6202309632-design/Library-Managment-System/blob/main/IMG_20261230_162748.jpg)

4. **Returning a Book:**
  Notes 4.(https://github.com/rohitkumar6202309632-design/Library-Managment-System/blob/main/IMG_20261230_162821.jpg)

5. **Output / Summary View:**
   Notes 5.(https://github.com/rohitkumar6202309632-design/Library-Managment-System/blob/main/IMG_20261230_162856.jpg)

## Complete Source Code (`main.py`)
import os

filename = "library.txt"


# Load books from file
def load_books():
  books = {}
  if os.path.exists(filename):
    with open(filename, "r") as file:
      for line in file:
        data = line.strip().split(",")
        if len(data) == 4:
          book_id, title, author, status = data
          books[int(book_id)] = {
              "title": title,
              "author": author,
              "status": status,
          }
  return books


# Save books to file
def save_books(books):
  with open(filename, "w") as file:
    for book_id, info in books.items():
      file.write(
          f"{book_id},{info['title']},{info['author']},{info['status']}\n"
      )


# Add a new book
def add_book(books):
  try:
    book_id = int(input("Enter Book ID : "))
  except ValueError:
    print("Please enter a valid numeric Book ID!")
    return

  title = input("Enter Book Title : ")
  author = input("Enter Author Name : ")
  if book_id in books:
    print("Book ID already exists!")
  else:
    books[book_id] = {"title": title, "author": author, "status": "Available"}
    print("Book added successfully!")
    save_books(books)


# View all books
def view_books(books):
  if not books:
    print("No books found!")
  else:
    print("\n--- Library Books ---")
    for book_id, info in books.items():
      print(
          f"ID : {book_id} | Title : {info['title']} | Author :"
          f" {info['author']} | Status : {info['status']}"
      )


# Issue a book
def issue_book(books):
  try:
    book_id = int(input("Enter Book ID to issue : "))
  except ValueError:
    print("Please enter a valid numeric Book ID!")
    return

  if book_id in books:
    if books[book_id]["status"] == "Available":
      books[book_id]["status"] = "Issued"
      print("Book issued successfully!")
      save_books(books)
    else:
      print("Book is already issued!")
  else:
    print("Book ID not found!")


# Return a book
def return_book(books):
  try:
    book_id = int(input("Enter Book ID to return : "))
  except ValueError:
    print("Please enter a valid numeric Book ID!")
    return

  if book_id in books:
    if books[book_id]["status"] == "Issued":
      books[book_id]["status"] = "Available"
      print("Book returned successfully!")
      save_books(books)
    else:
      print("Book is not issued!")
  else:
    print("Book ID not found!")


# Search book by title or author
def search_book(books):
  query = input("Enter Book Title or Author Name to search : ").strip().lower()
  found = False
  for book_id, info in books.items():
    if (
        query in info["title"].lower()
        or query in info["author"].lower()
        or query == str(book_id)
    ):
      print(
          f"ID : {book_id} | Title : {info['title']} | Author :"
          f" {info['author']} | Status : {info['status']}"
      )
      found = True
  if not found:
    print("No matching book found!")


# Main menu and function calls
def main():
  books = load_books()
  while True:
    print("\n--- Library Management System ---")
    print("1. Add Book")
    print("2. View Books")
    print("3. Issue Book")
    print("4. Return Book")
    print("5. Search Book")
    print("6. Exit")

    choice = input("Enter your choice (1-6) : ").strip()

    if choice == "1":
      add_book(books)
    elif choice == "2":
      view_books(books)
    elif choice == "3":
      issue_book(books)
    elif choice == "4":
      return_book(books)
    elif choice == "5":
      search_book(books)
    elif choice == "6":
      print("Exiting program...")
      break
    else:
      print("Invalid choice! Please enter a number from 1 to 6.")


if __name__ == "__main__":
  main()
