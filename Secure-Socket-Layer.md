There are two ways to enable SSL connections in Trinidad.

The `--ssl` option can be used with `trinidad`. The default port is **8443**, but it can also be passed on the command line:

```
$ trinidad --ssl [PORT]
```

Using this option the server uses a (dummy) keystore that it generates. One can tell Trinidad to use our own keystore using the configuration file e.g. using *config/trinidad.yml* :

```
  ---
  :ssl:
    port: 8443
    keystore: ssl/keystore
    keystorePass: waduswadus
```

The *keystore* option is a path (relative from the application root) to the keystore file while the *keystorePass* is the password for the provided keystore file.

## (More) Configuration Options

Tomcat has a bunch of configuration options that can be tuned with SSL connectors, these options are well [documented](http://tomcat.apache.org/tomcat-7.0-doc/ssl-howto.html), these might be specified under the **ssl** section e.g. for the yaml :

```yaml
  ---
  ssl:
    # SSL specific options
    port: 8443
    clientAuth: true
    # shared (connector) options
    minSpareThreads: 25
    maxSpareThreads: 75
```

### Using SSL Certificates

```yaml
  ---
  ssl:
    port: 8443
    SSLCertificateFile: /usr/local/ssl/server.crt
    SSLCertificateKeyFile: /usr/local/ssl/server.pem
```