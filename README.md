# Library-Management-System-Java
Console-based Library Management System using Java and MySQL.
# Library Management System (Java)
A simple console-based application to manage books in a library.  
Built using Java and MySQL with JDBC for database connectivity.

## Features
- Add new books  
- Issue and return books  
- Display available books  
- Store records in MySQL database

## Technologies Used
- Java  
- MySQL  
- JDBC

## How to Run
1. Create a MySQL database named `librarydb`.
2. Import the `books` table (columns: id, title, author, status).
3. Update the JDBC connection URL, username, and password in the Java file.
4. Compile and run the program:
   ```bash
   javac Library.java
   java Library
