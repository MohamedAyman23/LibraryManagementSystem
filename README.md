# Library Management System

A console-based library management application in Java. Users sign up with a username, password and role, then log in as a regular user or an administrator. All data is kept in memory while the program runs.

## Features

**Accounts**
- Sign up with a username, password and role (ADMIN or USER)
- Log in as a user or as an administrator

**Administrator menu**
- Add, remove and list members
- Add, remove and list books
- Borrow and return books on behalf of a member

**User menu**
- List books
- Borrow and return books

**Borrowing rules**
- A borrowed book is due 14 days after it is borrowed
- Each book keeps a borrowing history
- Late returns are fined per day late, and the member is suspended for 7 days
- Book details shown depend on the role: administrators also see the borrower, borrow date and due date

## Project structure

```
src/main/java/newclass/librarymanagementsystem/
├── Main.java            Entry point
├── LibrarySystem.java   Menus for sign-up, login, users and administrators
├── Library.java         Members and books, stored in HashMaps
├── Book.java            Book details, borrowing and history
├── Member.java          Member details, borrowed books and fines
├── UserAccount.java     Login account with a role
└── UserRole.java        ADMIN and USER roles
```

## Requirements

- JDK 23
- Maven

## Running

```bash
mvn compile exec:java
```

Or open the project in an IDE such as NetBeans or IntelliJ IDEA and run `Main`.

## License

MIT. See [LICENSE](LICENSE).
