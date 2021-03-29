## Hot Cache in Memory
There are two main types of RAM disk which can be used in Linux and each have their own benefits and weaknesses:
* ramfs
* tmpfs

You can read the the details with this [link](https://www.jamescoyle.net/knowledge/951-the-difference-between-a-tmpfs-and-ramfs-ram-disk). In this scenario we use `tmpfs` which is a newer technology.

Run `free -hm` command to see how much memory you have already.

Create a folder to use as a mount point for your RAM disk.

`mkdir /tmp/nginx-ram-cache`
 
Open `/etc/fstab` file with your favorite editor and add this line:

`tmpfs      /tmp/nginx-ram-cache      tmpfs defaults,noatime,nosuid,nodev,noexec,mode=1777,size=200m 0 0`

Save and exit the `/etc/fstab` file and run `mount -a` command to reload the config file and mount the RAM disk permanently. use `df -h` to check if it's ok.

Now let's go to the nginx part. Open `/etc/nginx/nginx.conf` file with your favorite editor and in the `http` section put this line to declare a cache path for nginx:

`proxy_cache_path /tmp/nginx-ram-cache use_temp_path=off keys_zone=ram_cache:10m max_size=190m inactive=5m ;`

* `use_temp_path=off` Directive instructs NGINX to write them to the same directories where they will be cached.

* `keys_zone=ram_cache:10m` Defines the name and size of the shared memory zone that is used to store metadata about cached items.

* `max_size=190m` If the cache size exceeds the limit set by the max_size parameter to the proxy_cache_path directive, the cache manager removes the data that was accessed least recently.

* `inactive=5m` Specifies how long an item can remain in the cache without being accessed.

Now open desired config file, it's usually in `/etc/nginx/sites-enabled` directory and put this sample config. here we cache `.ts` video files for a little time in cache:

```
server {
        server_name mydomian.com;
        listen 80;
        location / {
           proxy_pass http://backend:8000;
           access_log   /var/log/nginx/mydomian.com-access.log main ;
           error_log    /var/log/nginx/mydomian.com-error.log info;
                }
        location ~* (.ts)$ {
           access_log   /var/log/nginx/mydomian.com-access.log  main;
           error_log    /var/log/nginx/mydomian.com-error.log info ;
           proxy_pass http://backend:8000;
           proxy_cache_key $uri;
           proxy_cache_methods GET;
           proxy_cache ram_cache ;
           proxy_cache_valid 200 302 206 4m;
                           }
}
```

Now for check our configs run `nginx -t` to check it. If you had a typo or miss configurations, It will return error. If you see **test is ok** in the return, you can reload or restart nginx service.

***
## Cold Cache in Disk