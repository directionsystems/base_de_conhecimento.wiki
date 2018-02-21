acl to_ipv6 dst ipv6
http_access deny to_ipv4
http_access deny !to_ipv6


auth_param basic program /usr/lib/squid3/basic_ncsa_auth /etc/squid3/passwd
acl squid_users proxy_auth REQUIRED
http_access allow squid_users

http_port 1000 name=1000
http_port 1001 name=1001
http_port 1002 name=1002
http_port 1003 name=1003
http_port 1004 name=1004
http_port 1005 name=1005
http_port 1006 name=1006
http_port 1007 name=1007
http_port 1008 name=1008
http_port 1009 name=1009
http_port 1010 name=1010

acl 1000 myportname 1000
acl 1001 myportname 1001
acl 1002 myportname 1002
acl 1003 myportname 1003
acl 1004 myportname 1004
acl 1005 myportname 1005
acl 1006 myportname 1006
acl 1007 myportname 1007
acl 1008 myportname 1008
acl 1009 myportname 1009
acl 1010 myportname 1010




tcp_outgoing_address 2607:9000:0:35::939f:ce9a 1000
tcp_outgoing_address 2607:9000:0:35::2bef:a3d5 1001
tcp_outgoing_address 2607:9000:0:35::28d4:ac78 1002
tcp_outgoing_address 2607:9000:0:35::8fe2:ebec 1003
tcp_outgoing_address 2607:9000:0:35::f84a:46c9 1004
tcp_outgoing_address 2607:9000:0:35::c7fd:6e6 1005
tcp_outgoing_address 2607:9000:0:35::570e:5bc8 1006
tcp_outgoing_address 2607:9000:0:35::bebd:f496 1007
tcp_outgoing_address 2607:9000:0:35::af2:485c 1008
tcp_outgoing_address 2607:9000:0:35::70cb:41a3 1009
tcp_outgoing_address 2607:9000:0:35::51a8:327e 1010

acl to_ipv4 dst ipv4
acl to_ipv6 dst ipv6
http_access deny to_ipv4
http_access deny !to_ipv6



# Make this proxy anonymous, it will make all services think
# it is the originating IP of the requests
forwarded_for off
request_header_access Allow allow all
request_header_access Authorization allow all
request_header_access WWW-Authenticate allow all
request_header_access Proxy-Authorization allow all
request_header_access Proxy-Authenticate allow all
request_header_access Cache-Control allow all
request_header_access Content-Encoding allow all
request_header_access Content-Length allow all
request_header_access Content-Type allow all
request_header_access Date allow all
request_header_access Expires allow all
request_header_access Host allow all
request_header_access If-Modified-Since allow all
request_header_access Last-Modified allow all
request_header_access Location allow all
request_header_access Pragma allow all
request_header_access Accept allow all
request_header_access Accept-Charset allow all
request_header_access Accept-Encoding allow all
request_header_access Accept-Language allow all
request_header_access Content-Language allow all
request_header_access Mime-Version allow all
request_header_access Retry-After allow all
request_header_access Title allow all
request_header_access Connection allow all
request_header_access Proxy-Connection allow all
request_header_access User-Agent allow all
request_header_access Cookie allow all
request_header_access All deny all



header_access From deny all
header_access Referer deny all
header_access Server deny all
header_access WWW-Authenticate deny all
header_access X-Forwarded-For deny all
header_access Via deny all
header_access Link deny all
follow_x_forwarded_for deny all
request_header_access X-Forwarded-For deny all
request_header_access From deny all
request_header_access Referer deny all
request_header_access User-Agent deny all