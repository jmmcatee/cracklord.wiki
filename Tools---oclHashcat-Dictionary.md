# Overview
## Input
The following inputs are requested on the input form when a user starts a new job: 
* **Algorithm** - The algorithm that hashcat will use to calculate potential hashes.  We attempt to keep up to date with all algorithms supported by hashcat, For additional information on the algorithms, see [here](http://hashcat.net/oclhashcat/)
* **Dictionary** - The dictionary of words or strings to use.  You'll need to bring your own, but once configured they will always be available.  Within the configuration file, dictionaries are listed with their locations. 
* **Ruleset** - The rulesets used to alter the words in the dictionary for various guesses.  This is configured similar to dictionaries, see below for more information.  
* **Hashes** - The actual hashes that will be cracked.  Be aware that the format is what hashcat would expect within an input file. 

## Output
The following columns are retained and output within the results: 
* **Plaintext** - The cracked version of the hash
* **Cryptotext** - The original cryptotext

# Configuration
The hashcatdict configuration has three sections, it looks at general configuration items, dictionaries to be used, and ruleset files to be used.  Here's an example configuration, please note that this will need to be modified heavily to your environment:
```
[Basic]
binPath=/home/hashcat-user/oclHashcat/oclHashcat64.bin
workingdir=./data
arguments=

[Dictionaries]
dictionary1=./dicts/dictionary1.txt

[Rules]
rule1=./rules/rule1.txt
```
## Basic
The general section includes basic information for the plugin and includes where hashcat is installed, where working crack data should be stored,  etc.  The following settings are available in the basic section for hashcatdict: 
* **binPath** - The full path to the oclHashcat binary.  
* **workingdir** - Hashcatdir creates a temporary directory (by job UUID) for all jobs to hold the state files, hashcat temporary files, input, and output files.  This is the directory where those should be stored.  This must be readable and writeable for the user running the resourceserver. 
* **arguments** - This will be added directly to the command line used to run hashcat itself.  For example, if you had 4 GPUs and only wanted to use the first two devices, you could use `--gpu-devices=1,2` which would be added to all hashcat commands run. 

## Dictionaries
This section is a listing of all dictionary files that should be available for end users, one per line.  Each line should be the name presented to the end user and then the full path to the dictionary file itself.  For example, if you had two dictionaries (crackstation and bigdict) and they were both installed in the directory /mnt/dicts/ then your configuration might look similar to the following: 
```
[Dictionaries]
Crackstation=/mnt/dicts/crackstation.txt
Bigdict=/mnt/dicts/bigdict.txt
```

## Ruleset Files
Similar to the dictionaries, this is the listing of rule files that will be presented to the end user when they create a new job.  This uses a similar format to the dictionary section.  For example, if you had two rule files (d3ad0ne.rule and T0XIC.rule) you would use a configuration similar to the following: 
```
[Rules]
d3ad0ne=/mnt/rules/d3ad0ne.rule
T0XlC=T0XIC.rule
```

## Notes

