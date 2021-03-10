# GET Endpoints

```/users  ```  
returns the whole list of users

```/users/:user_id```   
returns the user with that id


```/books```  
returns a list of all the books

```/books/:book_id ```  
returns the book with that id

``` /books/:book_id/chapters ```  
returns all the chapters for that book

```/books/:book_id/verses```  
returns all the verses for that book


```/chapters ```  
returns a list of all the chapters

```/chapters/:chapter_id  ```  
return the chapter with that id

```/chapters/:chapter_id/verses  ```  
returns all the verses for that chapter


```/read/:user_id  ```  
returns all the verses the user has read

```/read/:user_id/:book_id  ```    
returns all the read verses for that user within that book

```/read/:user_id/:chapter_id  ```    
returns all the read verses for that user within that chapter


```/plan/:user_id```    
returns all the books in the reading goals