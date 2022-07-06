## Email notification
:point_right: **If you use our image it's already installed.**<br/><br/>
We use gmail as it can forward your mails to any other address.<br/>
However, if you want to install the email engine on another RPi, here are the steps.<br/>
```
$ sudo apt-get install msmtp ca-certificates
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
![output image]( https://qengineering.eu/images/Email_google.webp )<br/><br/>
Close with `<Ctrl>+<X>, <Y>, <Enter>`. <br/><br/>
## Less secure apps
Before you can send an email to any address, you'll need to enable Gmail to process your emails from the Raspberry Pi, a device that doesn't meet all of Google's security requirements. To do so, log in to your profile on your google account. Allow access to less secure apps here.<br/><br/>
![output image]( https://qengineering.eu/images/LessSecureApp2.webp )<br/><br/>
Now you can test the connection with the next command:<br/>
`echo -e "Subject: Test Mail\r\n\r\nThis is a test mail" |msmtp --from=default -t johndoe123@his_mail.us`<br/>
Of course, you have to replace _johndoe123@his_mail.us_ with your own email address.<br/>
