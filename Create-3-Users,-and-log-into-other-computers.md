5/4/2017 - class excercise - create 3 users for other classmates to connect to, and connect to 3 of theirs

# Create 3 accounts on my virtual machine

First configure your desktop so that others can connect via SSH:   
* sudo su  
* cd etc/ssh     go to the etc/ssh directory 
* apt-get install openssh-server  - make sure the proper file is installed   
* cp sshd_config to sshd_config.orig (just to make a back up in case something goes wrong)   
* vim sshd_config    and edit line 52 - (take out comment)      
* systemctl restart sshd    -  restart the ssh service:


My IP address: 172.31.83.102,    
found by typing in:   sudo ifconfig 

![IP](https://github.com/wallina99/ITC-136/blob/master/IP.PNG)   

Added 3 users:   
sudo adduser user1  
sudo adduser user2   
sudo adduser user3    
        
password: password (for all 3 new users created).     These 3 accounts were given to 3 fellow students.   

----------------------
# Log Into 3 Other Machines

To connect to another classmate's computer:     
In Cortana (Windows Search utility) - search for Putty, and run it.   
Type in the IP address of a machine you want to log into, and select 'Open'.     
 
![putty](https://github.com/wallina99/ITC-136/blob/master/putty.PNG)

Type the username when 'login as:" is displayed.    

Type the password when prompted.   

You are now connected to another classmate's machine!     
Exit from the machine and try another by repeating the above steps.   

 
I logged in 3 other computers:    
172.31.83.139    quanh/12345       success   
172.31.83.151    user1/ubuntu      success   
172.31.83.184    user5/password    success      

![Connect to Quanh's computer](https://github.com/wallina99/ITC-136/blob/master/quanh_connect.PNG)    ![Connect to Phillip's computer](https://github.com/wallina99/ITC-136/blob/master/philip_connect.PNG)   ![last one](https://github.com/wallina99/ITC-136/blob/master/onemore.PNG)








