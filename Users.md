# Users

## Get user
fetches a user from the database
```
GET /users/{user_id}
```
### Parameters
Name | Type | In | Description
-----|------|----|------------
userid | string | path | **required** unique identifier for user from auth0

## Create a new user
adds a new user to the database
``` 
POST /user
```  
### Parameters
Name | Type | In | Description
-----|------|----|------------
username | string | body | **required**
email | string | body | **required**
userid | string | body | **required** unique identifier for user from auth0

## Delete user
Removes the user from the database
```
GET /users/{user_id}
```
### Parameters
Name | Type | In | Description
-----|------|----|------------
userid | string | path | **required** unique identifier for user from auth0