**5/4/2017**
Ch 13   Users and Groups

github lab - send a  link to new repository that was created in tutorial

create 3 different users - and log into other computers.    and document the process.

sudo su
visudo  - check into syntax on how to set priveledges for each user added   
[How to use Visudo](https://maeks84.wordpress.com/2008/05/29/how-to-use-visudo/)


etc/shadow   
[Info on password command](http://www.tldp.org/LDP/lame/LAME/linux-admin-made-easy/shadow-file-formats.html)   

man -k passwd     gives format of command
man -k is useful 

--------------------

sudo adduser 'username'

 to find out IP address:   
sudo ifconfig

to connect to another 
cortana - Putty

logged in 3 other computers:
172.31.83.139    quanh/12345       success
172.31.83.151     user1/ubuntu      success 
172.31.83.125    test1/password1     could not connect   

pkexec visudo 

if you can't log into someone but can ping them:
cd /etc/ssh
vim sshd_config    edit line 52


**5/2/2017**

Updating Github assignment - Do Hello World - create new repository   

# Github

**Version Control** - one major function of github
let's you see WHAT changed
every file in github has a history 
allows you to find errors and small changes 
allows you to automate approvals
create a branch - when ready - create a poll request -  
write scripts do automate tasks ....such as add user

**facilitates communication** - another function of github   

[GitHub tutorial](https://guides.github.com/activities/hello-world/)


configure ssh server
nic-instruction edited this page 12 seconds ago · 1 revision
 Pages 3
Home
configure ssh server
Ubuntu Install
Clone this wiki locally


https://github.com/nic-instruction/ITC-136.wiki.git
 Clone in Desktop
apt-get install vim
apt-get install openssh-server
ls -ltra
vim sshd_config 
  cp sshd_config sshd_config.orig
**cd /etc/ssh**    needed to add this step
  vim sshd_config
   pwd
   ls -l
 
  diff sshd_config sshd_config.orig

  ls -ltra

shift colon wq


ifconfig | less     tells you what your IP address you have:
insert snippet


on windows, use Putty, and input the IP address above, and username and PW of the virtual machine

to add a user, get in root directory:
adduser  username and password.   others can log in   


start a service:  system CTL start name-of-service
status of a service:  system CTL status name-of-service
how to configure a service:  go to config file for that service - in etc folder - then restart







