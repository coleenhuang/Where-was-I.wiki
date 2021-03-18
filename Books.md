# Books

##  List all books
``` 
GET /books
```  
### Parameters
Name | Type | In | Description
-----|------|----|------------
testament | string | query | Use to filter by old or new testament <br /> Valid inputs are "Old" or "New" 

### Default response
```
Status: 200 OK
```
```
[
    {
        "id": 1,
        "book_name": "Matthew",
        "num_of_chapts": 28,
        "testament": "New"
    },
    {
        "id": 2,
        "book_name": "Mark",
        "num_of_chapts": 16,
        "testament": "New"
    }
]
```


## Get a specific book
```
GET /books/{book_id}
```  
### Parameters
Name | Type | In | Description
-----|------|----|------------
book_id | string | path | **required** book_id parameter

## List all chapters within a book
``` 
GET /books/{book_id}/chapters 
```  
### Parameters
Name | Type | In | Description
-----|------|----|------------
book_id | string | path | **required** book_id parameter


## List all verses within a book
```
 GET /books/{book_id}/verses
```  


### Parameters
Name | Type | In | Description
-----|------|----|------------
book_id | string | path | **required** book_id parameter
limit| integer | query | enter a number between 1 and 100 <br /> default is 50
offset| integer | query | default is 0