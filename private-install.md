`apt-get install liblua5.1 liblua5.1-dev lua-bitop lua-bitop-dev liblua5.1-bitop0 liblua5.1-bitop-dev git libreadline-dev libncurses5-dev libpcre3-dev libssl-dev perl make build-essential libxml2 libxml2-dev libxslt-dev make g++ gcc mercurial libgd-dev libgeoip-dev libpam-dev libperl-dev`

`ln -s /usr/lib/x86_64-linux-gnu/liblua5.1.so /usr/lib/liblua.so`

`cd /root`

`hg clone http://hg.nginx.org/nginx`

`hg clone http://hg.nginx.org/njs`

`git clone https://github.com/openresty/lua-nginx-module`

`git clone https://github.com/simpl/ngx_devel_kit`

`git clone https://github.com/alexazhou/VeryNginx`

`git clone https://github.com/stogh/ngx_http_auth_pam_module`

`git clone https://github.com/arut/nginx-dav-ext-module`

`git clone https://github.com/openresty/echo-nginx-module`

`git clone https://github.com/gnosek/nginx-upstream-fair`

`git clone https://github.com/yaoweibin/ngx_http_substitutions_filter_module`

`git clone https://github.com/bymaximus/ngx_cache_purge`

`git clone https://github.com/SakhCom/ngx_cache_status_module`

`-with-ld-opt='-rpath,/usr/lib/liblua.so' --add-module=/root/ngx_devel_kit --add-module=/root/lua-nginx-module`

`location /cache-stat {
    cache_status;
}`



`export LIBDRIZZLE_INC=/opt/drizzle/include/libdrizzle-1.0 && export LIBDRIZZLE_LIB=/opt/drizzle/lib && ./auto/configure --prefix=/etc/nginx --sbin-path=/usr/sbin/nginx --modules-path=/usr/lib/nginx/modules --conf-path=/etc/nginx/nginx.conf --error-log-path=/var/log/nginx/error.log --http-log-path=/var/log/nginx/access.log --pid-path=/var/run/nginx.pid --lock-path=/var/run/nginx.lock --http-client-body-temp-path=/var/cache/nginx/client_temp --http-proxy-temp-path=/var/cache/nginx/proxy_temp --http-fastcgi-temp-path=/var/cache/nginx/fastcgi_temp --http-uwsgi-temp-path=/var/cache/nginx/uwsgi_temp --http-scgi-temp-path=/var/cache/nginx/scgi_temp --user=nginx --group=nginx --with-http_ssl_module --with-http_realip_module --with-http_addition_module --with-http_sub_module --with-http_dav_module --with-http_flv_module --with-http_mp4_module --with-http_gunzip_module --with-http_gzip_static_module --with-http_random_index_module --with-http_secure_link_module --with-http_stub_status_module --with-http_auth_request_module --with-http_xslt_module=dynamic --with-http_image_filter_module=dynamic --with-http_geoip_module=dynamic --with-http_perl_module=dynamic --add-dynamic-module=../njs/nginx --with-threads --with-stream --with-stream_ssl_module --with-http_slice_module --with-mail --with-mail_ssl_module --with-file-aio --with-ipv6 --with-http_v2_module --with-cc-opt='-g -O2 -fstack-protector --param=ssp-buffer-size=4 -Wformat -Werror=format-security -Wp,-D_FORTIFY_SOURCE=2' --with-ld-opt='-Wl,-Bsymbolic-functions -Wl,-z,relro -Wl,--as-needed,-rpath,/usr/lib/liblua.so' --add-dynamic-module=../ngx_devel_kit-0.3.0 --add-dynamic-module=../lua-nginx-module --add-dynamic-module=../ngx_cache_purge --add-dynamic-module=../drizzle-nginx-module --add-dynamic-module=../headers-more-nginx-module --add-dynamic-module=../nginx-eval-module --add-dynamic-module=../rds-csv-nginx-module --add-dynamic-module=../rds-json-nginx-module --add-dynamic-module=../redis2-nginx-module --add-dynamic-module=../xss-nginx-module`