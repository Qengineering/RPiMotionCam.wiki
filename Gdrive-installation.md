## Gdrive installation
Gdrive is a command-line tool for managing your Google Gdrive from the Raspberry Pi.<br/><br/>
:point_right: **If you use our image it's already installed.**<br/><br/>
However, if you want to install it on another RPi, here are the steps.<br/>
Start with the installation of Googles GO.<br/>
Find `go1.17.7.linux-armv6l.tar.gz` at the [download page](https://go.dev/dl/).<br/>
You have probably an armv8 (RPi Z2, 3 or 4), but the armv6 will work and is the only option here.<br/>
```
$ wget https://go.dev/dl/go1.17.7.linux-armv6l.tar.gz
$ sudo tar -C /usr/local -xzf go1.17.7.linux-armv6l.tar.gz
$ export PATH=$PATH:/usr/local/go/bin
# check the version
$ go version
# output go version go1.17.7 linux/arm
```
With GO working, you can install gdrive.
Because there is no Python wheel, we need to install it from the source. Hence the need for GO.<br/>
#### 32-bit OS
No extra environment variables are needed because the downloaded GO version targeted an armv6, which is always 32-bit.
```
$ go get github.com/prasmussen/gdrive
$ cd ~/go/bin
$ sudo cp ./gdrive /usr/local/bin
```
#### 64-bit OS
Additional environment variables are needed, if you're using a Buster or Bullseye 64-bit Raspberry Pi OS.<br/>
Otherwise, you get the following error: `gcc: error: unrecognized command line option '-marm';`
```
$ export GOARCH=arm64
$ export GOOS=linux
$ go get github.com/prasmussen/gdrive
$ cd ~/go/bin/linux_arm64
$ sudo cp ./gdrive /usr/local/bin
```
## Authorization key
The next step is getting the authorization key from Google. With the key in place, you can access your Gdrive.<br/>
The key is only valid for the current Raspberry Pi and is located at `/home/pi/.gdrive` <br/>
Note that everyone with access to this file has access to your Gdrive. Be careful.<br/><br/>
Give the command `$ gdrive about` and copy-paste the URL in your browser.<br/>
![output image]( https://qengineering.eu/images/Gdrive_About.webp )<br/><br/>
After logging into your Google account, you will be asked if you want to give your project access to the gdrive.<br/>
![output image]( https://qengineering.eu/images/GdriveAllow.jpg )<br/>
![output image]( https://qengineering.eu/images/GdriveCode.jpg )<br/>
Once allowed, you get a unique code that can be copy-pasted back to the terminal screen.<br/>
![output image]( https://qengineering.eu/images/Gdrive_Key.webp )<br/><br/>
Now your gdrive is up and running. You can test it with the `$ gdrive list` command.