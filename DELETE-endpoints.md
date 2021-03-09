# DELETE endpoints

/plan/:user_id  
resets the reading plan. removes all books from the plan


/read/:user_id  
resets the reading progress. removes all read verses for that user

/read/:user_id/:book_id  
removes all read verses of that user for that book

/read/:user_id/:chapter_id  
removes all read verses of that user for that chapter

/read/:user_id/:verse_id  
removes the verse from the reader's read verses