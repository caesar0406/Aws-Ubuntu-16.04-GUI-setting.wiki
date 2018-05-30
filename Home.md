Welcome to the Aws-Ubuntu-16.04-GUI-setting wiki!

Since AWS provide the convenient service for us to use and for one year free in some condition, I think that is a good time
to practice ubuntu with linux system.

Here is my experience to show you how to set the ubuntu GUI desktop:

First, if you has the instance for ubuntu EC2, connect it right now.

After connect to your own ubuntu server, your terminal will show the text like "ubuntu@ip-xxx-xxx-xxx-xxx:~$".
This means that you can type your command to control service.
Now, type following command to setup!
 
```## sudo useradd -m awsgui                                                       #add user awsgui```

`sudo passwd awsgui                                                           #add password for awsgui`

`sudo usermod -aG admin awsgui                                                #set user group to admin`

`sudo vim /etc/ssh/sshd_config                                                #edit line "PasswordAuthentication" to yes   #set user the auth type`

`sudo /etc/init.d/ssh restart   `

                                            #install the related GUI setting package                                    


`sudo apt-get update`

`sudo apt-get install ubuntu-desktop`

`sudo apt-get install vnc4server                                              #for vnc connect`

`su - awsgui                                                                  #launch awsgui`

`vncserver                                                                    #launch vncserver`

`vim ~/.vnc/xstartup                                                          #edit the start up setting with following content`


***


***


**#!/bin/sh**


**export XKL_XMODMAP_DISABLE=1**

**unset SESSION_MANAGER**

**unset DBUS_SESSION_BUS_ADDRESS**



**[ -x /etc/vnc/xstartup ] && exec /etc/vnc/xstartup**

**[ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources**

**xsetroot -solid grey**

**vncconfig -iconic &**


**gnome-panel &**

**gnome-settings-daemon &**

**metacity &**

**nautilus &**

**gnome-terminal &**


***

***


// then **:wq** to save file



***

***

After all, use 

`sudo reboot`

to reboot your server and then connect it again.
Type 

`vncserver`

to launch the vnc server.
Now, you can connect your server with vncclient with the IP address provided from AWS.

The screen should like:
![Screen](https://ibb.co/e9aEsd)

However, if your screen shows all grey, don't worry.
Add following command:

`apt-get install gnome-panel gnome-settings-daemon metacity nautilus gnome-terminal`


This command line will install the necessary package for desktop.
Reboot your machine and launch vncserver again.
The vnc client should show you the xwindow correctly.


also use this link
https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-vnc-on-ubuntu-16-04

