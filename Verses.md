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

### Get a verse by verse id

```
GET /api/verses/{verse_id}
```
### Parameters
Name | Type | In | Description
-----|------|----|------------
verse_id | integer | path |**required**