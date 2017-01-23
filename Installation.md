Teem has two parts, backend (SwellRT) and frontend (Teem app). In order to setup Teem, you need to install both parts.

## Frontend (Teem app)

Teem app are just files that are served through a web server.

First of all, download Teem to your server

```sh
git clone https://github.com/Grasia/teem.git
cd teem
```

Then, you have to configure the built. In the built, source files from `src/` are put together and minimized so they are optimally served to the client browser

```sh
cp config.js.sample config.js
edit config.js
```

It is specially important to configure `config.swellrt.host` and `config.swellrt.port` to point to the address where you have already deployed SwellRT

Then, you have to build Teem

```sh
gulp build
```

Now, your files are ready to be served. They can be found in the `www/` folder. Configure your web server to point to that directory. Here you can find a configuration example for nginx

```
server {
        listen 80;
        listen [::]:80; # IPv6 Support

        server_name     app.teem.works;

        rewrite     ^   https://$server_name$request_uri? permanent;
}

server {
        listen 443;
        listen [::]:443;

        server_name     app.teem.works;

        root /path/to/your/teem/www;
        index index.html;

        # Use letsencrypt! It is awesome
        # HTTPS everywhere!!
        ssl on;
        ssl_certificate /etc/letsencrypt/live/teem.works/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/teem.works/privkey.pem;

        ssl_session_timeout 5m;

        ssl_protocols SSLv3 TLSv1;
        ssl_ciphers ALL:!ADH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv3:+EXP;
        ssl_prefer_server_ciphers on;

        location / {
                try_files $uri @prerender;
                etag on;
        }
 
        location @prerender {
                #proxy_set_header X-Prerender-Token YOUR_TOKEN;
        
                set $prerender 0;

                if ($http_user_agent ~* "baiduspider|twitterbot|facebookexternalhit|rogerbot|linkedinbot|embedly|quora link preview|showyoubot|outbrain|pinterest|slackbot|vkShare|W3C_Validator|WhatsApp") {
                        set $prerender 1;
                }

                if ($http_user_agent ~ "Prerender") {
                        set $prerender 0;
                }


                if ($uri ~ "\.(js|css|xml|less|png|jpg|jpeg|gif|pdf|doc|txt|ico|rss|zip|mp3|rar|exe|wmv|doc|avi|ppt|mpg|mpeg|tif|wav|mov|psd|ai|xls|mp4|m4a|swf|dat|dmg|iso|flv|m4v|torrent|ttf|woff)") {
                        set $prerender 0;
                }
        
                #resolve using Google's DNS server to force DNS resolution and prevent caching of IPs
                resolver 8.8.8.8;
 
                if ($prerender = 1) {
            
                        #setting prerender as a variable forces DNS resolution since nginx caches IPs and doesnt play well with load balancing
                        set $prerender "127.0.0.1:9830";
                        rewrite .* /$scheme://$host$request_uri? break;
                        proxy_pass http://$prerender;
                }

                if ($prerender = 0) {
                        rewrite .* /index.html break;
                }
        }
}
```