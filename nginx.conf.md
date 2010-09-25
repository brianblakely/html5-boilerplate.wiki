Nginx ("engine x") is a high-performance HTTP server and reverse proxy server. It's one of the three most popular HTTP servers in terms of popularity, the other two being Apache HTTP Server and IIS.

nginx.conf is the server configuration file. The configurations comes with Boilerplate HTML5 helps one to setup a server that enables exceptional front-end performance.

This article will help you to gain insights about what it does by studying the settings inside the file: 


##TCP options :   These options say how we should use the TCP stack. 

```nginx
tcp_nopush on;
tcp_nodelay off;
```

tcp_nopush on - If set, don't send out partial frames. All queued partial frames are sent when the option is cleared again. This is useful for pre-pending headers before calling sendfile(2), or for throughput optimization. As currently implemented, there is a 200 millisecond ceiling on the time for which output is corked by TCP_CORK. If this ceiling is reached, then queued data is automatically transmitted. 

tcp_nodelay off - TCP_NODELAY is for a specific purpose; to disable the Nagle buffering algorithm. It should only be set for applications that send frequent small bursts of information without getting an immediate response, where timely delivery of data is required (the canonical example is mouse movements). This is set to false by default because such behavior is not expected in normal web service. 


##sendfile

```nginx
sendfile on;
```

sendfile on enables the use of sendfile(). This function can greatly increase overall system performance since sendfile() can do an entire data transfer without switching context. Enable if you allow downloads of large to medium sized files. You need to be careful about using sendfile if the file being sent has any possibility of being modified ( especially truncated ) while the operation is in progress since some very odd things ( like the process crashing ) can happen on some platforms.