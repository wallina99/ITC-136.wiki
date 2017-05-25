**5/25/2017**

Final  
completely practical   
hyper-v machine, set of steps of things to do, can use your notes, google, the book, etc  
final on thursday of week 10 - have a few days to do it, but is done in class  

certifications  
work with servers vs work with desktops  
server work is more competitive, pays more, andyou have more control, vs desktop work which is more barely-managed chaos.   
linux+ redhat cert - 

two remaining topics:   
log files  
file system architecture  



do more scripting today   
add colors, create an icon on your desktop   

sudo vim /usr/local/bin/stats   

http://misc.flogisoft.com/bash/tip_colors_and_formatting  
http://wiki.bash-hackers.org/scripting/style   
https://help.ubuntu.com/community/UnityLaunchersAndDesktopFiles

Used the first link above to get code for colors.  and created a script called colors by copying the 256 colors code, then made it executable by:  sudo chmod +x /usr/local/bin/colors, and ran it.   
then could add commands to the 'stats' script as shown below to add color to the output.   
  
Here is a screenshot of the script 'stats' that was created and what it outputs:  

![stats_snapshot](https://github.com/wallina99/ITC-136/blob/master/stats_screenshot.PNG)

The 2nd link above goes into how to make your script code more readable  
in general - want everything alighned to the left.   get rid of space, and add descriptive text in comments 

on to the 3rd link.   launching things from the desktop  
vim stats.desktop   and add the code from this website   
moved it to usr/share/applications
icon is now 


**5/23/2017**  
Scripting
usually in bsh    
echo $shell will tell you what   
df -h   shows you how much space you have  
du   
sudo du  
diskused=$( df -h |grep "/dev/sda1" | awk '{print $5}') 
to make diskused available elsewhere, export it  
export diskused 
env | less  
bottom of this shows PATH.  in order for a program to be executable, it must be in your path   


**writing a script  **
sudo vim /usr/local/bin/andrew  

#! bin/bash  - tells what language to use  
echo "This is /usr/local/bin/andrew"  
esc, :wq 

can then execute this file by:   
bash andrew  
or do sudo chmod +x  /usr/local/bin/andrew    to make it excecutable, and can just type andrew  
create the same andrew file in /usr/local/games directory.   and also make it executable    

now typing 'andrew' will only run the file in the /usr/local/bin directory.    

echo $PATH  
can change the path and it will run the other one  
[PATH](http://www.linfo.org/path_env_var.html)  
do this command:    
PATH=......use the string you get in the echo command, and swap the order of the /usr/local/bin and /usr/local/games occurrences...this will reset that PATH search order, and it will execute the file in the games directory first.     NOTE: don't add any space between PATH and the '=' sign, or it won't work.    

Writing a useful utility   

free -m   
me and swap both shown  
free -h shows it better  
free -mh | grep Mem: | awk '{print $7}'  
memfree=$(free -mh | grep Mem: | awk '{print $7}')   
echo $memfree   
  
users=$who

netstat | grep tcp  

connections=$(netstat | grep tcp)
echo $connections    

now can import these new commands into a script call stats   

sudo vim /user/local/bin/stats  
add the definitions above and make it executable 
sudo chmod +x /user/local/bin/stats   

review  

redirect the output of a command to a file, use >>  
can append or overwrite the file name 

environmental variable -  UPPERCASE variable set by the system   
how see current environmental variables:   env command



 