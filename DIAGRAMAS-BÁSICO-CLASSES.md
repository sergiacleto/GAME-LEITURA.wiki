Welcome to the GAME-LEITURA wiki!
## Diagrama de Classes com Foco em TDD

```plaintext
+----------------------+                   +----------------------+
|      User            |                   |      Book            |
+----------------------+                   +----------------------+
| - username           |                   | - title              |
| - password           |                   | - author             |
| - points             |                   | - read               |
+----------------------+                   | - genre              |
        |                                      +------------------+
        |                                      |
        |                                      |
+----------------------+                   +----------------------+
|  UserService         |                   |  BookService         |
+----------------------+                   +----------------------+
| + login()            |                   | + getAllBooks()      |
| + getPoints()        |                   | + markAsRead()       |
+----------------------+                   | + addBook()          |
        |                                      +------------------+
        |                                      |
        |                                      |
+----------------------+                   +----------------------+
| UserController       |                   | BookController       |
+----------------------+                   +----------------------+
| + loginUser()        |                   | + listBooks()        |
| + viewUserPoints()   |                   | + viewBookDetails()  |
|                      |                   | + markBookAsRead()   |
+----------------------+                   | + addBook()          |
                                           +----------------------+

+----------------------+                   +----------------------+
| TestUserService      |                   | TestBookService      |
+----------------------+                   +----------------------+
| + testLogin()        |                   | + testGetAllBooks()  |
| + testGetPoints()    |                   | + testMarkAsRead()   |
+----------------------+                   | + testAddBook()      |
        |                                      +------------------+
        |                                      |
        |                                      |
+----------------------+                   +----------------------+
| TestUserController   |                   | TestBookController   |
+----------------------+                   +----------------------+
| + testLoginUser()    |                   | + testListBooks()    |
| + testViewUserPoints()