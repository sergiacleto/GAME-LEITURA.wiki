## Diagrama de Sequência com Foco em TDD
```plaintext
User         ->   UserController    ->   BookService    ->   Book
 |                     |                    |                  |
 |      markAsRead()   |                    |                  |
 |-------------------->|   markBookAsRead() |                  |
 |                     |-------------------->|   findBook()    |
 |                     |                    |----------------->|
 |                     |                    |     setRead()    |
 |                     |                    |<-----------------|
 |                     |<-------------------|                  |
 |<--------------------|                    |                  |

TestBookService
 |                     |                    |                  |
 |  testMarkAsRead()   |                    |                  |
 |-------------------->|   markBookAsRead() |                  |
 |                     |-------------------->|   findBook()    |
 |                     |                    |----------------->|
 |                     |                    |     setRead()    |
 |                     |                    |<-----------------|
 |                     |<-------------------|                  |
 |<--------------------|                    |                  |
```markdown
