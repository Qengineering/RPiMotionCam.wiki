## Gdrive installation
Gdrive is a command-line tool for managing your Google Gdrive from the Raspberry Pi.<br/><br/>
:point_right: **If you use our image it's already installed.**<br/><br/>
Gdrive is a command-line tool for managing your Google Gdrive from the Raspberry Pi.<br/>
It is already installed. Please continue with the [Google authorization](https://github.com/Qengineering/YoloCam/wiki/Gdrive-installation/#authorization-key).<br/><br/>
If you want to install Gdrive on another RPi, follow the steps below.<br/>
Start with the installation of Rust.<br/>
```
$ curl https://sh.rustup.rs -sSf | sh
```
Select the default option 1 and once completed, check the installation.
```
$ rustc --version
$ cargo --version
```
The next step is building gdrive.<br>
Start by checking the size of swap memory (`$ free -m`). It needs to be 2 GByte or more.<br>
If required, enlarge the space by the the following commands.
```
$ sudo nano /etc/dphys-swapfile
# set CONF_SWAPSIZE=2048 
# save with <Ctrl><X>, <Y>, <Enter>
```
Now, with sufficient memory available, build the gdrive executable.
```
$ git clone https://github.com/glotlabs/gdrive.git
$ cd ~/gdrive
$ cargo build --release
$ sudo cp ./target/release/gdrive /usr/local/bin
```
## Authorization key
The next step is getting the authorization key from Google. With the key in place, you can access your Gdrive.<br/>
The key is only valid for the current Raspberry Pi and will be stored at `/home/pi/.config/gdrive3` <br/>
![output image]( https://qengineering.eu/github/GoogleConfig3.webp )<br/>
Note that everyone with access to this file has access to your Gdrive. Be careful.<br/><br/>
:point_right:The whole procedure involves **many** steps. Follow the guide carefully.<br><br>
### 1 Create a Google account.<br>
Of course, you need a Google account to access Google Drive.<br>
It is best to create a new account. You don't want your personal information exposed as the access keys are not that well protected in the Raspberry Pi.<br>
You must activate your account with the so-called 2-step verification, otherwise, Google will not allow access to the content.<br>
See also the [email wiki](https://github.com/Qengineering/YoloCam/wiki/Email-notification#less-secure-apps).<br>
### 2 Start with making a new project in [Google Cloud Console](https://console.cloud.google.com/).<br>
![output image]( https://qengineering.eu/github/GoogleNewProjectBuy.webp )<br/><br/>
![output image]( https://qengineering.eu/github/GoogleNewProjectBuy2.webp )<br/><br/>
Or<br>
![output image]( https://qengineering.eu/github/GoogleNewProject.webp )<br/><br/>
### 3 Give the project a name, like YoloCam.<br>
![output image]( https://qengineering.eu/github/GoogleNewProject2.webp )<br/>
Wait a few seconds until the project is created by Google.<br><br>
### 4 Select your project.<br>
![output image]( https://qengineering.eu/github/GoogleNewProject3.webp )<br/><br/>
### 5 Go to Google Drive Api under marketplace.<br>
![output image]( https://qengineering.eu/github/GoogleDriveApi.webp )<br/><br/>
### 6 Enable the Google Drive Api.<br>
![output image]( https://qengineering.eu/github/GoogleDriveApi2.webp )<br/><br/>
### 7 Select the menu option _credentials_ and click _configure consent screen_.<br>
![output image]( https://qengineering.eu/github/GoogleDriveApi3.webp )<br/><br/>
### 8 Select _external_ and click _create_.<br>
![output image]( https://qengineering.eu/github/GoogleDriveApi4.webp )<br/><br/>
### 9 Give a name and email adresses.<br>
The first email address is always your Gmail. Other addresses are not possible.<br>
The second one can be any valid email address. Google notifies you when the project changes.<br>
If you want, you can upload a logo, it's not required.<br>
![output image]( https://qengineering.eu/github/GoogleDriveApi5c.webp )<br/><br/>
### 10 Add a scope.<br>
![output image]( https://qengineering.eu/github/GoogleDriveApi6.webp )<br/><br/>
### 11 Select ..auth/drive and ..auth/drive.metadata.readonly.<br>
![output image]( https://qengineering.eu/github/GoogleDriveApi7.webp )<br/>
![output image]( https://qengineering.eu/github/GoogleDriveApi8b.webp )<br/>
### 12 Save and continue.<br>
![output image]( https://qengineering.eu/github/GoogleDriveApi9.webp )<br/>
### 13 Give the user email address.<br>
![output image]( https://qengineering.eu/github/GoogleDriveBpi1.webp )<br/>
### 14 Save and continue.<br>
![output image]( https://qengineering.eu/github/GoogleDriveBpi2.webp )<br/>
### 15 Select OAuth client ID.<br>
Click menu item `Credentials` - `Create credentials` - `OAuth client ID`<br>
![output image]( https://qengineering.eu/github/GoogleDriveBpi3.webp )<br/>
### 16 Select Desktop app, give a name and create.<br>
![output image]( https://qengineering.eu/github/GoogleDriveBpi4.webp )<br/>
### 17 Client ID and secret.<br>
Copy-paste the client ID and secret, or download the JSON file. You will need them soon.<br>
![output image]( https://qengineering.eu/github/GoogleDriveBpi5.webp )<br/>
### 18 Publish the app.<br>
Click the `OAuth Consent Screen` menu option and publish the app to prevent it from expiring in 7 days.<br>
![output image]( https://qengineering.eu/github/GoogleDriveBpi6.webp )<br/>
![output image]( https://qengineering.eu/github/GoogleDriveBpi7.webp )<br/>
### 19 Ignore the verification.<br>
The Gdrive software works perfectly without verifying the app.<br>
![output image]( https://qengineering.eu/github/GoogleDriveBpi8.webp )<br/>
### 20 Start Gdrive.<br>
In the Raspberry Pi terminal, issue the command `gdrive account add`.<br>
You prompted to provide the client ID and client secret. Enter those received at step 16.<br>
Then right-click on the URL and select `Open URL` from the context menu. Chromium opens.<br>
![output image]( https://qengineering.eu/github/GoogleDriveRpi1.webp )<br/>
### 21 Activate the app.<br>
After the 2-step verification of your Google account, you will see a screen warning that the app is not verified.<br>
Click on the "Advanced" section and activate the app.<br>
![output image]( https://qengineering.eu/github/GoogleDriveRpi2.webp )<br/>
### 22 Select services.<br>
Grant your app to access the two Google Drive services you selected in step 10.<br>
![output image]( https://qengineering.eu/github/GoogleDriveRpi3.webp )<br/>
### 23 Success.<br>
![output image]( https://qengineering.eu/github/GoogleDriveRpi5b.webp )<br/>
### No desktop.<br>
If your Raspberry Pi does not have a desktop (OS Lite), you can not access your Google account via a browser.<br>
The workaround is to use another Raspberry Pi with a browser first and then transfer the OAuth information to your desktop-less Rpi.<br><br>
```
$ gdrive account list
$ gdrive account export <YourAccountName>
# on the other Raspberry Pi without browser capacities.
$ gdrive account import <gdrive_export-YourAccountName.tar>
```
![output image]( https://qengineering.eu/github/GoogleDriveRpi6.webp )<br/>
### Testing.<br>
Now your gdrive is up and running. You can test it with the `$ gdrive files list` command.<br>
![output image]( https://qengineering.eu/github/GoogleDriveRpi7.png )<br/><br>
Credentials: _**[Petter Rasmussen](https://github.com/glotlabs/gdrive)**_