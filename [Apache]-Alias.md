# Define an alias on Apache to simplify your URLs' project

In the file httpd-vhosts.conf, add the following lines with your own paramaters:

<VirtualHost *:80>  
    DocumentRoot "Initial path for your apps"  
    ServerName toto  
    <Directory "PathOfYourApplication">  
        AllowOverride all  
    </Directory>  
</VirtualHost>  

Then into you Apache http.conf file, decomment the line if it isn't already the case:

# Virtual hosts
Include conf/extra/httpd-vhosts.conf