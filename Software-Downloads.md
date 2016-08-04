##Software Downloads
Git  
  https://git-scm.com/downloads
  
VirtualBox  
  https://www.virtualbox.org/wiki/Downloads
  
Vagrant  
  https://www.vagrantup.com/downloads.html

MySQL Workbench (optional)
  https://dev.mysql.com/downloads/workbench/

Install Git, Vagrant, and VirtualBox.  

Load "git bash" application. Change directories to wherever you'd like to do your programming work. If you want to do it in your Documents directory, you might type this:
"cd c:\Users\whoever\Documents   

Then type the following to download some files into a new "webprogramming" directory:
git clone https://github.com/panique/vagrant-lamp-bootstrap.git webprogramming

change directories to the webprogramming:  
"cd webprogramming"  

Start vagrant:  
"vagrant up"  

SSH to VM:
"vagrant ssh"

Quit out of VM:  
Ctrl-D  

Shut down Vagrant  
"vagrant halt"  
  https://www.dev-metal.com/super-simple-vagrant-lamp-stack-bootstrap-installable-one-command/