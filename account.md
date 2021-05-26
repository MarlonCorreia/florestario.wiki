## Account 

This route its only used to create a new user or to retrieve the token for an existing user. The **token** is used in other routes to check permissions.

## **POST `/api/account/sign-up/`**

This endpoint receive an unique username and password, for example
```json
{
"username": "The Doctor",
"password": "ihatethedaleks"
}
```
and, if successful, will return the user created, for example:
```json
{
"id": 1,
"username": "The Doctor",
"token": "1c5f05191e81d9115e0ea05a465d481db2032469"
}
``` 


## **POST `/api/account/login/`**
This endpoint receive an existing username and password, for example
```json
{
"username": "The Doctor",
"password": "ihatethedaleks"
}
```
And, if successful, will return the token for that user, for example:
```json
{
"token": "1c5f05191e81d9115e0ea05a465d481db2032469" 
}
```