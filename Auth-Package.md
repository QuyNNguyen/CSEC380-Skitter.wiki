This page is about the authentication package running on our auth server. The source code is located [here](https://github.com/QuyNNguyen/CSEC380-Skitter/tree/master/AuthenticationServer).

### Communication with the Server
communication with the server is handled through http requests. There are three functions listed below that work with the server. Requests should be sent to `http://authserver:8080/_function_name_`


# Functions
below is an explanation of each function as well as how to use it.

***

### register
This function handles the registration of a new Skitter user. Only users with a valid RIT account or that meet special criteria can register with skitter. 

***

### login
This function handles the authenticating the credentials of a Skitter user.

**Parameters**: 

eml - The email of the user

passwd - The users password

**Returns**: String

The returned string will be one of three responses:
* success - credentials validated
* login failed - credentials were incorrect
* register - user does not have a skitter account (to be removed as this enables user enumeration)

***

### isAuthenticated
This function verifies that the current session is valid and belongs to the user.
