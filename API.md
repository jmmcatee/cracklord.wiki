# Overview

The following documentation exists to provide documentation for the RESTful API used to communicate with the queue.  The API is divided into the following key areas: 

* Users / Credentials
  * [Login](#user-login)
  * [Logout](#user-logout)
* Tools
  * [List](#tool-list)
* Jobs
  * [List](#job-list)
  * [Form](#job-form)
  * [Create](#job-create)
  * [Read](#job-read)
  * [Reorder](#job-reorder)
  * [Pause](#job-pause)
  * [Delete](#job-delete)
* Resources
  * [List](#resource-list)
  * [Create](#resource-create)
  * [Read](#resource-read)
  * [Pause](#resource-pause)
  * [Shutdown](#resource-shutdown)
  * [Delete](#resource-delete)

## Terminology
- Resource – Individual servers / systems running that control tools and resources for the Queue Manager. 
- Tool – An external command or internal process that uses a specific type of resource, takes in a group of arguments and hashes, and attempts to crack these hashes. 
- Queue – The master queue that all jobs: running, paused, and stopped are kept in.  This is the master controller for the entire envrionment.
- Job – An individual job within the queue that is passed to individual Resource Clients 

## Notes
The API is hosted on the Queue at https://<HOST>/api and must be accessed over HTTPS.  As noted below, all requests must be authenticated utilizing the token provided through the login resource as described below.  In the case of GET requests, parameters will be expected within the query string.  In the case of POST requests, properties should be submitted as a JSON hash (don't forget to set Content-Type: application/json)! 

For all requests, a response code and message is provided whether it is successful or failed.  For additional information, see [[API-Status-Codes]] on the specific codes returned.  

# API Documentation
## Users / Credentials
### Login <a name="user-login"></a>

__Resource Name:__ /login  

Allows the user to send a username and password and provides them with an authentication token to utilize for all further communications with the server.  

__Methods Accepted:__ POST

__Arguments:__  
+ username: [string]  - The username of the system  
+ password: [string]  - The user's password  

__Return Value__  
+ status: [int] - The return code for our function, see [[API-Status-Codes]].
+ message: [string] - A message based on the return code.
+ token: [string]  - Provided by server to authenticate all future system activities.   

__Example Request__

```javascript
POST /api/login

{
  "username": "jdoe",
  "password": "P@ssw0rdExample",
}
```

__Example Return__  

```javascript
{  
  "status": 200,
  "message": "Login successful",
  "token": "29edk1930d0129d910d91029d81",
}  
```

### Logout <a name="user-logout"></a>
__Resource Name:__ /logout  

This function allows a user to deactivate their token and log out from the system.  

__Methods Accepted:__ GET  
__Arguments:__  

+ token: [string] -  User authentication token. 

__Return Value__  

+ status: [int] - The return code for our function, see [[API-Status-Codes]].
+ message: [string] - A message based on the return code.

__Example Request__

```javascript
GET /api/logout?token=3kd91209dlkjdflkj1209u
```

__Example Return__  

```javascript
    {  
      "status": 200,
      "message": "OK",
    }  
```

## Tools 
### List <a name="tool-list"></a>
__Resource Name:__   /tool/list

This will return a list of all tools configured within the system that could be used.

__Methods Accepted:__ GET  
__Arguments:__  

+ token: [string] -  User authentication token. 

__Return Value__  

+ status: [int] - The return code for our function, see [[API-Status-Codes]].
+ message: [string] - A message based on the return code.
+ tools: [array] - The returned value is a JSON array of the names of all available tools.

__Example Request__

```javascript
GET /api/tool/list?token=2lkj1325098ek12lg98231
```

__Example Return__  

```javascript
    }
      "status": 200,
      "message": "OK",
      "tools": [ 
        "Hashcat - Dictionary",
        "John - Brute",
      ]
    }
```

## Job

### List <a name="job-list"></a>
__Resource Name:__   /job/list

This will return a list of all jobs in the queue with some basic statistics about each job.

__Methods Accepted:__ GET  
__Arguments:__  

+ token: [string] -  User authentication token. 

__Return Value__  

+ status: [int] - The return code for our function, see [[API-Status-Codes]].
+ message: [string] - A message based on the return code.
+ jobs: [array] - The returned value is a JSON array for all of the jobs in the queue with each item containing the following:
  + jobid: [string] – ID of the Job
  + name: [string] – Name of the job
  + status: [string] - The status of the job (running, paused, stopped, none)
  + resourceid: [string]  –  Resource the job is running on
  + owner: [string] - The username of the creator of the job
  + starttime: [timestamp] – UNIX Timestamp for the start time of the Job
  + crackedhashes: [int] – Number of hashes that have been cracked. 
  + totalhashes: [int] - Number of hashes that were submitted
  + percentage: [int] – Percentage of job completion

__Example Request__

```javascript
GET /api/job/list?token=2lkj1325098ek12lg98231
```

__Example Return__  

```javascript
    }
      "status": 200,
      "message": "OK",
      "jobs": [ 
        {   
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
      ]
    }
```

### Form <a name="job-form"></a>
__Resource Name:__  /job/create/form

TODO

__Methods Accepted:__ POST  
__Arguments:__  

TODO 

__Return Value__  

TODO

__Example Request__

```javascript
```

__Example Return__  

```javascript
    {  
      "status": 200,
      "message": "OK",
    }  
```

### Create <a name="job-create"></a>
__Resource Name:__   /job/create

Create a Job to be added to the Queue.  Takes three static pieces of information, the user token, tool, and name.  The remaining item is a list of form information produced from the job/create/form function.

__Methods Accepted:__ POST  
__Arguments:__  
+ token: [string] -  User authentication token. 
+ toolid: [string] - ID of the tool to be used
+ name: [string] - Name used to track the job
+ params: [string] - JSON of parameters from new job form

__Return Value__  

+ status: [int] - The return code for our function, see [[API-Status-Codes]].
+ message: [string] - A message based on the return code.
+ jobid: [string] - The UUID of the job that was created.

__Example Request__

```javascript
```

__Example Return__  

```javascript
    {  
      "status": 200,
      "message": "OK",
      "jobid": "29d0109d2098d98109dk1lk35"
    }  
```

### Read <a name="job-read"></a>
__Resource Name:__  /job/read 

Get a detailed status on a specific job

__Methods Accepted:__ POST  
__Arguments:__  
+ token: [string] -  User authentication token. 
+ jobid: [string] – ID of the Job

__Return Value__  

+ status: [int] - The return code for our function, see [[API-Status-Codes]].
+ message: [string] - A message based on the return code.
TODO - should be ALL THE THINGS!

__Example Request__

```javascript
```

__Example Return__  

```javascript
    {  
      "status": 200,
      "message": "OK",
    }  
```

### Reorder <a name="job-reorder"></a>
__Resource Name:__  /job/reorder 

Take the listing of jobs within the queue and reorder the stack.

__Methods Accepted:__ POST
__Arguments:__  

+ token: [string] -  User authentication token. 
+ joborder: [array] - An array, in order, of job IDs based on their priority in the queue.

__Return Value__  

+ status: [int] - The return code for our function, see [[API-Status-Codes]].
+ message: [string] - A message based on the return code.

__Example Request__

```javascript
POST /api/job/reorder

{
  "token": "2ldljk120o89fgh31wlk12",
  "joborder": [
    "3kewlk31lkt3j13tklj13",
    "dklj2109ut319u21rlk21",
    "209cld1290dfglk2129d9",
    "z0312lkj2kmj12125bew3",
  ]
}
```

__Example Return__  

```javascript
    {  
      "status": 200,
      "message": "OK",
    }  
```

### Pause <a name="job-pause"></a>
__Resource Name:__  /job/pause 

Pause a currently running job.

__Methods Accepted:__ POST  
__Arguments:__  
+ token: [string] -  User authentication token. 
+ jobid: [string] – ID of the Job

__Return Value__  

+ status: [int] - The return code for our function, see [[API-Status-Codes]].
+ message: [string] - A message based on the return code.

__Example Request__

```javascript
POST /api/job/pause

{
  "token": "2ldljk120o89fgh31wlk12",
  "jobid": "3kewlk31lkt3j13tklj13",
}
```

__Example Return__  

```javascript
    {  
      "status": 200,
      "message": "OK",
    }  
```

### Delete<a name="job-delete"></a>
__Resource Name:__  /job/delete 

Delete a job from the queue.

__Methods Accepted:__ POST  
__Arguments:__  

+ token: [string] -  User authentication token. 
+ jobid: [string] – ID of the Job
 
__Return Value__  

+ status: [int] - The return code for our function, see [[API-Status-Codes]].
+ message: [string] - A message based on the return code.

__Example Request__

```javascript
POST /api/job/delete

{
  "token": "2ldljk120o89fgh31wlk12",
  "jobid": "3kewlk31lkt3j13tklj13",
}
```


__Example Return__  

```javascript
    {  
      "status": 200,
      "message": "OK",
    }  
```

## Resources

### List <a name="resource-list"></a>

__Resource Name:__  /resource/list 

Delete a job from the queue.

__Methods Accepted:__ GET  
__Arguments:__  

+ token: [string] -  User authentication token. 
 
__Return Value__  

+ status: [int] - The return code for our function, see [[API-Status-Codes]].
+ message: [string] - A message based on the return code.
+ resources: [array] - An array of resources that includes the following information:
  + resourceid: [string] - String ID of the resource
  + status: [string] - Current status of the resource (enabled, disabled, shutdown, etc.)
  + tools: [array] - An array of strings with the name of each tool on this resource

__Example Request__

```javascript
GET /resource/list?token=ld91209ugfelk212lkj2
```


__Example Return__  

```javascript
    {  
      "status": 200,
      "message": "OK",
      "resources": 
      [
       {
         "resourceid": "2390309g1kdlk12109ge1209u13",
         "status": "running",
         "tools": [
           "Hashcat - Dictionary", 
           "Hashcat - Brute Force",
           "John the Ripper - Brute",
         ],
       }
      ]
    }  
```

### Create <a name="resource-create"></a>
__Resource Name:__  /resource/create 

Connect a resource to the queue for use.  This works by providing the IP address of the resource that we should connect to, at which point the queue will then connect to the resource and add it to the queue. 

__Methods Accepted:__ POST  
__Arguments:__  

+ token: [string] -  User authentication token. 
+ key: [string] - Connection key configured on the resource.  Note: This is only used during intitial connection, not to secure the ongoing connection.
+ host: [string] - The IP address or hostname to connect to.

__Return Value__  

+ status: [int] - The return code for our function, see [[API-Status-Codes]].
+ message: [string] - A message based on the return code.

__Example Request__

```javascript
POST /api/resource/create

{
  "token":"dk239e09dk12lkjfge",
  "key":"supers3cretk3y",
  "host": "192.168.1.2",
}
```

__Example Return__  

```javascript
    {  
      "status": 200,
      "message": "OK",
    }  
```

### Read <a name="resource-read"></a>
__Resource Name:__  /resource/read 

Get all information about a resource.

__Methods Accepted:__ POST
__Arguments:__  

+ token: [string] -  User authentication token. 
+ resourceid: [string] – ID of the Job
 
__Return Value__  

+ status: [int] - The return code for our function, see [[API-Status-Codes]].
+ message: [string] - A message based on the return code.

__Example Request__

```javascript
POST /api/resource/read

{
  "token":"dk239e09dk12lkjfge",
  "resourceid":"32lkjd0912309g30190j",
}
```

__Example Return__  

```javascript
    {  
      "status": 200,
      "message": "OK",
      "hardware": [
        "gpu": [
          {
            "timestamp": "1424133520",
            "usage": "0.2"
          },
          {
            "timestamp": "1424144520",
            "usage": "0.3"
          },
        ],
        "cpu": [
          {
            "timestamp": "1424133520",
            "usage": "0.9"
          },
          {
            "timestamp": "1424144520",
            "usage": "0.72"
          },
        ],
      ],
      "tools": [
        "Hashcat - Brute",
        "Hashcat - Dictionary",
        "John - Brute",
      ]
      "status": "running",
    }  
```

### Pause <a name="resource-pause"></a>
__Resource Name:__  /resource/pause 

Pause all jobs on the resource

__Methods Accepted:__ POST  
__Arguments:__  

+ token: [string] -  User authentication token. 
+ resourceid: [string] – ID of the Job
 
__Return Value__  

+ status: [int] - The return code for our function, see [[API-Status-Codes]].
+ message: [string] - A message based on the return code.

__Example Request__

```javascript
POST /api/resource/pause

{
  "token":"dk239e09dk12lkjfge",
  "resourceid":"32lkjd0912309g30190j",
}
```


__Example Return__  

```javascript
    {  
      "status": 200,
      "message": "OK",
    }  
```

### Shutdown <a name="resource-shutdown"></a>
__Resource Name:__  /resource/shutdown 

Shutdown a resource, which will result in any jobs running on that resource being stopped.  The resource will remain configured.

__Methods Accepted:__ POST
__Arguments:__  

+ token: [string] -  User authentication token. 
+ resourceid: [string] – ID of the Job
 
__Return Value__  

+ status: [int] - The return code for our function, see [[API-Status-Codes]].
+ message: [string] - A message based on the return code.

__Example Request__

```javascript
POST /api/resource/shutdown

{
  "token":"dk239e09dk12lkjfge",
  "resourceid":"32lkjd0912309g30190j",
}
```

__Example Return__  

```javascript
    {  
      "status": 200,
      "message": "OK",
    }  
```

### Delete <a name="resource-delete"></a>
__Resource Name:__  /resource/delete 

Completely delete a resource from our system, stopping all jobs, deleting all data, and removing everything associated with it.

__Methods Accepted:__ POST  
__Arguments:__  

+ token: [string] -  User authentication token. 
+ resourceid: [string] – ID of the Job
 
__Return Value__  

+ status: [int] - The return code for our function, see [[API-Status-Codes]].
+ message: [string] - A message based on the return code.

__Example Request__

```javascript
POST /api/resource/delete

{
  "token":"dk239e09dk12lkjfge",
  "resourceid":"32lkjd0912309g30190j",
}

```

__Example Return__  

```javascript
    {  
      "status": 200,
      "message": "OK",
    }  
```

