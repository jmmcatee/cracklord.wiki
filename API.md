# Overview

The following documentation exists to provide documentation for the RESTful API used to communicate with the queue.  The API is divided into the following key areas: 

* Users / Credentials
  * [Login](#user-login) - /login
  * [Logout](#user-logout) - /logout
* Tools
* Jobs
  * [List](#job-list) - /job/list
  * [Form](#job-form) - /job/create/form
  * [Create](#job-create) - /job/create
  * [Read](#job-read) - /job/read
  * [Reorder](#job-reorder) - /job/reorder
  * [Pause](#job-pause) - /job/pause
  * [Delete](#job-delete) - /job/delete
* Resources
  * [List](#resource-list) - /resource/list
  * [Create](#resource-create) - /resource/create
  * [Read](#resource-read) - /resource/read
  * [Pause](#resource-pause) - /resource/pause
  * [Shutdown](#resource-shutdown) - /resource/shutdown
  * [Delete](#resource-delete) - /resource/delete

## Terminology
- Queue Manager – The master controller / server for the entire environment.  Manages the queue and keeps everything running.
- Resource – Individual servers / systems running that control tools and resources for the Queue Manager. 
- Tool – An external command or internal process that uses a specific type of resource, takes in a group of arguments and hashes, and attempts to crack these hashes. 
- Queue – The master queue that all jobs: running, paused, and stopped are kept in.  
- Job – An individual job within the queue that is passed to individual Resource Clients 

# API Documentation
## Users / Credentials
### Login <a name="user-ogin"></a>

__Function Name:__ /login  

Allows the user to send a username and password and provides them with an authentication token to utilize for all further communications with the server.  

__Methods Accepted:__ POST/GET  

__Arguments:__  
+ username: [string]  - The username of the system  
+ password: [string]  - The users passwords  

__Return Value__  
+ status: [int] - The return code for our function, see https://github.com/jmmcatee/cracklord/wiki/API-Status-Codes.
+ message: [string] - A message based on the return code.
+ token: [string]  - Provided by server to authenticate all future system activities.   

__Example Return__  

    {  
        "status": 200,
        "message": "Login successful",
        "token": "29edk1930d0129d910d91029d81",
    }  

### Logout <a name="user-logout"></a>
__Function Name:__ /logout  

This function allows a user to deactivate their token and log out from the system.  

__Methods Accepted:__ POST/GET  
__Arguments:__  

+ token: [string] -  User authentication token. 

__Return Value__  

+ status: [int] - The return code for our function, see https://github.com/jmmcatee/cracklord/wiki/API-Status-Codes.
+ message: [string] - A message based on the return code.

__Example Return__  

    {  
      "status": 200,
      "message": "OK",
    }  


## Tools 

## Job

### List <a name="job-list"></a>
__Function Name:__   /job/list

This will return a list of all jobs in the queue with some basic statistics about each job.

__Methods Accepted:__ POST/GET  
__Arguments:__  

+ token: [string] -  User authentication token. 

__Return Value__  

+ status: [int] - The return code for our function, see https://github.com/jmmcatee/cracklord/wiki/API-Status-Codes.
+ message: [string] - A message based on the return code.
The returned value is a JSON array for all of the jobs in the queue with each item containing the following:

+ jobid: [string] – ID of the Job
+ name: [string] – Name of the job
+ status: [string] - The status of the job (running, paused, stopped, none)
+ resourceid: [string]  –  Resource the job is running on
+ owner: [string] - The username of the creator of the job
+ starttime: [timestamp] – UNIX Timestamp for the start time of the Job
+ crackedhashes: [int] – Number of hashes that have been cracked. 
+ totalhashes: [int] - Number of hashes that were submitted
+ percentage: [int] – Percentage of job completion

__Example Return__  

    }
      "status": 200,
      "message": "OK",
      "jobs": [] {   
        "jobid": "29d0109d2098d98109dk1lk35",
        "name": "Crack for ABC",
        "status": "running",
        "resourceid": "3939d91jdk1d90alq291209dl21",
        "owner": "lucas.morris",
        "starttime": 1424041099,
        "crackedhashes": 12,
        "totalhashes": 211,
        "percentage": 32,
      }  
    }

### Form <a name="job-form"></a>
__Function Name:__  /job/create/form

TODO

__Methods Accepted:__ POST/GET  
__Arguments:__  

TODO 

__Return Value__  

TODO

__Example Return__  

    {  
      "status": 200,
      "message": "OK",
    }  

### Create <a name="job-create"></a>
__Function Name:__   /job/create

Create a Job to be added to the Queue.  Takes three static pieces of information, the user token, tool, and name.  The remaining item is a list of form information produced from the job/create/form function.

__Methods Accepted:__ POST/GET  
__Arguments:__  
+ token: [string] -  User authentication token. 
+ toolid: [string] - ID of the tool to be used
+ name: [string] - Name used to track the job
+ params: [string] - JSON of parameters from new job form

__Return Value__  

+ status: [int] - The return code for our function, see https://github.com/jmmcatee/cracklord/wiki/API-Status-Codes.
+ message: [string] - A message based on the return code.
+ jobid: [string] - The UUID of the job that was created.

__Example Return__  

    {  
      "status": 200,
      "message": "OK",
      "jobid": "29d0109d2098d98109dk1lk35"
    }  

### Read <a name="job-read"></a>
__Function Name:__  /job/read 

Get a detailed status on a specific job

__Methods Accepted:__ POST/GET  
__Arguments:__  
+ token: [string] -  User authentication token. 
+ jobid: [string] – ID of the Job

__Return Value__  

+ status: [int] - The return code for our function, see https://github.com/jmmcatee/cracklord/wiki/API-Status-Codes.
+ message: [string] - A message based on the return code.
TODO - should be ALL THE THINGS!

__Example Return__  

    {  
      "status": 200,
      "message": "OK",
    }  

### Reorder <a name="job-reorder"></a>
__Function Name:__  /job/reorder 

Take the listing of jobs within the queue and reorder the stack.

__Methods Accepted:__ POST/GET  
__Arguments:__  

+ token: [string] -  User authentication token. 
+ joborder: [array] - An array, in order, of job IDs based on their priority in the queue.

__Return Value__  

+ status: [int] - The return code for our function, see https://github.com/jmmcatee/cracklord/wiki/API-Status-Codes.
+ message: [string] - A message based on the return code.

__Example Return__  

    {  
      "status": 200,
      "message": "OK",
    }  

### Pause <a name="job-pause"></a>
__Function Name:__  /job/pause 

Pause a currently running job.

__Methods Accepted:__ POST/GET  
__Arguments:__  
+ token: [string] -  User authentication token. 
+ jobid: [string] – ID of the Job

__Return Value__  

+ status: [int] - The return code for our function, see https://github.com/jmmcatee/cracklord/wiki/API-Status-Codes.
+ message: [string] - A message based on the return code.

__Example Return__  

    {  
      "status": 200,
      "message": "OK",
    }  


### Delete<a name="job-delete"></a>
__Function Name:__  /job/delete 

Delete a job from the queue.

__Methods Accepted:__ POST/GET  
__Arguments:__  

+ token: [string] -  User authentication token. 
+ jobid: [string] – ID of the Job
 
__Return Value__  

+ status: [int] - The return code for our function, see https://github.com/jmmcatee/cracklord/wiki/API-Status-Codes.
+ message: [string] - A message based on the return code.

__Example Return__  

    {  
      "status": 200,
      "message": "OK",
    }  


## Resources

### List <a name="resource-list"></a>

__Function Name:__  /resource/list 

Delete a job from the queue.

__Methods Accepted:__ POST/GET  
__Arguments:__  

+ token: [string] -  User authentication token. 
 
__Return Value__  

+ status: [int] - The return code for our function, see https://github.com/jmmcatee/cracklord/wiki/API-Status-Codes.
+ message: [string] - A message based on the return code.
+ resources: [array] - An array of resources that includes the following information:
  + resourceid: [string] - String ID of the resource
  + status: [string] - Current status of the resource (enabled, disabled, shutdown, etc.)
  + tools: [array] - An array of strings with the name of each tool on this resource

__Example Return__  

    {  
      "status": 200,
      "message": "OK",
      "resources": [] {
        "resourceid": "2390309g1kdlk12109ge1209u13",
        "status": "running",
        "tools": [
          "Hashcat - Dictionary", 
          "Hashcat - Brute Force",
          "John the Ripper - Brute",
        ],
      }
    }  

### Create <a name="resource-create"></a>
__Function Name:__  /resource/create 

Connect a resource to the queue for use.  This works by providing the IP address of the resource that we should connect to, at which point the queue will then connect to the resource and add it to the queue. 

__Methods Accepted:__ POST/GET  
__Arguments:__  

+ token: [string] -  User authentication token. 
+ key: [string] - Connection key configured on the resource.  Note: This is only used during intitial connection, not to secure the ongoing connection.

__Return Value__  

+ status: [int] - The return code for our function, see https://github.com/jmmcatee/cracklord/wiki/API-Status-Codes.
+ message: [string] - A message based on the return code.

__Example Return__  

    {  
      "status": 200,
      "message": "OK",
    }  


### Read <a name="resource-read"></a>
__Function Name:__  /resource/read 

Get all information about a resource.

__Methods Accepted:__ POST/GET  
__Arguments:__  

+ token: [string] -  User authentication token. 
+ resourceid: [string] – ID of the Job
 
__Return Value__  

+ status: [int] - The return code for our function, see https://github.com/jmmcatee/cracklord/wiki/API-Status-Codes.
+ message: [string] - A message based on the return code.


__Example Return__  

    {  
      "status": 200,
      "message": "OK",
    }  

### Pause <a name="resource-pause"></a>
__Function Name:__  /resource/pause 

Pause all jobs on the resource

__Methods Accepted:__ POST/GET  
__Arguments:__  

+ token: [string] -  User authentication token. 
+ resourceid: [string] – ID of the Job
 
__Return Value__  

+ status: [int] - The return code for our function, see https://github.com/jmmcatee/cracklord/wiki/API-Status-Codes.
+ message: [string] - A message based on the return code.

__Example Return__  

    {  
      "status": 200,
      "message": "OK",
    }  


### Shutdown <a name="resource-shutdown"></a>
__Function Name:__  /resource/shutdown 

Shutdown a resource, which will result in any jobs running on that resource being stopped.  The resource will remain configured.

__Methods Accepted:__ POST/GET  
__Arguments:__  

+ token: [string] -  User authentication token. 
+ resourceid: [string] – ID of the Job
 
__Return Value__  

+ status: [int] - The return code for our function, see https://github.com/jmmcatee/cracklord/wiki/API-Status-Codes.
+ message: [string] - A message based on the return code.

__Example Return__  

    {  
      "status": 200,
      "message": "OK",
    }  

### Delete <a name="resource-delete"></a>
__Function Name:__  /resource/delete 

Completely delete a resource from our system, stopping all jobs, deleting all data, and removing everything associated with it.

__Methods Accepted:__ POST/GET  
__Arguments:__  

+ token: [string] -  User authentication token. 
+ resourceid: [string] – ID of the Job
 
__Return Value__  

+ status: [int] - The return code for our function, see https://github.com/jmmcatee/cracklord/wiki/API-Status-Codes.
+ message: [string] - A message based on the return code.

__Example Return__  

    {  
      "status": 200,
      "message": "OK",
    }  


