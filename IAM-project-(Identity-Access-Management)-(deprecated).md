
# IAM Api EndPoints:


## Summary:

3: /api/Access/GetTokenForThisUser                      //Aka "Login"

4: /api/UserManagement/CreateUserWithUserRole           //Aka register user

5: /api/UserManagement/RemoveThisUser

6: /api/UserManagement/GetAllUsers

7: /api/UserManagement/ReadRolesFromUser                //aka get user details

8: /api/UserManagement/WriteRolesToUser                 //aka Update user

9: /api/UserManagement/GetAllRoles                      //Requiered when building the user detaild page that shows all possible and selected roles for user


## Notes:

Note 1: Roles is embedded into the token, frontend will probably only need to pass token around and not read it. 

Note 2: Logout is tricky with token. Logout is optional and not included below.

Note 3: There are 5 possible roles, where each user can have one or many roles. ("User", "Admin", "Root", "Spare1", "Spare2").

Note 4: Admin can change things in WebShop, ie orders. root can change users in IAM ie user roles.

Note 5: Users can not change their password.

Note 6: If the body has data or a token is in the header, we have to use the POST verb, ie all of below is POST.

Note 7: Username is always the email, ie username and email will always be identical in the EF-Identity db.

---------------------


## 3:

/api/Access/GetTokenForThisUser                      //Aka "Login"

POST

{

         "email": "string",		//Must be correct Email
	 "password": "string"		//No requirements to start with

}

//Success

Returns: 

{

eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1bmlxdWVfbmFtZSI6InRlc3RAdGVzdC5jb20iLCJuYmYiOjE2MjgxNTE0NzcsImV4cCI6MTYyODE1MTUzNywiaWF0IjoxNjI4MTUxNDc3fQ.Z7HXpdWil15nKMDS0x71ww1wGF1N-sUr6txdU8qcklY

}
STATUS 200 OK

//If fail

Returns:

STATUS 401 Unauthorized //Incorrect user(email) or pass.

------------------------

## 4:

/api/UserManagement/CreateUserWithUserRole            //Aka register

POST

{

         "email": "string",		//Must be correct Email
	 "password": "string"		//No requirements to start with

}

//Success

Returns: 

STATUS 200 OK

//If fail

Returns:

STATUS 409 Conflict //User already exists.

------------------------

## 5:

/api/UserManagement/RemoveThisUser

[Header must contain token with "root" Role]

POST

{

         "email": "string"		//Must be correct Email

}

//Success

Returns: 

{

}

STATUS 200 OK

//If fail

Returns:

STATUS 400 Bad Request //User not found.

------------------------

## 6:

/api/UserManagement/GetAllUsers

[Header must contain token with "root" Role]

POST

{

}

//Success

Returns: 

{

	//List of all users, ie a list of username.

}

STATUS 200 OK

//If fail

Returns:

STATUS 400 Bad Request //User list is Empty

------------------------

## 7:

/api/UserManagement/ReadRolesFromUser                 //aka get user details

[Header must contain token with "root" Role]

POST

{
	"email":"string"
}

//Success

Returns: 

{

	"roles":["User", "Admin"] 	//could be more roles, also the text convention could be different, will update/test asap.

}

STATUS 200 OK

//If fail

Returns:

STATUS 400 Bad Request //User not found

------------------------

## 8:

/api/UserManagement/WriteRolesToUser                 //aka Update user

[Header must contain token with "Root" Role]

POST

{

	"email":"string",
	"roles":["User", "Admin", "Root"] 	//could be more roles, also the text convention could be different, will update/test asap.

}

//Success

Returns: 

{

}

STATUS 200 OK

//If fail

Returns:

STATUS 400 Bad Request //User not found, or faulty data


##9

/api/UserManagement/GetAllRoles               //Required when building the user detailed page that shows all possible and selected roles for user

[Header must contain token with "Root" Role]

POST

{

}

//Success

Returns: 

{

            "roles":["User", "Admin", "Root", "Spare1", "Spare2"] 	//All possible roles

}

STATUS 200 OK

//If fail

Returns:

STATUS 400 Bad Request 


------------------------
