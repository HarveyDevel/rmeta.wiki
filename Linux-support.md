#### Install dependencies for your distribution.  
[mkvtoolnix](https://mkvtoolnix.download)  
[kid3](https://kid3.kde.org)  
\+ git for cloning the repository

Debian/Ubuntu based distribution(s):  
`sudo apt install kid3-cli mkvtoolnix git`  

Solus:  
`sudo eopkg it kid3-cli mkvtoolnix git`  


#### Clone the rmeta repository:  
`git clone https://github.com/HarveyDevel/rmeta.git`  

#### Install rmeta:  
`cd rmeta`  
`sudo cp rmeta.sh /usr/bin/rmeta`  
Make sure the file has execute permissions:  
`sudo chmod +x /usr/bin/rmeta`  

#### Usage:  
Please note this script will modify the metadata for ALL files in the active directory.  

[command] [argument]  
For mkv files:  
`rmeta mkv`  

For mp4 files:  
`rmeta mp4`  

For both mkv and mp4 files:  
`rmeta all`  

You can append -r or --recursive to any `rmeta` command to modify files under each directory recursively:  
`rmeta all -r`