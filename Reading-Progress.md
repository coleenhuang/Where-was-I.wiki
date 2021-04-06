# List the reading progress by user

```
GET /api/read/{userid}
```
### Parameters
Name | Type | In | Description
-----|------|----|------------
user_id | string | path | **required** 

## Add reading progress of user
```
POST /api/read/{user_id}
```

### Parameters
Name | Type | In | Description
-----|------|----|------------
user_id | string | path | **required** 
chapter_id | integer | body | **required**
end_verse | integer| body | **required**


## Update reading progress of user
```
PATCH /api/read/{user_id}
```

### Parameters
Name | Type | In | Description
-----|------|----|------------
user_id | string | path | **required** 
chapter_id | integer | body | **required**
end_verse | integer| body | **required**

## Reset reading progress

```
DELETE /plan/:user_id
```
### Parameters
Name | Type | In | Description
-----|------|----|------------
user_id | string | path | **required** 
