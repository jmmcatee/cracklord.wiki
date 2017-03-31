Within the Queue daemon several events have been configured allowing administrators to send notifications to other services or run scripts when certain activities occur.  The following events are currently available, with the hooks configured as part of the [Queue daemon configuration](https://github.com/jmmcatee/cracklord/wiki/Configuration-Files#queue-server-): 

* **Job Create** - Occurs whenever a job is created and added to the queue.  
* **Job Start** - Occurs whenever a job is assigned to a resource and starts running.
* **Job End** - Whenever a job finishes, no matter the status, this event will occur. 
* **Resource Connect** - Whenever a new resource is connected to the queue, from any resource manager, this event happens.
* **Queue Reorder** - In the event the queue is reordered, this event provides a listing of the new jobs, in order, to the hook.

## Web Hooks ##
For web hooks, information regarding the event is POSTed into the body of the URL registered in the configuration file as JSON.  The data provided for each hook changes, for example information for the job hooks is similar to the following: 

```
{

    "id":"00000000-0000-0000-0000-000000000000",
    "name":"Example Job",
    "status":"done",
    "owner":"user",
    "starttime":"0001-01-01T00:00:00Z",
    "crackedhashes":1,
    "totalhashes":12,
    "progress":100,
    "params":{

    },
    "toolid":"00000000-0000-0000-0000-000000000000",
    "performancetitle":"",
    "performancedata":{
        "1490971553":"0",
    },
    "outputtitles":null,
    "outputdata":null

}
```

Further information on the specific information that is sent can be found inside the Go structures used to serialize data to JSON [here](https://github.com/jmmcatee/cracklord/blob/master/common/queue/hook_structs.go).

## Script Hooks
These work similarly to the web hooks, providing the same types of data (see above), but instead of operating by sending data across the web, instead run a local script.  Information on the job, resource, or queue is provided in the `data` variable.  This variable is declared globally in the JavaScript engine before the script is executed.  [https://github.com/robertkrimen/otto] is used for processing and executing the JavaScript code, please visit the libraries documentation for what JavaScript functions are and are not available. 