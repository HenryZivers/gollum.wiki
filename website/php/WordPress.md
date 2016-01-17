nginx.conf

```
user www-data;
worker_processes 1;
pid /run/nginx.pid;

events {
	worker_connections 1024;
	# multi_accept on;
}

http {

	##
	# Basic Settings
	##

	sendfile on;
	tcp_nopush on;
	tcp_nodelay on;
	keepalive_timeout 65;
	types_hash_max_size 2048;
	# server_tokens off;

	# server_names_hash_bucket_size 64;
	# server_name_in_redirect off;

	include /etc/nginx/mime.types;
	default_type application/octet-stream;

	##
	# Logging Settings
	##

	access_log /var/log/nginx/access.log;
	error_log /var/log/nginx/error.log;

	##
	# Gzip Settings
	##

	gzip on;
	gzip_disable "msie6";

	# gzip_vary on;
	# gzip_proxied any;
	# gzip_comp_level 6;
	# gzip_buffers 16 8k;
	# gzip_http_version 1.1;
	# gzip_types text/plain text/css application/json application/x-javascript text/xml application/xml application/xml+rss text/javascript;

	##
	# nginx-naxsi config
	##
	# Uncomment it if you installed nginx-naxsi
	##

	#include /etc/nginx/naxsi_core.rules;

	##
	# nginx-passenger config
	##
	# Uncomment it if you installed nginx-passenger
	##
	
	#passenger_root /usr;
	#passenger_ruby /usr/bin/ruby;

	##
	# Virtual Host Configs
	##

	include /etc/nginx/conf.d/*.conf;
	include /etc/nginx/sites-enabled/*;
}

```


site-available/www.zivers.com

```
server {
	listen 80;
	server_name zivers.com
	rewrite ^ http://www.zivers.com$request_uri redirect;
}

server {
	listen 80;
	root /var/www/zivers.com;
	index index.php;

	server_name www.zivers.com;
	location / {
		try_files $uri $uri/ /index.php?$args;
	}


	location = /favicon.ico {
		log_not_found off;
		access_log off;
	}	

	location = /robots.txt {
		allow all;
		log_not_found off;
		access_log off;
	}	

	location ~ /\. {
		deny all;
	}

	location ~* /(?:uploads|files)/.*\.php$ {
		deny all;
	}

	rewrite /wp-admin$ $scheme://$host$uri/ permanent;
	
	location ~* ^.+\.(ogg|ogv|svg|svgz|eot|otf|woff|mp4|ttf|rss|atom|jpg|jpeg|gif|png|ico|zip|tgz|gz|rar|bz2|doc|xls|exe|ppt|tar|mid|midi|wav|bmp|rtf)$ {
       		access_log off; log_not_found off; expires max;
	}

	location ~ [^/]\.php(/|$) {
		fastcgi_split_path_info ^(.+?\.php)(/.*)$;
		if (!-f $document_root$fastcgi_script_name) {
			return 404;
		}
		# This is a robust solution for path info security issue and works with "cgi.fix_pathinfo = 1" in /etc/php.ini (default)

		include fastcgi_params;
		fastcgi_index index.php;
		fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
	#	fastcgi_intercept_errors on;
		fastcgi_pass unix:/var/run/php5-fpm.sock;
	}	
	



	# WP Super Cache rules.
	# Designed to be included from a 'wordpress-ms-...' configuration file.
	
	set $cache_uri $request_uri;
	
	if ($request_method = POST) {
	        set $cache_uri 'null cache';
	}
	   
	if ($query_string != "") {
	        set $cache_uri 'null cache';
	}   
	
	if ($request_uri ~* "(/wp-admin/|/xmlrpc.php|/wp-(app|cron|login|register|mail).php|wp-.*.php|/feed/|index.php|wp-comments-popup.php|wp-links-opml.php|wp-locations.php|sitemap(_index)?.xml|[a-z0-9_-]+-sitemap([0-9]+)?.xml)") {
	        set $cache_uri 'null cache';
	}   
	
	if ($http_cookie ~* "comment_author|wordpress_[a-f0-9]+|wp-postpass|wordpress_logged_in") {
	        set $cache_uri 'null cache';
	}
	
	

}
```


Ref

https://codex.wordpress.org/Nginx