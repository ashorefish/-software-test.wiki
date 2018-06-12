1、nginx配置问题
几个缺省配置文件中的wtapi域名不统一，需要修改为统一的地址

2、部署API时若不是放入ROOT目录中，需要修改nginx配置中转发路径，加上项目目录名称xpe-products-wt-api
nginx-wt-api.conf
server {
                listen 80;
                server_name apiwt.xpe87.com;
                client_max_body_size    1000m;
                rewrite   ^//?$           /home.htm last;
                access_log logs/apiwt.log main;
                location / {
                        if ($http_origin ~* (http?://.*\.wt.com$)) {
                                add_header Access-Control-Allow-Origin $http_origin;
                                add_header 'Access-Control-Allow-Credentials' 'true';
                        }
                        proxy_pass http://apiwt.xpe87.com/xpe-products-wt-api/;

-------------------------------------------------------------------------------------
nginx-xpe.conf
location ^~ /wt/ {
                        proxy_pass http://apiwt.xpe87.com/xpe-products-wt-api/wt/;

3、控件下载地址
security.controlpkg.path，这个配置项就是控件地址配置
带着plugin就行了nginx里有plugin的转发

4、券商模式需要在nginx中配置

#网厅前台
    server {

                listen 80;
                server_name front.wt87.com;
                client_max_body_size    1000m;
                access_log logs/wt.log main;
                index home.html;
                set $secname cnht;  #配置券商
                set $baseroot /root/crh_test/project-qybwt/sp0pack3patch3/xpe-products-wt-front-static;
             #已作废   rewrite   ^/std/(.*)$                           https://wt.dbzqtest.com/$1  last;





