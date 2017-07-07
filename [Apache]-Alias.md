# Define an alias on Apache to simplify your URLs' project

In the file httpd-vhosts.conf, add the following lines with your own paramaters:

<VirtualHost *:80>  
    DocumentRoot "Initial path for your apps"  
    ServerName toto  
    <Directory "PathOfYourApplication">  
        AllowOverride all  
    </Directory>  
</VirtualHost>  

Then into you Apache http.conf file, decomment the line under "Virtual hosts" if it isn't already the case:

Include conf/extra/httpd-vhosts.conf

Then you must add this Alias in your host file which is on your computer. Open an editor as administrator and then this file if you are on windows

C:\Windows\System32\drivers\etc\hosts

Add a line with 

127.0.0.1 toto

toto must be your server name defined before