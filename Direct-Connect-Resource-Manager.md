This is the default resource manager and is used to connect to resource servers without any automation or creation, just simple communications.  

## Configuration File
At this time, there is no required configuration; however, a listing of hosts to connect to on Queue daemon startup can be provided.

### Hosts

The hosts section of the configuration should be a listing of hosts with the format `address=name` for each.  The queue will then attempt to connect to each and will log an error in the event it is unable to connect, but will continue to allow the Queue to boot and startup.  It's also important to note, Resources can still be added through the GUI at a later time, but the configuration file can be used to load well known resources on startup. 

```
[Hosts]
localhost=Local Resource
gpucracker1=Example GPU Cracker 1
```