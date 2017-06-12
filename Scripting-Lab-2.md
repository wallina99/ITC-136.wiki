
As a group, we chose this script to work on as a team:  
**Where am I and what is going on?: Write a script that will print your (the user's) location, username, uid, sudo privileges, and a list of all processes the user is running**
  
**Group Roles:**    
Mark - Documentation  
Quanh and Andrew - coders and research  
James - repository control  
  

Here is the link to the latest script in github:    
[Scripting Lab 2](https://github.com/quanh206/ITC-136/blob/master/script_lab.sh)   

Here is a snapshot of the in-work script (script_lab) to see it more easily, followed by a description of the script structure:    

#!/bin/bash     

location=$( pwd )   
username=$USER            
userid=$( id -u $username )            
privileges=$( sudo -l | grep '(' )                 
processes=$( ps -aux | grep $username | grep /usr/bin )         
 
echo "You are currently at: $location"         
echo -e  "\nYour user name is: $username"           
echo -e  "\nYour UID is: $userid"           
echo -e "\nYour privileges are: $privileges"            
echo -e "\nProcesses currently running:"            
echo "$processes"       


**Variables**         
The first section of the script defines each of the variable used.        
* location - to get our location we used pwd (print working directory) and this writes the full pathname of the current working directory        
* username - to get our username we used $USER to retrieve the user name that is logged in        
* userid - we started with the id command with the -u option and the username we found above, this gives us only the UID and not all of the extra stuff           
* privileges - sudo -l so you can see all the privileges the user has, then piped to grep '(' to get the first opening parenthesis to limit the amount of information on the page        
* processes - ps -aux prints all processes owned by the user then we grep it to $username and grep it again to /usr/bin so we only see the processes that are running in /usr/bin for the $username       

**The Output**   
In each of these lines we echo how we want to format the information.    
To use the escape characters you need to use -e after echo     
 
