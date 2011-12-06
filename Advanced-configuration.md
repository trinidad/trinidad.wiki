Trinidad can be configured through a Yaml file using the param --config when you run the server. This section describes further options you can add to this file. If you don't pass any file name it takes *config/trinidad.yml* by default.

<pre><code>$ jruby -S trinidad --config   # it uses config/trinidad.yml
$ jruby -S trinidad --config /etc/default/trinidad/config.yml
</code></pre>

h2. Server options

:port                             => port where Trinidad will run
:ajp                               => options to configure Ajp connector, see [[AJP Configuration]]
:ssl                               => options to configure Secure Socket Layer, see [[Secure Socket Layer (SSL)]]
:address                       => server's host name, localhost by default
:apps_base                   => directory where several application live (--apps on cmd line)

h2. Application options

:environment               => global environment that every rails application will use
:jruby_min_runtimes    => jruby minimum runtimes
:jruby_max_runtimes   => jruby maximum runtimes
:libs_dir                        => directory where Trinidad will look for jar files ('lib/jars' by default)
:classes_dir                 => directory where Trinidad will look for java classes ('classes' by default)
:default_web_xml        => default web.xml file that every application will use
:context_path              => server path where the application is located
:web_app_dir              => system directory where the application is located
:rackup                        => system path to the rackup file, it must be relative the the web_app_dir
:public                         => system path the the public directory, it must be relative to the web_app_dir
:web_apps                  => option to configure multiple rails applications to work within the same Tomcat

<h3 id="java-autoloading">How to load java libraries for you application</h3>
By default, Trinidad loads for your application any Java library packed as a jar file if you leave them in the directory 'lib/jars'. In the same way, it loads any Java class file under the directory 'classes' automatically. These options can be overriden with the parameters `libs_dir` and `classes_dir`.

<h3 id="threadsafe">How to run a Rails application as threadsafe</h3>

To run a Rails application as threadsafe you just need to configure your application in the configuration file as threadsafe, i.e:

<pre><code>config.threadsafe!</code></pre>

Then you only need to run Trinidad with that proper environment set.

<h3 id="several-apps">How to run several Rails applications within the same Tomcat</h3>

The :web_apps option allows us to configure several Rails applications within the same Tomcat container. We must create a section under this option by each application we want to configure and override the configuration options that we need.

If the option :context_path is not present it takes the key of the section as the context path but if the key of that section is :default the context path with be "/". 

Following there is an example of how to configure two applications:

<pre><code>---
  :environment: 'production'               # global environment for each application
  :web_apps:
    :default:                                         # context path is '/'
      :web_app_dir: 'rails_apps/mock'
    :mock1:                                         # context path is '/mock1'
      :web_app_dir: 'rails_apps/mock1'
    :mock2:
      :web_app_dir: 'rails_apps/mock2'
      :context_path: '/mock2'
</code></pre>

*From Trinidad's version 0.9.11* there is an easier way to run several applications using the command line option _:apps_ or the config file option 'apps_base'. This option sets the directory where the applications are located and Trinidad loads each one of them automatically. Following the previous example, now, we can create a directories structure like this:

<pre><code>---  web_apps
         ------ > default
         ------ > mock1
         ------ > mock2
</code></pre>

and Trinidad will load those three applications using the directory names as context paths following the same rules as before:

<pre><code>jruby -S trinidad --apps web_apps</code></pre>

<h2 id="template">Configuration file template</h2>

this configuration file contains all options that can be set, you can use it as a template but probably you are not going to need all of them:

<pre><code>---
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

</code></pre>

h2. Tuning for scaling up

When you have a lots of requests to your trinidad application, you can optimize resource availability and usage as follows:

1. Increase the number of worker threads (e.g. to 2000, default is 200). If the application reaches this limit too early, the application is slow because new incoming requests would wait for a worker thread to become free. Notice that there are usually about that many worker threads as there are parallel (HTTP) connections. Thus, a connection from a HTTP client which is just idle (e.g. due to HTTP keep alive) also consumes a worker thread.
2. Decrease the time until the (next) HTTP request is expected (e.g. to 15000ms, default is 60000ms). This will reduce the number of idle worker threads waiting for the next HTTP request.
3. Increase the number of file descriptors (e.g. to 16384, the default is often 1024). Each TCP connection consumes a file descriptor, each connection to the database also usually consumes a file descriptor.
4. Use the "server" Java VM implementation. It has more elaborate optimizations and thus reduces long-term CPU load.
5. Consider to set the compile mode to FORCE (default is JIT). This increases the startup time considerably, but saves time later when traffic hits the application.
6. You may need to increase the size limit of the permanent generation heap (e.g. to 2GiB), especially if you have set compile mode to FORCE, as each Java class and method is stored there, and there may be lots of them if you force compilation.
7. Increase the size limit of the Java object heap (to the amount of RAM you can (and want to) afford for the trinidad process, e.g. 70% of the physical RAM size).
8. Decrease the per-thread stack size (e.g. to 512KiB, the default could be for example 1MiB or 2MiB). Notice that if the stack size is too small, deep recursion may fail. This happens in practice especially with bundler.
9. Make your application threadsafe and allow trinidad to send multiple request to your application in parallel.


This to leads to this config/trinidad.yml:

<pre><code>http:
  maxThreads: 2000
  connectionTimeout: 15000
</code></pre>

and to this (bash) command line

<pre><code>ulimit -n 16384; jruby --server -J-Djruby.compile.mode=FORCE -J-XX:MaxPermSize=2048m -J-Xmx7500m -J-Xss512k -S trinidad --threadsafe -e production --config config/trinidad.yml
</code></pre>
