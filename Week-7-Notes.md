**5/18/2017  **
continue with vi and vim so we can start writing scripts   

add extra commands as we wish to the cheat sheets

difference between vi and vim
vi is older - installed on all systems as a default and minimalist-installs its very useful

logging into virtual machine on the browser, just to use vi for a bit:  
[bellard virtual machine](https://bellard.org/jslinux/)
 implementation of busybox, small version of linux, runs in the memory camped in the browser.   
will put you in this directory:   
/var/root  
cd ~  goes to the same place, so this is the home directory   
hello.c   is a c program ...just prints 'hello world'   
vi hello.c   
type 'i' to type   (get out of command mode)   
delete is 'dd'   
shift 'u' is undo   
esc : w q    write and save  
tcc -o hello hello.c     defaults to a.out if you don't specify the file 'hello'  (this compiles hello.c and puts the result into a binary file called 'hello' that can be executed.    -o stands for output.
hello is green meaning it is binary and it can be run by  ./hello    ./ means run in the current directory   

most commands are very similar to vim

command mode notes    use some of this for the vi lab writeup:
how to get to command mode?   always in there initially, but if you go into insert mode, hit ESC to get back to command mode.   
: is the start of most things in command mode  
:wq for write in quit  
:123   to go to line 123  
:$  go to bottom of file  
:    go to top of   
dd to delete a line  
u  undo   
:split  filename to open an additional file  
ctrl w-w   to move between windows  
:hide  closes the window you a currently in  
/string     for searching    and press 'n' to get to next occurrence
    for search and replace  

modes:   
i for insert mode     lower right hand corner shows you the mode you are in     
ESC to get back out to command mode   

writing a exiting - expand a bit on these commands   
:wq!    :w    :wq    :q!  
! is the force, so it will 

the cheat sheet should be all of these basic commands plus a few others.   

search and replace      need to be in command mode...so first type ':'
: %s/8/eight/gc        % indicates global, s is for search, replaces all 8's with eight's, global, confirmation   

paste    is a mode   
:set paste      now if you go to insert mode, it will be insert (paste) mode 
allows you to paste and retain formatted, a very useful tool  
homework is to organize the information for the vim editor into a useful cheatsheet    
       
due on Monday -  5/22  -  submit as a photo or a pdf - should be visual - not just a github page with the commands    
fits on a page or less, be organized, needs to be an image, color is optional,    


intuitive for those familiar with scripting language sed should also be looked at  











 



**5/16/2017**

user administration commands 
homework is due tonight


var directory  
var/mail - mail accounts go here  
var/lock - 
var/log -  cat auth.log 

tty   pseudo terminals   
[tty and pty](https://unix.stackexchange.com/questions/21147/what-are-pseudo-terminals-pty-tty)

pty - direct terminal connection   

grep sudo auth.log   
[grep command examples](http://www.thegeekstuff.com/2009/03/15-practical-unix-grep-command-examples)

lastlog  


vim lab  
end goal is to make a vim cheatsheet of key commands that are commonly used.  
also open gedit to take notes, save to desktop on virtual machine.
make a nice cheat sheet

   


