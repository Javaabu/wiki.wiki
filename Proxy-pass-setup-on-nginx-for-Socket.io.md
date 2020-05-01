Add the following to the nginx vhost config

```
location /socket.io {
	    proxy_pass http://localhost:2052; #could be localhost if Socket IO and NginX are on the same box
	    proxy_http_version 1.1;
	    proxy_set_header Upgrade $http_upgrade;
	    proxy_set_header Connection "Upgrade";
	}
```