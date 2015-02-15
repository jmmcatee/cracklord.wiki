# Overview

The following documentation exists to provide documentation for the RESTful API used to communicate with the queue.  The API is divided into the following key areas: 

* Users / Credentials
  * [Login](#Login)
  * [Logout](#Logout)
* Tools
  * List
  * Types
* Jobs
  * List
  * Create
  * Read
  * Reorder
  * Pause
  * Delete
* Resources
  * List
  * Pause All On Resource
  * Shutdown
  * Create
  * Read
  * Delete

## Terminology
- Queue Manager – The master controller / server for the entire environment.  Manages the queue and keeps everything running.
- Resource – Individual servers / systems running that control tools and resources for the Queue Manager. 
- Tool – An external command or internal process that uses a specific type of resource, takes in a group of arguments and hashes, and attempts to crack these hashes. 
- Queue – The master queue that all jobs: running, paused, and stopped are kept in.  
- Job – An individual job within the queue that is passed to individual Resource Clients 

# API Documentation
## Users / Credentials
### Login <a name="Login"></a>

__Function Name:__ /login  

Allows the user to send a username and password and provides them with an authentication token to utilize for all further communications with the server.  

__Methods Accepted:__ POST/GET  

__Arguments:__  
+ username: [string]  - The username of the system  
+ password: [string]  - The users passwords  

__Return Value__  
A JSON object with the username and Auth token to be given each time a AJAX call is made.  
+ token: [string] Provided by server to authenticate all future system activities.   

__Example Return__  

    {  
        "token": "29edk1930d0129d910d91029d81"  
    }  

### Logout <a name="Logout"></a>
__Function Name:__ /logout  

This function allows a user to deactivate their token and log out from the system.  

__Methods Accepted:__ POST/GET  
__Arguments:__  
+ token: [string] -  User authentication token. 

__Return Value__  

None

__Example Return__  

    {  
    }  


## Tools 

## Job

## Resources
