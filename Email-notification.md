## Email notification
:point_right: **If you use our image it's already installed.**<br/><br/>
We use gmail as it can forward your mails to any other address.<br/>
However, if you want to install this email engine on another RPi, here are the steps.<br/>
```
$ sudo apt-get install msmtp ca-certificates
```
## Less secure apps
Before you can send an email to any address, you must register your app with Google. The Raspberry Pi does not meet all of Google's security requirements. To better protect your Google account from hackers, the Raspberry Pi gets its own unique password. With this password, it can only send emails to Gmail, not open your entire Google account.<br/><br/>
First, check if you enabled the **2-Step Verification** when you log in to your Google account. Without 2-Step Verification, Google will not generate the needed password.<br/><br/>
![output image]( https://qengineering.eu/images/TwoStep.jpg )<br/><br/>
The next step is to generate the password by giving the Raspberry Pi an appropriate name, here YoloCam (another app from Q-engineering). Let the images speak for themselves.<br/><br/>
![output image]( https://qengineering.eu/images/AppPass.jpg )<br/>
![output image]( https://qengineering.eu/images/AppName.jpg )<br/>
![output image]( https://qengineering.eu/images/AppYolo.jpg )<br/>
![output image]( https://qengineering.eu/images/AppWord.jpg )<br/>
Your password must be entered in `/etc/msmtprc` file. By the way, the used `gbxcthxuwxppxoxh` is just an example.
```
$ sudo nano /etc/msmtprc
```
```
account default
host smtp.gmail.com
port 587
logfile /tmp/msmtp.log
tls on
tls_starttls on
tls_trust_file /etc/ssl/certs/ca-certificates.crt

auth login
user username@gmail.com
password thepassword
from First Last Name
```
![output image]( https://qengineering.eu/images/Email_google2.webp )<br/><br/>
Close with `<Ctrl>+<X>, <Y>, <Enter>`. <br/><br/>
Now you can test the connection with the next command:<br/>
`echo -e "Subject: Test Mail\r\n\r\nThis is a test mail" |msmtp --from=default -t johndoe123@his_mail.us`<br/>
Of course, you have to replace _johndoe123@his_mail.us_ with your own email address.<br/>




