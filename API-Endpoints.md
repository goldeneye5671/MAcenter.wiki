# Endpoints

## CRUD for user

```GET    /users/<id:int>``` Gets information about a specific user
```PATCH  /users/<id:int>``` Updates a specific user's information
```POST   /sign-up```        Creates a user if they don't exist
```DELETE /users/<id:int>``` Deletes a user if they exist

## CRUD for studio

```GET    /studios/<id:int>``` Gets information about a specific user
```PATCH  /studios/<id:int>``` Updates a specific user's information
```POST   /studios```        Creates a user if they don't exist
```DELETE /studios/<id:int>``` Deletes a user if they exist


## CRUD for Martial Arts

```GET    /martial-arts/<id:int>``` Gets information about a specific user
```PATCH  /martial-arts/<id:int>``` Updates a specific user's information
```POST   /martial-arts```        Creates a user if they don't exist
```DELETE /martial-arts/<id:int>``` Deletes a user if they exist

## CRUD for Reviews

```GET    /reviews/<id:int>``` Gets information about a specific user
```PATCH  /reviews/<id:int>``` Updates a specific user's information
```POST   /reviews```        Creates a user if they don't exist
```DELETE /reviews/<id:int>``` Deletes a user if they exist

## CRUD for Studio Photos

```GET    /studios/<id:int>/photos```          Gets all photos
```PATCH  /studios/<id:int>/photos/<id:int>``` Updates a photo
```POST   /studios/<id:int>/photos```          Creates a photo
```DELETE /studios/<id:int>/photos/<id:int>``` Deletes a photo
```DELETE /studios/<id:int>/photos```          Deletes all photos


## CRUD for Studio Events

```GET    /studios/<id:int>/event```          Gets information about an event
```PATCH  /studios/<id:int>/event/<id:int>``` Updates an event
```POST   /studios/<id:int>/event```          Creates an event if it doesn't exist
```DELETE /studios/<id:int>/event/<id:int>``` Deletes an event


## CRUD for Studio Schedule

```GET    /reviews/<id:int>``` Gets information about a specific user
```PATCH  /reviews/<id:int>``` Updates a specific user's information
```POST   /reviews```        Creates a user if they don't exist
```DELETE /reviews/<id:int>``` Deletes a user if they exist


## CRUD for User Photos

```GET    /users/<id:int>/photos```          Gets all of a user's photos
```PATCH  /users/<id:int>/photos/<id:int>``` Updates a user's photo
```POST   /users/<id:int>/photos```          Creates a user photo
```DELETE /users/<id:int>/photos```          Deletes all user photos
```DELETE /users/<id:int>/photos/<id:int>``` Deletes a user photo

## CRUD for User Follows

```GET    /users/<id:int>/followers```          Gets everyone the user is following
```POST   /users/<id:int>/followers```          Adds a new following
```DELETE /users/<id:int>/followers/<id:int>``` removes someone the user is following




