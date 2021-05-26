## author

This route has all the CRUD methods for the author model. All the methods for this route requires and token authentication, check the [account](https://github.com/MarlonCorreia/florestario/wiki/account) route to learn more.

## **GET `/api/authors/`** 
List all the authors in the database, for example
```json
[
 {
  "name": "Cyberman",
  "picture": "https://thedoctorwhosite.co.uk/wp-images/cybermen/types/v12-head.jpg"
 },
...
]
``` 

## **GET `/api/authors/<author_id>`**
Returns the author information for the **author_id** received in the url, for example
```json
{
 "id": <author_id>,
 "name": "Cyberman",
 "picture": "https://thedoctorwhosite.co.uk/wp-images/cybermen/types/v12-head.jpg"
}
```

## **POST `/api/authors/`**
Receive a new author with an unique name and a picture for that author. 

## **PUT `/api/authors/<author_id>`**
Update the name or picture for the author with the **author_id** passed in the request

## **DELETE `/api/authors/<author_id>`**
Deletes the author with the **author_id** passed in the request