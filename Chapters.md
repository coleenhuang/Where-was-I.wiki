# Chapters

## List all chapters
```
GET /chapters 
```  
### Parameters
Name | Type | In | Description
-----|------|----|------------
limit| integer | query | enter a number between 1 and 100 <br /> default is 50
offset| integer | query | default is 0

## Get a specific chapter

### Get by chapter id
```
GET /chapters/{chapter_id}
```  
### Parameters
Name | Type | In | Description
-----|------|----|------------
chapter_id | string | path | **required** chapter_id parameter


### Get by chapter name
```
GET /chapters/{book_id}/{chapter_name}
```  
### Parameters
Name | Type | In | Description
-----|------|----|------------
book_id | string | path | **required** book_id parameter
chapter_name | string | path | **required** chapter_name parameter





