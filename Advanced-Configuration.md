Trinidad can be configured through a *trinidad.yml* (or *trinidad.rb*) file passed using the `--config` option when you run the server, if you don't specify the `--config` option name it will look for  *config/trinidad.{yml|rb}* by default. 
```
$ jruby --1.9 -S trinidad --config /etc/default/trinidad/config.yml
```

This page tries to describe supported configuration options in a detail.

## Server Options

* **:port** - port where Trinidad will run
* **:http** - options to configure the HTTP connector, see [[HTTP Configuration]]
* **:ssl** - options to configure Secure Socket Layer, see [[Secure Socket Layer (SSL)]]
* **:ajp** - options to configure the AJP connector, see [[AJP Configuration]]
* **:address** - server's host name (localhost by default)
* **:apps_base** - directory where several application live (`--apps` on command line)

## Application Options

* **:environment** - global environment that every deployed Rack (Rails) application will use (unless overiden by the concrete app configuration)
* **:jruby_min_runtimes** - minimum (J)Ruby runtimes to create, runtimes will be pooled as requests come in (for more predictable request times consider setting the min to the same value as max - ensuring multiple application runtimes are booted up front when the server starts)
* **:jruby_max_runtimes** - maximum Ruby runtimes allowed to be created (set to min and max to 1 if your application is thread-safe, for a Rails app setting `config.threadsafe!` is detected)
* **:context_path** - server URL path where the application is located e.g. "/app1"
* **:web_app_dir** - directory where the application is located (assuming a single application to be run)
* **:rackup** - system path to the rackup (*config.ru*) file, it must be relative to the **:web_app_dir**
* **:public** - system path the the public directory, assumed to be relative to **:web_app_dir**
* **:web_apps** - option to configure multiple web applications located in the same parent directory
* **:default_web_xml** - default *web.xml* JavaEE deployment descriptor that every application will use
* **:libs_dir** - directory where Trinidad will look for Java .jar archives (*lib* by default)
* **:classes_dir** - directory where Trinidad will look for compiled Java classes (*lib/classes* by default)

### How to load Java libraries with the application

By default, Trinidad loads any Java library packed as a .jar file if placed in the *lib* directory along with your application. In the same way, it loads any Java .class files from the *lib/classes* directory. These options can be configured with the parameters `--libs_dir` and `--classes_dir`.

### How to run a applications as thread-safe

To run a Rails 2.3 / 3.x application in a thread-safe manner you only need to configure the appropriate environment.rb as **threadsafe!**, i.e in *config/production.rb* set :
```
config.threadsafe!
```
Then run Trinidad with that proper environment set (`trinidad -e production` or use the **environment:** configuration option).

