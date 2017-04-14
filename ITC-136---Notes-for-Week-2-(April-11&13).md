**4/13/2017**   

**desktop environments for linux**   

windows management system
X-Windows - Linux
   different environments   3 most popular: 
[https://renewablepcs.wordpress.com/about-linux/kde-gnome-or-xfce/](desktop environments)
The most popular desktop environments in Linux are GNOME, Unity, Cinnamon, MATE, KDE, Xfce, and LXDE
also one called ratpoison - no mouse

within ubuntu:   search (upper left ico), and look for 'terminal', and select it  
type:
sudo su   
pwd - it may ask for this and nothing will be visible    
whoami    
apt-get install update   
to install: apt-get install kde-baseapps  
apt-get install kubuntu-desktop   

an error occurs with the install, so do this to repair it (posted on canvas):
nevermind...not working, so removing kubuntu-desktop  - troubleshooting in action
 
apt-get remove kubuntu-desktop (do later)

to configure displays and appearance - use GUI system settings

next tuesday will install KDE

apt# search pdf  - find all packages with 'pdf' in them


Homework: skim ch 2, read ch 3
do review questions for ch 3


 


**4/11/2017**

**purpose of an OS**

HW - motherboard, ram, etc...peripherals, monitor keyboard   
OS  - allows apps to interact with h/w - using drivers, system calls, libraries, custom calls.
    kernel is part of it - moves things around - assign cpu time, memory allocation, controls what things are processes,
    and controls additional resources (network cnx for example), delegates resources.   prime target for attack
    micro kernels vs monolithic kernels - micro kernels farm out ....monolithic does it all.   unix is monolithic but uses a modular system - can keep system small and streamlined.  server can be tailored.    
Applications  
User Interface

**History of Unix, Linux, and BSD**   
Unix - Bell Labs - collaborated with Berkley   
BSD - source code diff than unix, but works same way         BSD kernel is diff than Linux kernel - 1993
Net BSD, Open BSD - security centerred,   BSD Jails - containers  Chrooting - isolating a process     precurses to full-virtual machines.  cant affect other processes.        
Linux - 1991 - derived from Minix (run on small desktops)   Minix was a version of Unix    Stalman    GNU  open-source   

**What types of Linux are there?**   
What flavor are we using?  Ubuntu - fairly new, made for desktops, more user friendly.  comes from Debian - militantly free tech support, owned by Kanada?    
Red Hat - gives tech support for a cost - licensed, CentOS is a free version, scientific community, Fedora 
 
Ubuntu and Fedora are very similar -   Wouldn't use for server - use Debian, RedHat, or CentOS
   
SuSE - mainly used in Europe, similar to RedHaT,  OpenSuSE   

 Android runs linux.   OSX uses BSD     

Windows and Cononicle partnered -  Ubuntu   
Bash, GNU available on windows -    
Sygwintools

**Package Management**
1. zipper(SuSE, Open SuSE),     RPM
1. apt-get (Debian, Ubuntu),    DEB
1. yum (redhat,Fedora,CentOS),  RPM     
install __________

**Embedded Systems**
android, ios, cameras, routers, printers, TVs, refrigerators

properly configured linux server is more secure than a windows configured one
to make something secure you need to patch and update, can't always do that with some embedded systems

Busybox Botnet Mirai
[article](https://blog.radware.com/security/2016/10/busybox-botnet-mirai/)



 


