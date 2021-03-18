# Chapters

## List all chapters
```
GET /chapters 
```  

## Get a specific chapter
```
GET /chapters/{chapter_id}
```  
### Parameters
Name | Type | In | Description
-----|------|----|------------
chapter_id | string | path | **required** chapter_id parameter
limit| integer | query | enter a number between 1 and 100 <br /> default is 20
offset| integer | query | default is 0

## List all verses for a chapter
```
GET /chapters/{chapter_id}/verses 
```  
### Parameters
Name | Type | In | Description
-----|------|----|------------
chapter_id | string | path | **required** chapter_id parameter

