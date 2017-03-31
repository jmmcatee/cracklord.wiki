For both the queue server and resource server, as well as all of the tools loaded by the resource servers, individual configuration files must be created to provide the appropriate details to the daemon.  Detailed information for the queue server and resource server can be found here, for additional details on tool configuration please see the individual tool pages within the wiki. 

In general, all configuration files follow a standardized convention similar to the following:  
```
[Section]  
Setting=Value  
```
There may be multiple sections within an individual configuration file or there may only be one, but the format will remain the same for each.  There will typically be many settings within each section.  

# Queue Server <a name="queue"></a>
The queue server configuration contains information used to manage all of the resources connected.  Additional information on each section is available below. 

## General <a name="queue-general"></a>
The general section includes basic information for the queue server, at this time mostly just how logging will work and at what level.  The following settings are available in the general section for the queue server: 
* **WebRoot** - The path to where the web server should look for files to serve to the user.  By default, this should contain the web GUI included here on GitHub, but could include anything you would like served to the end user.
* **CACertFile** - The full path to the public key of the CA used to sign queue and resource files. If using the install packages (deb), a CA, cert, and key were created automatically and has been set in the default config file. 
* **CertFile** - The full path to the public certificate that has been configured to the queue. 
* **KeyFile** - The full path to the private key for the queue
* **BindIP** - The IP address where the queue server should listen for web and API connections.  Defaults to 0.0.0.0
* **BindPort** - The port where the queue server should listen for web and API requests.  Defalts to 443
* **LogFile** - This can be either a full path to a file where logging information will be written.  If nothing is provided, logs will still be written to the console (stdout) 
* **LogLevel** - Should be one of Debug, Info, Warn, Error, Fatal, or Panic.  Will define what level of messages are printed to the log file. 
* **StateFile** - Full path to a file that will be used to store data in the event the queue server fails or quits.  Note: This may contain sensitive data so secure it properly!  If not set, no state file will be maintained.
* **UpdateTime** - The amount of time between each queue update.  Lower will use more resources, but provide more updated information. If not set, this will default to 30 seconds between updates.
* **ResourceTimeout** - In the event we are not able to connect to a resource, how long should we wait until we time out and call it disconnected.  If not set, this will default to 5 seconds.

## Authentication <a name="queue-auth"></a>
Authentication can be one of two types, INI or ActiveDirectory.  INI authentication will utilize accounts defined within the configuration file while ActiveDirectory will attempt to use LDAP authentication against a Microsoft Active Directory domain. The type of authentication is specified by the "type" setting in the file.  For information on each type of configuration see below. 

### INI - Local Users
INI based authentication uses three local accounts that are setup for the varying access levels of the server.  There are six possible settings, two for each access level that create a username and password. 

_Note: These credentials are stored in plain-text on the file system, appropriate security measures should be taken. _
```
[Authentication] 
type=INI  
adminuser=admin 
adminpass=admin 
standarduser=user 
standardpass=user 
readonlyuser=read 
readonlypass=read 
```

### Active Directory
When type is set to ActiveDirectory, this authentication type will then be used.  There are four settings for this authentication type: 
* **realm** - The fully qualified DNS name of the Active Directory domain
* **ReadOnlyGroup** - The AD group that will be given read only access to view results. 
* **StandardGroup** - The AD group that will be given access to start jobs and view results.
* **AdminGroup** - The AD group that will also be able to manage resources. 

```
[Authentication]
type=ActiveDirectory
realm=example.domain.com
ReadOnlyGroup="Domain Users"
StandardGroup="Cracking Users"
AdminGroup="Domain Admins"
```

## Resource Managers
The queue server uses resource managers to manage the connections between queue and resources.  By default, the direct connect manager is always enabled.  Check the other configuration files for directives specific to those managers.  This is in the format of <MANAGER NAME>=<CONFIG FILE LOCATION". 

# Resource Server <a name="resource"></a>
The resource server configuration contains basic information to allow the queue server to connect.  Configuration files for each of the tools will also be contained on each individual resource server; however, they may be contained in separate files depending on how the tools are written.  Individual documentation on each of those can be found with the tool information.  

## Resource
There are two settings on in the resource section: 
* **CACertFile** - The full path to the public key of the CA used to sign queue and resource files. If using the install packages (deb), a CA, cert, and key were created automatically and has been set in the default config file. 
* **CertFile** - The full path to the public certificate that has been configured to the queue. 
* **KeyFile** - The full path to the private key for the queue
* **BindIP** - The IP address where the queue server should listen for web and API connections.  Defaults to 0.0.0.0.
* **BindPort** - The port where the queue server should listen for web and API requests.  Defalts to 9443.
* **LogFile** - This can be either a full path to a file where logging information will be written. If nothing is provided, logs will still be written to the console (stdout)
* **LogLevel** - Should be one of Debug, Info, Warn, Error, Fatal, or Panic.  Will define what level of messages are printed to the log file.  

## Plugins
This configuration section includes a listing of all plugins and the file used to hold the local configuration of that plugin.  This is in the format of <PLUGIN NAME>=<PLUGIN CONFIG FILE LOCATION". For example, if the hashcatdict plugin configuration is in the same directory as the resourceserver.ini then you would use a line similar to hashcatdict=./hashcatdict.ini.  

## Hooks
The queue server has the ability to post data to web hooks that are configured in the Queue daemon configuration file.  Additional information on the hooks themselves can be found [here](Hook-Configurations).  The hooks themselves fall under a broad section, with each hook falling under a sub-heading for each look. 

*Note: Some of the hooks may send sensitive information, including hashes and cracked passwords.  Only configure targets that you trust*

The following values are used to configure hooks overall: 
* **scripttimeout** - After the specific number of seconds, any local JavaScript hooks will be stopped to limit system resource utilization.

Each individual hook is configured under a sub-heading that includes either a URL or local JavaScript file that will be executed upon that hook.  Each hook can then be enabled or disabled using a boolean value after each item, as an example see below.  
```
[Hooks.JobEnd]
http://example.com/job/done=true
/etc/cracklord/hooks/jobend.js=true

[Hooks.JobCreate]
http://example.com/job/create=true

[Hooks.JobStart]
http://example.com/job/start=true

[Hooks.ResourceConnect]
http://example.com/resource/create=true

[Hooks.QueueReorder]
http://example.com/queue/change=true
```