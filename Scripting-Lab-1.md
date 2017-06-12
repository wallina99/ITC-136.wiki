Scripting Lab 1  
Create a script named 'stats', upload it to github along with its associated stats.desktop and icon files.   Also document the actions needed to create a functional icon on the Ubuntu virtual machine's desktop environment.  This includes making files that should be executable, and what locations the files need to be stored at to allow Ubuntu to use them.

Here are the github links to the 'stats' script, the 'stats.desktop' file, and the .png file (icon):   
* [stats](https://github.com/wallina99/ITC-136/blob/master/stats)   
* [stats.desktop](https://github.com/wallina99/ITC-136/blob/master/stats.desktop)  
* [stats_icon.png](https://github.com/wallina99/ITC-136/blob/master/stats_icon.png)   

**The Steps needed**    
Create the stats script using VIM.  Use the /usr/local/bin directory:    
sudo vim /usr/local/bin/stats 

Make this script executable:   
sudo chmod +x /usr/local/bin/stats   

Create a stats.desktop script and move it to the applications folder:  
sudo mv stats.desktop /usr/share/application   

The stats.desktop file must also be made executable: 
sudo chmod +x stats.desktop

A .png image is then found, and placed in the home/itc-136/Pictures directroy.  This does not need to be made executable

 
Here is what the output looks like when running the stats script from the terminal: 
  [Stats File On Ubuntu ] 
(https://github.com/wallina99/ITC-136/blob/master/stats_screenshot.PNG)   
Note, it is run by typing './stats'
 
 


