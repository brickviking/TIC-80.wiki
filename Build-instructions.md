# Please see the README instead.

This page is in the process of being removed in favor of the project's README.

# https://github.com/nesbox/TIC-80#build-instructions



## Linux


### Raspberry Pi (Retropie)
Exit to shell by press F4 and upgrade the system:

```
sudo apt-get update
sudo apt-get dist-upgrade
```

Add jessie-backports repo to /etc/apt/sources.list:  
`deb http://ftp.debian.org/debian jessie-backports main`  

Install required public keys:
```
gpg --keyserver pgpkeys.mit.edu --recv-key  8B48AD6246925553      
gpg -a --export 8B48AD6246925553 | sudo apt-key add -
gpg --keyserver pgpkeys.mit.edu --recv-key 7638D0442B90D010
gpg -a --export 7638D0442B90D010 | sudo apt-key add -
```

then run `apt-get update`

Install needed soft:  
`sudo apt-get install git build-essential libgtk-3-dev libsdl2-dev zlib1g-dev`  

Install liblua5.3-dev from jessie-backports:  
`sudo apt-get install -t jessie-backports liblua5.3-dev` 
 
Get fresh TIC-80 and compile  
```
sudo apt-get install git 
git clone --recursive https://github.com/nesbox/TIC-80
cd TIC-80/build
cmake ..
make
```

If you are using a normal Raspberry Pi image (not Retropie) you may not
have OpenGL drivers enabled. Run `sudo raspi-config`, then select 7
for "Advanced Options", followed by 6 for "GL Drivers", and enable "GL
(Fake KMS) Desktop Driver". After changing this setting it needs to reboot.

run it: `bin/tic`  
Enjoy!  

