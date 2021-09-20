After doing a PHP update or version change - and doing a server restart - if the website is not up, it is likely that nginx is not running. 

Check the nginx status using 
`sudo systemctl status nginx`

If the Address is already in use like below
` nginx: [emerg] bind() to 0.0.0.0:80 failed (98: Address already in use)
  nginx: [emerg] bind() to [::]:80 failed (98: Address already in use)
`

then likely that apache or apache2 is running on server instead of nginx.

Stop apache2 by using
`sudo service apache2 stop`

Then restart nginx
`sudo service nginx start`