**June 1 **

made a file called example_for_loop in the ITC-136 directory (tied to github)
made it executable by typing chmod +x example_for_loop
executed it by typing ./example_for_loo

**#!/bin/sh    **

**for user in $( cat /etc/passwd | awk -F ":" '{print }' ) ; do   **
**echo "There is a user called $user"    **
**done   **

comments 
iterates over a large range   
why ./ ?      to run in current directory
.. goes up one level  
. current directory  


if example  
many different tests can be in the if [test] statement in the code 
! - means NOT (within an if statement)    

 
if [ -d /home/andrew ]; then
echo "Cool, my user has a home"
fi






How to write scripts and upload to github
conditional loops  

Why do we script?   
repetitive commands made easier  
automate, speeds up the process   
don't want to automate everything of course  -  user specific tasks, privacy issues, security considerations, exposure to the internet
as far as security for scripts, restrict access, number of people, etc   

VIM cheat sheets,  
scripting  

how to upload to github  

conditionals  

2 kinds of scripts :  
1) take user input  
   example: ones that need username and password, user knows something that you don't, games (guess a number)   
2) do all work within the environment  
example:  the system status script we made in class, doesn't need any input  

**IF THEN LOOPS   **

if [ expression 1 ]  
then   
   Statement(s) to be executed if expression 1 is true   
elif [ expression 2 ]   
then   
   Statement(s) to be executed if expression 2 is true   
elif [ expression 3 ]   
then   
   Statement(s) to be executed if expression 3 is true  
else   
   Statement(s) to be executed if no expression is true   
fi
  

**FOR LOOPS  **  
#!/bin/bash
# Make a php copy of any html files
for value in $1/*.html
do
cp $value $1/$( basename -s .html $value ).php
done











   