**5/9/2017**

IP addresses have changed 
how could you still get to the machine?   
could use DNS    machine name    Domain Name Service  

Users - a review       adduser and useradd 
useradd - is the basic utility
adduser (is actually a script that adds a bunch of things by default)
do man adduser and man useradd to show the differences

create different kind of users 

add a generic user tom and a home directory 
useradd tom2 -m (will create a home directory)
  
vi etc/adduser.conf    

useradd / adduser /  Just 1 standalone desktop   

on a network,   
called LDAP ---> linux
Active Directory--> windows
LDAP - Lightweight Directory Access Protocol     if you want to add a user or group on a network - now a standard defined by internet engineering taskforce  -  every single service that the internet runs on is defined under an RFC.   request for comments 

users   
systems accounts - often have no login - 

why would we want to create a system account?   new mail system, automation (sys admin account), 
system accounts help keep the computer running    
system accounts, UID  100-500    
1000 and above:  user accounts  

user will be in groups -  all about permissions  
2 group management philosophies:   
Project -  people are in groups by things they are working on....users/staff/admin     
User - users should be able to control their own file space...so every user gets their own group, and they can specify which other users share files     



