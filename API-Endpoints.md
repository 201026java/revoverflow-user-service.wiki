List of current application endpoints:


GetAllUsers
```
/user

The API endpoint searches and returns all users available in the database.
Returned as a list.
```

GetUserById
```
/user/{id}

For this API endpoint, the User Repository will find the User by their ID. 
The Optional object takes the User Entity as a cast to search if there is a user
by that ID. If the User is present, then it will return the user and retrieve the 
RSS points as well. If the User is not present, then null will be returned. 
```

LoginUser
```
/user/login

This API endpoint logins in the User from the (RSS) Revature Swag Shop Account Service
that would return the login user to the home page of the RSS. This will
also allow the user to be able to access the RevOverflow web application
as well. 
```

AuthUser
```
/user/authorize

This API endpoint takes a user by argument and checks them and their authorization
against the database.  This is used to verify a user is authorized to do something.
Returns a user.
```
