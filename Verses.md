# Verses Endpoints

## List all verses
```
GET /api/verses
```
### Parameters
Name | Type | In | Description
-----|------|----|------------
limit| integer | query | enter a number between 1 and 100 <br /> default is 50
offset| integer | query | default is 0

## Get a specific verse
There are two ways to do this either by the verse id, or by the chapter id and verse name.

### By verse id
```
GET /api/verses/{verse_id}
```
### Parameters
Name | Type | In | Description
-----|------|----|------------
verse_id | integer | path |**required**

------------------

### By chapter id and verse name
```
GET /api/verses/{chapter_id}/{verse_name}
```
### Parameters
Name | Type | In | Description
-----|------|----|------------
chapter_id | integer | path |**required**
verse_name | integer | path |**required**