Rack applications are assumed to be thread-safe by default, if you're application is not thread-safe and you'd like to use runtime pooling specify the **:jruby_min_runtime** and **:jruby_max_runtimes** options (as >= 1). Due backwards compatibility Rails applications are pooled by default (unless you've set `config.threadsafe!`) this will change for Rails 4.x where the default is to be thread-safe (in production) and setting `config.threadsafe!` is deprecated.

### How to run multiple applications within the same Trinidad process

The **:web_apps** option allows us to configure several Rails applications within the same Tomcat container. We must create a section under this option by each application we want to configure and override the configuration options that we need.

If the **:context_path** option is not present it takes the key of the section as the context path (but if the key of that section is **:default** the context path with be "/"). 

Following is an example of how to configure 3 applications running side by side:
```
---
  :environment: 'production' # environment gets inherited for each application
  :web_apps:
    :default: # context path is '/' (running at http://localhost:3000/)
      :web_app_dir: 'web_apps/mock'
    :mock1:   # context path is '/mock1' (root at http://localhost:3000/mock1)
      :web_app_dir: 'web_apps/mock1'
    :mock2:
      :web_app_dir: 'web_apps/mock2'
      :context_path: /mock22 # serving at http://localhost:3000/mock22
```

There's also an easier way to run several applications using the command line option `--apps` or in the configuration option **:apps_base**. This option sets the directory where the applications are located and Trinidad loads each one of them automatically. 
Following the previous example - all applications located in the same directory and assuming no other (non-application) directories are present, we can run those on Trinidad by running :
```
jruby -S trinidad --apps web_apps
```
and Trinidad will load those three applications using the directory names as context paths following the same rules as before:

## Configuration Template

this configuration file contains all options that can be set, you can use it as a template but probably you are not going to need all of them:
```
---
  address: localhost
  port: 3000  # port where trinidad is running
  ajp:            # ajp configuration section
    port: 3031
  ssl:            # ssl configuration section
    port: 3081
  apps_base: # directory where several applications are located

  # Begin: options that can be overrided into the web_apps section

  environment: production  # environment for rails applications
  jruby_min_runtimes: 1 # min number of runtimes
  jruby_max_runtimes: 1 # max number of runtimes
  libs_dir: lib  # directory where libraries packed as jars can be found
  classes_dir: classes # directory where other java classes can be found
  default_web_xml: config/web.xml # if you are using a custom web.xml
  context_path: / # default context path
  web_app_dir: /var/www/rails # system path where the application is located, by default is PWD
  rackup: config.ru # rackup script if you are running a non rails application
  public: public # system path where your public files are located
  log: log level

  # End: options that can be overrided into the web_apps section

  extensions:  # if you are using any server extension
    daemon: # example, daemon extension
      pid_file: # pid file
      jvm_args: # additional arguments for the thread that runs the daemon

  web_apps:  # if you are running more than one application or you are using web apps extensions, hotdeploy or dbpool for instance
    default:  # the key is the name and the default path for the application, 'default' means path '/', the path can be changed with the option 'context_path'
       # here you can add any configuration option that could be overrided
       extensions: # if you are using any webapp extension
         hotdeploy: #example, hotdeploy extension
           monitor: tmp/restart.txt # file to monitorize
           delay: 30000 # delay to check the file, perhaps 1 second is too much for production :)
    another_app: # configuring another application
        context_path: /foo # this will be the path rather than 'another_app'
        web_app_dir: /var/www/foo # system path where this application is located

```

## Tuning for scaling up

When you have a lots of requests to your Trinidad application, you can optimize resource availability and usage as follows:

* Increase the number of worker threads (e.g. to 2000, default is 200). If the application reaches this limit too early, the application is slow because new incoming requests would wait for a worker thread to become free. Notice that there are usually about that many worker threads as there are parallel (HTTP) connections. Thus, a connection from a HTTP client which is just idle (e.g. due to HTTP keep alive) also consumes a worker thread.
* Decrease the time until the (next) HTTP request is expected (e.g. to 15000ms, default is 60000ms). This will reduce the number of idle worker threads waiting for the next HTTP request.
* Increase the number of file descriptors (e.g. to 16384, the default is often 1024). Each TCP connection consumes a file descriptor, each connection to the database also usually consumes a file descriptor.
* Use the "server" Java VM implementation. It has more elaborate optimizations and thus reduces long-term CPU load.
* Consider to set the compile mode to FORCE (default is JIT). This increases the startup time considerably, but saves time later when traffic hits the application.
* You may need to increase the size limit of the permanent generation heap (e.g. to 2GiB), especially if you have set compile mode to FORCE, as each Java class and method is stored there, and there may be lots of them if you force compilation.
* Increase the size limit of the Java object heap (to the amount of RAM you can (and want to) afford for the trinidad process, e.g. 70% of the physical RAM size).
* Decrease the per-thread stack size (e.g. to 512KiB, the default could be for example 1MiB or 2MiB). Notice that if the stack size is too small, deep recursion may fail. This happens in practice especially with bundler.
* Make your application threadsafe and allow trinidad to send multiple request to your application in parallel.


This to leads to this *config/trinidad.yml*:
```
http:
  maxThreads: 2000
  connectionTimeout: 15000
```

and to this (bash) command line
```
ulimit -n 16384; jruby --server -J-Djruby.compile.mode=FORCE -J-XX:MaxPermSize=2048m -J-Xmx7500m -J-Xss512k -S trinidad --threadsafe -e production --config config/trinidad.yml
```
