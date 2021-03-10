# Reading Plan
```
GET /plan/:user_id
```    
returns all the books in the reading goals

/plan/:user_id
body {
    book_id
}
add new book to reading plan for user

```
DELETE /plan/:user_id  
```
resets the reading plan. removes all books from the plan