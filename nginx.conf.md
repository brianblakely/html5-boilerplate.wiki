Nginx ("engine x") is a high-performance HTTP server and reverse proxy server. It's one of the three most popular HTTP servers in terms of popularity (the other two being Apache HTTP Server and IIS).

In Nginx server, nginx.conf is the configuration file that allows for web server configuration. HTML5 Boilerplate team has identified a number of best practice server rules for making web pages fast and secure, these rules can be applied by configuring nginx.conf file.

This article will help you to gain insights about what it does by studying the settings inside the file: 

##Timeouts

```nginx
keepalive_timeout  65;
```

keepalive_timeout 65 - Timeout values specify the amount of time in seconds that Nginx will wait for the client to complete the specified action. 65 is the value for keep-alive connections with the client.


##sendfile

```nginx
sendfile on;
```

sendfile on enables the use of sendfile(). This function can greatly increase overall system performance since sendfile() can do an entire data transfer without switching context. Enable if you allow downloads of large to medium sized files. You need to be careful about using sendfile if the file being sent has any possibility of being modified (especially truncated) while the operation is in progress since some very odd things (like the process crashing) can happen on some platforms.


##TCP options :   These options say how we should use the TCP stack. 

```nginx
tcp_nopush on;
tcp_nodelay off;
```

**tcp_nopush on** - If set, don't send out partial frames. All queued partial frames are sent when the option is cleared again. This is useful for pre-pending headers before calling sendfile(2), or for throughput optimization. As currently implemented, there is a 200 millisecond ceiling on the time for which output is corked by TCP_CORK. If this ceiling is reached, then queued data is automatically transmitted. 

**tcp_nodelay off** - TCP_NODELAY is for a specific purpose; to disable the Nagle buffering algorithm. It should only be set for applications that send frequent small bursts of information without getting an immediate response, where timely delivery of data is required (the canonical example is mouse movements). This is set to false by default because such behavior is not expected in normal web service. 


##Compression

```nginx
gzip  on;
gzip_http_version 1.0;
gzip_comp_level 2;
gzip_min_length 1100;
gzip_buffers     4 8k;
gzip_proxied any;
gzip_types text/html text/plain text/xml application/xml application/xml+rss
           text/css text/javascript application/javascript application/json;

gzip_static on;
 
gzip_proxied        expired no-cache no-store private auth;
gzip_disable        "MSIE [1-6]\.";
gzip_vary           on;
```

**gzip on** - turn compression on.

**gzip_http_version 1.0** - allows the server to send compressed data to HTTP/1.0 clients. HTTP/1.1 clients use the proper headers so they can always ask for compressed data.

**gzip_comp_level 2** - compresses files to the second fastest/lowest compression level. Level 1 is the fastest/lowest compression and level 9 is the slowest/best compression. During testing the time difference between level 1 and 9 was around 2 hundredths of a second per file on a P3 500MHz.

**gzip_min_length 1100** - this means that nginx should compress files have minimum size of 1100 bytes. The value is the size in bytes. You can always set this value to something higher if you do not wish to compress small files.

**gzip_buffers     4 8k** - gzip_buffers 4 8k allows 4 slots of 8k buffers used to respond to clients with a gzip'd response. This means the max size of our compressed responses can be no larger than 4\*8= 32 kilobytes. By default Nginx limits compressed responses to 4\*8k= 32 kilobytes. If you expect to return responses which compressed size is more than 32KB in size then increase the number of buffers (e.g. 16). The single buffer size of 8K can not be increased.

**gzip_types text/html...** - are the only files types to be compressed. For example, JPG's are already compressed so it would be useless for us to try to compress them again. Text files compress very well at an average of 250% smaller. Smaller files mean less bandwidth used and less time to transmit the same amount of data. This makes your site "feel" significantly faster.

**gzip_static on** -  allows one to have pre-compressed .gz files served instead of compressing files on the fly. This is the most efficient method of serving compressed data. To use this option simply have a compressed copy of the same .html file in document root. For example, if we have the index.html file in place we will also have a pre-compressed index.html.gz file.


**gzip_disable** - Disable gzip compression for User-Agents matching the given regular expression. Requires PCRE library. Introduced in Nginx 0.6.23.
You can use "msie6" to disable gzip for Internet Explorer 5.5 and Internet Explorer 6. "SV1" (Service Pack 2) will be ignored since Nginx 0.7.63. In this example, it matches Internet Explorer 1-6.

**gzip_proxied        expired no-cache no-store private auth;** - It allows the compression if:

the "Expires" header prevents caching
"Cache-Control" header is set to "no-cache" 
"Cache-Control" header is set to "no-store" 
"Cache-Control" header is set to "private"
there is an "Authorization" header 

**gzip_vary** - enables the response header "Vary: Accept-Encoding". This way clients know that our server has the ability to send out compressed data.


##Server Expiration

```nginx
listen 80 default deferred;
server_name example.com;
expires 1M;
root /sites/example.com/public;
```

**listen 80** - Listen to port 80. 
The listen directive specifies the address and port accepted by the enclosing server {...} block. It is possible to specify only an address, only a port, or a server name as the address. In this case, it listens to port 80.

** default deferred** - indicates to use that postponed accept(2) on Linux with. The listen directive accepts several parameters, specific to the system calls listen(2) and bind(2). These parameters must follow the default parameter.

**server_name example.com** - The name becomes the basic name of server. By default the name of the machine (hostname) is used. In this case, it's specified as example.com

**expires 1M** - expires in 1 minute

**root** - root specifies the document root for the requests. For example, with this configuration, /sites/example.com/public is the root. 

```nginx
location ~* ^.+\.(manifest)$ {
  expires -1D;
  root   /sites/example.com/public;
  access_log logs/static.log;
}
```

**location** - This directive allows different configurations depending on the URI. It can be configured using both literal strings and regular expressions. To use regular expressions, you must use a prefix: 

1.  "~" for case sensitive matching
2. "~*" for case insensitive matching 

In the above case, we force files to always expire by setting expiration date to a day before.

```nginx
location ~* ^.+\.(ico|ogg|ogv|svg|svgz|eot|otf|woff|mp4|ttf|css|rss|atom|js|jpg|jpeg|gif|png|ico|zip|tgz|gz|rar|bz2|doc|xls|exe|ppt|tar|mid|midi|wav|bmp|rtf)$ {
  if (-f $request_filename) {
    expires max;
    root   /sites/example.com/public;
    access_log logs/static.log;
  }
}
```
Only set expires max if the file is a static file and exists