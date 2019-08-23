Add mod_proxy on apache

Must install apache!!!

edit apache location file /sites-available/000-default.conf
ProxyPreserveHost On
ProxyPass / http://{ URL-Tomcat } 
ProxyPassReverse / http://{ URL-Tomcat } 

Restart apache