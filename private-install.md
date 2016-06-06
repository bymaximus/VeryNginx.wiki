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