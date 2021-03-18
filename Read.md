# Read

## List all read verses for user
```
GET /read/{user_id}
```  
### Parameters
Name | Type | In | Description
-----|------|----|------------
user_id | string | path | **required** 
id_type | string | query | needs to be used with filter_id <br /> identifies if filter_id is a chapter_id or book_id <br/> valid inputs are book and chapter
filter_id | integer | query | use to filter by either book_id or chapter_id
limit| integer | query | enter a number between 1 and 100 <br /> default is 50
offset| integer | query | default is 0


## Change a whole chapter to read status
```
POST  /read/{user_id}/chapter
```
### Parameters
Name | Type | In | Description
-----|------|----|------------
user_id | string | path | **required** 
chapter_id | string | body | **required**


## Change a single verse to read status

```
POST  /read/{user_id}/verse
```
### Parameters
Name | Type | In | Description
-----|------|----|------------
user_id | string | path | **required** 
verse_id | string | body | **required**



## Remove verses from read status
Completely resets the reading progress of the user by default. Use query parameters {book_id}, {user_id} or {verse_id} to limit it to a specific book, chapter or verse.
```
DELETE /read/{user_id}
```
### Parameters
Name | Type | In | Description
-----|------|----|------------
user_id | string | path | **required** 
book_id | string | query | removes all verses in that book from read status<br/>cannot be used at the same time as chapter_id or verse_id parameter
chapter_id | string | query | removes all verses in that chapter from read status<br/>cannot be used at the same time as book_id or verse_id parameter
verse_id | string | query |  <br /> removes specific verse from read status<br/>cannot be used at the same time as chapter_id or book_id parameter
