# Reading Plan

## List all the books in a user's reading plan
```
GET /api/plan/{user_id}
```    
### Parameters
Name | Type | In | Description
-----|------|----|------------
user_id | string | path | **required** 

## Add book to reading plan
```
POST /api/plan
```

### Parameters
Name | Type | In | Description
-----|------|----|------------
user_id | string | body | **required** 
book_id | string | body | **required**

## Remove books from reading plan
Resets the reading plan by default.

```
DELETE /api/plan
```
### Parameters
Name | Type | In | Description
-----|------|----|------------
user_id | string | body | **required** 
book_id | string | body | **required** removes specific book from reading plan