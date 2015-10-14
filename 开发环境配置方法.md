# Nginx Vhost
```
server {
        listen   127.0.0.1:80;
        server_name githublog.lo githublog.sinaapp.com *.githublog.sinaapp.com;
        root /data1/github/githublog/;
    
        charset utf8;

        if ($uri ~ "^/static/(js|css)/") {
                rewrite ^/static/(?:js|css)/(.+\.[^.]+) /index.php/minify/show?$args&g=$1 last;                                                
        }   
        if ($uri !~ "^/(?:crossdomain\.xml|favicon\.ico|xhprof_httml/.*|static/.*|robots\.txt)$") {
                rewrite ^/(.*) /index.php/$1 last;
        }   

        location ~ ^/index.php/ {
            fastcgi_pass   127.0.0.1:9000;    
            fastcgi_index  index.php;
            fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
            include        fastcgi_params;
        }       

}
```