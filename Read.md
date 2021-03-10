# Read

## List all read verses for user
```
GET /read/{user_id}
```  
### Parameters
Name | Type | In | Description
-----|------|----|------------
user_id | string | path | **required** 
book_id | string | query | filters verses by book
cannot be used at the same time as chapter_id parameter
chapter_id | string | query | filters verses by chapter
cannot be used at the same time as book_id parameter



POST 
/read/:user_id/chapter
body {
    chapter_id
}
change all verses in that chapter to read

/read/:user_id/verse

DELETE

/read/:user_id  
resets the reading progress. removes all read verses for that user

/read/:user_id/:book_id  
removes all read verses of that user for that book

/read/:user_id/:chapter_id  
removes all read verses of that user for that chapter

/read/:user_id/:verse_id  
removes the verse from the reader's read verses