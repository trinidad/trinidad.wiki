The HTTP connector is in charge of passing the incoming requests to the Tomcat container. It's properly configured by default but this section describes how we can tweak this default configuration adding or updating parameters.

**WARNING**: Be sure you understand the implications of changing this connector because it can affect your application behaviour and performance. You should **NOT** modify it if you are not familiar with Tomcat administration and management.

Into the Trinidad's configuration file we can add a new section to specify the parameters that we want to modify for this connector:
```
---
http:
  allowTrace: true
  maxKeepAliveRequests: 30000 # milliseconds
```

All the available - configurable parameters can be found in [Tomcat's HTTP Connector](http://tomcat.apache.org/tomcat-7.0-doc/config/http.html).

### Enabling NIO

Tomcat also provides a NIO (Non-Blockin) connector that can replace the default BIO (Blocking-IO) HTTP connector. To enable it, add the option **:nio** under the HTTP configuration:
```
---
http:
  nio: true
```

We do recommend tunning the default connector first before going into NIO as in most cases it does not really have that much of an impact. Reducing a keep-alive timeout is usually the first thing to do to increase IO throughput. BIO might be suitable for those cases where a long keep-alive timeout is desirable and most requests use it heavily. 

http://tomcat.apache.org/tomcat-7.0-doc/config/http.html#NIO_specific_configuration

### APR Connector

Trinidad can also use the Apache Portable Runtime based native library. To enable APR you will need to install the library first, please refer to the official Tomcat documentation on how to do this.

http://tomcat.apache.org/tomcat-7.0-doc/apr.html