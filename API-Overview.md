Terminology
- Queue Manager – The master controller / server for the entire environment.  Manages the queue and keeps everything running.
- Resource Client – Individual servers / systems running that control tools and resources for the Queue Manager. 
- Resource – A type of resource (cpu, gpu, etc.) that are organized by the Queue Manager into large pools to be used by jobs that need running on a specific type of system. 
- Tool – An external command or internal process that uses a specific type of resource, takes in a group of arguments and hashes, and attempts to crack these hashes. 
- Queue – The master queue that all jobs: running, paused, and stopped are kept in.  
- Job – An individual job within the queue that is passed to individual Resource Clients 
- Task List – The local queue on a Resource Client that is used to keep a list of jobs running for each Tool and Resource on the system. 
