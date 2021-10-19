# Endpoints

## CRUD for user

```GET    /users/<id:int>``` Gets information about a specific user <br>
```PATCH  /users/<id:int>``` Updates a specific user's information <br>
```POST   /sign-up```        Creates a user if they don't exist <br>
```DELETE /users/<id:int>``` Deletes a user if they exist <br>

## CRUD for studio

```GET    /studios/<id:int>``` Gets information about a specific user <br>
```PATCH  /studios/<id:int>``` Updates a specific user's information <br>
```POST   /studios```        Creates a user if they don't exist <br>
```DELETE /studios/<id:int>``` Deletes a user if they exist <br>


## CRUD for Martial Arts

```GET    /martial-arts/<id:int>``` Gets information about a specific user <br>
```PATCH  /martial-arts/<id:int>``` Updates a specific user's information <br>
```POST   /martial-arts```        Creates a user if they don't exist <br>
```DELETE /martial-arts/<id:int>``` Deletes a user if they exist <br>

## CRUD for Reviews

```GET    /reviews/<id:int>``` Gets information about a specific user <br>
```PATCH  /reviews/<id:int>``` Updates a specific user's information <br>
```POST   /reviews```        Creates a user if they don't exist <br>
```DELETE /reviews/<id:int>``` Deletes a user if they exist <br>

## CRUD for Studio Photos

```GET    /studios/<id:int>/photos```          Gets all photos <br>
```PATCH  /studios/<id:int>/photos/<id:int>``` Updates a photo <br>
```POST   /studios/<id:int>/photos```          Creates a photo <br>
```DELETE /studios/<id:int>/photos/<id:int>``` Deletes a photo <br>
```DELETE /studios/<id:int>/photos```          Deletes all photos <br>


## CRUD for Studio Events

```GET    /studios/<id:int>/event```          Gets information about an event <br>
```PATCH  /studios/<id:int>/event/<id:int>``` Updates an event <br>
```POST   /studios/<id:int>/event```          Creates an event if it doesn't exist <br>
```DELETE /studios/<id:int>/event/<id:int>``` Deletes an event <br>


## CRUD for Studio Schedule

```GET    /reviews/<id:int>``` Gets information about a specific user <br>
```PATCH  /reviews/<id:int>``` Updates a specific user's information <br>
```POST   /reviews```        Creates a user if they don't exist <br>
```DELETE /reviews/<id:int>``` Deletes a user if they exist <br>


## CRUD for User Photos

```GET    /users/<id:int>/photos```          Gets all of a user's photos <br>
```PATCH  /users/<id:int>/photos/<id:int>``` Updates a user's photo <br>
```POST   /users/<id:int>/photos```          Creates a user photo <br>
```DELETE /users/<id:int>/photos```          Deletes all user photos <br>
```DELETE /users/<id:int>/photos/<id:int>``` Deletes a user photo <br>

## CRUD for User Follows

```GET    /users/<id:int>/followers```          Gets everyone the user is following <br>
```POST   /users/<id:int>/followers```          Adds a new following <br>
```DELETE /users/<id:int>/followers/<id:int>``` removes someone the user is following <br>




