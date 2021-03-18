# Reading Plan

## List all the books in a user's reading plan
```
GET /plan/{user_id}
```    
### Parameters
Name | Type | In | Description
-----|------|----|------------
user_id | string | path | **required** 

## Add book to reading plan
```
POST /plan/{user_id}
```

### Parameters
Name | Type | In | Description
-----|------|----|------------
user_id | string | path | **required** 
book_id | string | body | **required**

## Remove books from reading plan
Resets the reading plan by default.

```
DELETE /plan/:user_id
```
### Parameters
Name | Type | In | Description
-----|------|----|------------
user_id | string | path | **required** 
book_id | string | body | **required** removes specific book from reading plan