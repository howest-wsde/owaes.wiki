# Cloning the project
To start developing you need to clone the project.<br>
Cloning the project can be done with HTTPS or SSH, SSH requires a public RSA key attached to your Github profile.<br>

Cloning with HTTPS: `git clone -b 0-work --single-branch https://github.com/owaes/owaes.git`<br>
Cloning with SSH: `git clone -b 0-work --single-branch git@github.com:owaes/owaes.git`<br>

If you want to clone with SSH you will need to generate a RSA key pair. The public key will be registered on your Github account and the private key will be used by your SSH agent. On [generating ssh keys](https://help.github.com/articles/generating-ssh-keys) you will find the instructions on how to generate SSH keys, add the public key on your profile, run the SSH agent and add the private key in the agent on every platform.

# Creating an experimental set-up
An experimental set-up is required if you want to work on the project. There are many solutions for having a web server, you can download a full [solution stack](https://en.wikipedia.org/wiki/Solution_stack). Or you can build a virtual machine and install the required packages for yourself.<br>

Download, execute and follow the wizard.<br>
XAMPP (Linux/Mac/Windows): [https://wwww.apachefriends.org/](https://www.apachefriends.org/)<br>

Installing on Linux: [http://www.wikihow.com/Install-XAMPP-on-Linux](http://www.wikihow.com/Install-XAMPP-on-Linux)<br>
Installing on Windows: [http://www.wikihow.com/Install-XAMPP-for-Windows](http://www.wikihow.com/Install-XAMPP-for-Windows)<br>
Installing on Mac: Open the DMG-Image and double click on the image to start the installation process.<br>

After installing and moving the repository in your web server, you will have to change the user rights of the following folders.<br>

`chmod 777 cache/` or `chmod u=rwx,g=rwx,o=rwx cache/`<br>
`chmod 777 -R upload/` or `chmod u=rwx,g=rwx,o=rwx -R upload/`<br>
`chmod 777 settings/` or `chmod u=rwx,g=rwx,o=rwx settings/`<br>

Alternatives are:<br>
USB webserver (Windows): [http://www.usbwebserver.net/](http://www.usbwebserver.net/)<br>
WAMP (Windows): [http://www.wampserver.com/](http://www.wampserver.com/)<br>
MAMP (Mac/Windows): [https://www.mamp.info/](https://www.mamp.info/)