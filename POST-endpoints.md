# POST endpoints
/user  
body {
    username,
    email
    userid
}
create new user

/plan/:user_id
body {
    book_id
}
add new book to reading plan for user

/read/:user_id/chapter
body {
    chapter_id
}
change all verses in that chapter to read

/read/:user_id/verse