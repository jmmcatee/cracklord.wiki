For both the queue server and resource server, as well as all of the tools loaded by the resource servers, individual configuration files must be created to provide the appropriate details to the daemon.  Detailed information for the queue server and resource server can be found here, for additional details on tool configuration please see the individual tool pages within the wiki. 

In general, all configuration files follow a standardized convention similar to the following:  
```
[Section]  
Setting=Value  
```
There may be multiple sections within an individual configuration file or there may only be one, but the format will remain the same for each.  There will typically be many settings within each section.  

# Queue Server <a name="queue"></a>
The queue server configuration contains information used to manage all of the resources connected.  Additional information on each section is available below.  The following is a default configuration file for the queue server which can be used.  This file, by default, is named queueserver.ini and should be in the same directory as the server binary file.  A command line argument can be used to select a different INI file. 

```
[General]
LogFile=./queueserver.log
LogLevel=Info

[Authentication] 
type=INI 
adminuser=admin 
adminpass=admin 
standarduser=user 
standardpass=user 
readonlyuser=read 
readonlypass=read 
```
## General <a name="queue-general"></a>
The general section includes basic information for the queue server, at this time mostly just how logging will work and at what level.  The following settings are available in the general section for the queue server: 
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

# Resource Server <a name="resource"></a>
The resource server configuration contains basic information to allow the queue server to connect.  Configuration files for each of the tools will also be contained on each individual resource server; however, they may be contained in separate files depending on how the tools are written.  Individual documentation on each of those can be found with the tool information.  This file, by default, is named resourceserver.ini and should be in the same directory as the server binary file.  A command line argument can be used to select a different INI file. The following is a basic INI file: 

```
[General]
AuthToken=6b36b22506f630a066032796c90d6ac6c355b09daacaa62a2e9f58ca877d474d 
LogFile=./resourceserver.log
LogLevel=Info

[Plugins]
hashcatdict=./hashcatdict.ini
```
_Note: You should change the AuthToken to something else that is secure and only yours!_

## Resource
There are two settings on in the resource section: 
* **AuthToken** - A string that will be used to verify the queue should be allowed to connect to the queue.  This string is not used to encrypt communication between the resource and server (TLS is used for that), but it is used to validate the initial connection and will be requested by the GUI or API to connect to the resource. 
* **LogFile** - This can be either a full path to a file where logging information will be written. If nothing is provided, logs will still be written to the console (stdout)
* **LogLevel** - Should be one of Debug, Info, Warn, Error, Fatal, or Panic.  Will define what level of messages are printed to the log file.  

## Plugins
This configuration section includes a listing of all plugins and the file used to hold the local configuration of that plugin.  This is in the format of <PLUGIN NAME>=<PLUGIN CONFIG FILE LOCATION". For example, if the hashcatdict plugin configuration is in the same directory as the resourceserver.ini then you would use a line similar to hashcatdict=./hashcatdict.ini.  