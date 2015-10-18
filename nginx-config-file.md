Option A, current best
```
server {
    listen 80;
    server_name pleem.local;

    root /home/josi/dev/eestec/pleem/laravel/public;
    index index.php;

    location / {
            try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
            fastcgi_pass unix:/var/run/php5-fpm.sock;
            include fastcgi_params;
    }
}
```

Option B
```
server {
    listen 80;

    root /home/josi/dev/eestec/pleem/laravel/public;
    index index.php index.html index.htm;

    server_name pleem.local;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        try_files $uri /index.php =404;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass unix:/var/run/php5-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```