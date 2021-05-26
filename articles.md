## articles

This route has all the CRUD methods for the article model. All the write the methods for this route requires and token authentication, check the [account](https://github.com/MarlonCorreia/florestario/wiki/account) route to learn more. The read methods are available but they had some restrictions.

## **GET `/api/articles/`**
List all the articles in the database, for example:

  - **Authenticated**
```json
[
 {
  "id": 1,
  "title": "Why is the 4th doctor the best?",
  "category": "doctor who",
  "summary": "Basically, we all know that the 4th doctor is the best, but why?",
  "first_paragraph": "Do you also wonder why?",
  "body": "Ok guys, here i'm going yo start the main reasons why the 4th doctor...",
  "author": {
     "id": 1,
     "name": "4th Doctor",
     "picture": "https://www.doctorwhotv.co.uk/wp-content/uploads/tom-baker-classic.jpg"
  } 
 }
...
]
```
  - **Non-Authenticated**
```json
[
 {
  "id": 1,
  "title": "Why is the 4th doctor the best?",
  "category": "doctor who",
  "summary": "Basically, we all know that the 4th doctor is the best, but why?",
  "first_paragraph": "Do you also wonder why?",
  "author": {
     "id": 1,
     "name": "4th Doctor",
     "picture": "https://www.doctorwhotv.co.uk/wp-content/uploads/tom-baker-classic.jpg"
  } 
 }
...
]
```

In this endpoint, you can apply an filter with the query `?category=<category>`

## **GET `/api/articles/<article_id>`**
Returns the article information for the **article_id** provided in the request.  
  - **Authenticated**
```json
{
 "id": <article_id>,
 "title": "Why is the 4th doctor the best?",
 "category": "doctor who",
 "summary": "Basically, we all know that the 4th doctor is the best, but why?",
 "first_paragraph": "Do you also wonder why?",
 "body": "Ok guys, here i'm going yo start the main reasons why the 4th doctor...",
 "author": {
    "id": 1,
    "name": "4th Doctor",
    "picture": "https://www.doctorwhotv.co.uk/wp-content/uploads/tom-baker-classic.jpg"
 } 
}

```
  - **Non-Authenticated**
```json

{
 "id": <article_id>,
 "title": "Why is the 4th doctor the best?",
 "category": "doctor who",
 "summary": "Basically, we all know that the 4th doctor is the best, but why?",
 "first_paragraph": "Do you also wonder why?",
 "author": {
    "id": 1,
    "name": "4th Doctor",
    "picture": "https://www.doctorwhotv.co.uk/wp-content/uploads/tom-baker-classic.jpg"
 } 
}
```

## **POST `/api/articles/`**
Creates a new article, the **author** field must be and integer being and existing **author_id**

## **PUT `/api/articles/<article_id>`**
Updates article information for the article provided in the **article_id**

## **DELETE `/api/articles/<article_id>`**
Deletes the article provided in the **article_id**

