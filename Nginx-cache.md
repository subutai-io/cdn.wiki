Sometimes it might be useful to have gorjun's cache server located near by Subutai users to make network operations, such as import template, more efficient. Nginx web server ability to work as reverse proxy provides such opportunity. Below you can find Nginx configuration which should be used to setup gorjun cache node:   

```
proxy_cache_path /var/cache/nginx/cdn/templ/ levels=1:2 keys_zone=TEM:10m inactive=1w max_size=20g;
proxy_cache_path /var/cache/nginx/cdn/deb/ levels=1:2 keys_zone=APT:10m inactive=1w max_size=10g;
proxy_cache_path /var/cache/nginx/cdn/raw/ levels=1:2 keys_zone=RAW:10m inactive=1w max_size=10g;
proxy_cache_path /var/cache/nginx/cdn/qry/ levels=1:2 keys_zone=QRY:10m inactive=1w max_size=1g;
proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
proxy_cache_lock                on;
proxy_cache_lock_age            20m;
proxy_cache_lock_timeout        20m;
proxy_connect_timeout           10;
proxy_send_timeout              1200;
proxy_read_timeout              1200;
send_timeout                    1200;
proxy_cache_revalidate          on;

server {
	listen 80;
	server_name <cdn domain>;

	return 301 https://$host:8338$request_uri;  # enforce https
}

server {
	listen 8338;
	server_name <cdn domain>;
	client_max_body_size          1G;
	proxy_connect_timeout       6000;
        proxy_send_timeout          6000;
        proxy_read_timeout          6000;
        send_timeout                6000;


    	ssl on;
	ssl_certificate <public certificate>;
	ssl_certificate_key <certificate private key>;

	error_page 497	https://$host$request_uri;

    	location ~ /kurjun/rest/template/(get|download) {
                proxy_pass              https://eu0.<cdn domain>:8338$request_uri;
                proxy_cache             TEM;
                proxy_cache_valid       1m;
                proxy_ignore_headers    "Cache-Control" "Expires";
	}

        location /kurjun/rest/apt {
                proxy_pass              https://eu0.<cdn domain>:8338$request_uri;
                proxy_cache             APT;
                proxy_cache_valid       1m;
    		proxy_ignore_headers    "Cache-Control" "Expires";
        }

        location ~ /kurjun/rest/raw/(get|download) {
                proxy_pass              https://eu0.<cdn domain>:8338$request_uri;
                proxy_cache             RAW;
                proxy_cache_valid       1m;
                proxy_ignore_headers    "Cache-Control" "Expires";
        }

	location /kurjun/rest/auth {
                proxy_pass              https://eu0.<cdn domain>:8338$request_uri;
        }

	location /kurjun {
                proxy_pass              https://eu0.<cdn domain>:8338/kurjun;
                proxy_cache             QRY;
                proxy_cache_valid       1m;
    		proxy_ignore_headers    "Cache-Control" "Expires";
	}
   }

server {
                listen 8080;
                server_name <cdn domain>;
                client_max_body_size 1G;

                location /kurjun/rest/apt {
                proxy_pass              https://eu0.<cdn domain>:8338$request_uri;
                proxy_cache             APT;
                proxy_cache_valid       1m;
                proxy_ignore_headers    "Cache-Control" "Expires";
        }
    }
```
Three variables in config above should be replaced before using it: 
- _cdn domain_ - `cdn.subut.ai` for production cache, `mastercdn.subut.ai` for stage and `devcdn.subut.ai` for dev. To deploy more than one environment on single nginx instance, only one config should include _proxy_cache_ section on the top of file, others must be copied without it. 
- _public certificate_ - *.subut.ai SSL certificate
- _certificate private key_ - public certificate's secret key 

Directory `/var/cache/nginx/cdn` must be created before starting nginx.

After new configuration applied and ports 8080, 8338 starts to be listened by nginx, local DNS must be configured to return nginx server IP as _cdn domain_ address. If it's not possible to configure DNS, adding custom entry into `/etc/hosts` file on RH may help. 

When steps above are complete, gorjun cache is ready to use but it is "empty". On the first `subutai import` execution, template will be synced into the cache node and all following requests of this file will be served by cache node.