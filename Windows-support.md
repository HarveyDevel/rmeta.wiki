This documentation is a work in progress.

rmeta is designed for Linux but can run on windows via WSL. Which makes it more complicated but... It is doable.

First you need to install WSL's default distribution Ubuntu. Open command prompt or powershell and run:  
`wsl --install`  
Accept any prompts and reboot your system when its finished.

After reboot Ubuntu WSL will launch if it does not, launch it from your start menu. You will need to give Ubuntu WSL a new username and password.

Update the Ubuntu WSL package index and update packages. Enter the password you just created when prompted.  
`sudo apt update`  
`sudo apt upgrade`  

Install the required dependencies for downloading and using rmeta.  
`sudo apt install git kid3-cli mkvtoolnix`

Download rmeta's repository.  
`git clone https://github.com/HarveyDevel/rmeta.git`

Change directory into the clone.  
`cd rmeta`  
Install the rmeta script:  
`sudo mv rmeta.sh /usr/bin/rmeta`  
Make sure it has execute permissions:  
`sudo chmod +x /usr/bin/rmeta`  

You now have rmeta installed and ready for use.

To access files outside of WSL you will need to navigate to the correct drive and location. Your drives should automatically appear within /mnt/ directory so if your files are in C:\myfiles\ in Windows then to get there from WSL you will run.  
`cd /mnt/c/myfiles`

Now when you run rmeta as normal:
`rmeta all`