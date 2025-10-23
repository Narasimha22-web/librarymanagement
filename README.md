📚 Library Management System (OOP in Java)
🎯 Objective

Develop a mini system to manage books and users using Object-Oriented Programming (OOP) concepts in Java.
This project demonstrates the use of classes, objects, methods, encapsulation, and modular design.

🛠️ Tools & Technologies

Language: Java

IDE/Editor: VS Code / IntelliJ IDEA / Terminal

Concepts Used: OOP, Encapsulation, Constructors, Methods, Lists

🧩 Classes Overview

Book

Represents a single book in the library.

Stores book title and issue status.

Methods:

issue() – Marks the book as issued

returnBook() – Marks the book as returned

User

Represents a library user.

Stores user ID and name.

Library

Manages the collection of books.

Handles adding, issuing, and returning books.

Methods:

addBook(Book book)

showAvailableBooks()

issueBook(String title)

returnBook(String title)

Main

Acts as the entry point of the program.

Provides a menu-driven interface for user interaction.

🧠 Features

✅ Add sample books to the library
✅ View all available books
✅ Issue a book to a user
✅ Return an issued book
✅ Prevents issuing a book that’s already borrowed
