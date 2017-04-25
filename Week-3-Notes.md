# 4/18 Notes

Review of Homework followed by lecture on Copyright
questions on github, wiki - markdown,  html can be used as well

Homework for Ch 3 (Ch 2 in my book)   Linux Principles and Philosophy

Where did Linux come from....history, freeware and opensource discussion.
freeware vs opensource:  freeware is somewhat a marketing strategy, whereas opensource is developed and usually there is a price on the honor system.   
non-disclosure agreements 
why copyright and licensing are linked

human-readable
[GPL](https://tldrlegal.com/license/gnu-general-public-license-v3-(gpl-3)
Quick Summary
You may copy, distribute and modify the software as long as you track changes/dates in source files. Any modifications to or software including (via compiler) GPL-licensed code must also be made available under the GPL along with build & install instructions.

Intellectual Property

Creative Commons - allows to share images - example: kittens on skateboards
[creative commons](https://creativecommons.org/)

[Make A license](https://choosealicense.com/)
what type of product
created a LICENSE.txt from from the MIT type of license.

[License](https://github.com/wallina99/ITC-136/blob/master/LICENSE.txt)

Tesla Company - build electric cars
startup vs collaboration cultures (silicon valley vs seattle)
switched to open source on all patents

[patents belong to you](https://www.tesla.com/blog/all-our-patent-are-belong-you)

Planning for next class:
file system
how to control processes
how to tell what's going on with the computer
SSH


# 4/20 Notes



### Linux Command Line
* ps - running processes
* ps aux - all running system process 
* ps aux | more - displays PID info and usage for % for all process
    * VSZ - Virtual Size in kilobytes
    * TTY - what console it's being displayed on
    * RSS - real memory size
* | allows  you too tie multiple utilities together
* cron - scheduled tasks running things constantly in the background type stuff
* | grep(space)\<search term\>
* kill \<pid\>
* top - displays resources used by a program
    * swap displays ram memory that is being used by hard drive
* lsof - list of open files - root is suggested for this taks.
* man(space)\<command\> - brings up the manual page of a command
* lsof | less > more - less gives you search options with / and better navigation
* pstree | less - displays the operations tree 
* To open a file:
   * locate it's bin file e.g. whereis libreoffice
   * /usr/bin/libreoffice& - the ampersand allows terminal use once the file is executed

### Permissions

* Read, Write, Execute d rwx rwx rwx directory, owner, group, everyone.
* Chmod (new permissions) to change file permission find the right number




