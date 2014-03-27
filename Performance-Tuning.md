There are usually several components involved in serving a request (connection settings, worker thread pool, database connection, memcached, redis etc.) and each application is different thus some tips on scaling might be more appropriate then others depending on application specifics. If you're unsure whether a change will have a positive impact on your server throughput always back your decision up with data. Esp. when tuning to serve more requests with the same hardware measure using tools such as [ab](http://httpd.apache.org/docs/2.2/programs/ab.html) or [httperf](http://www.hpl.hp.com/research/linux/httperf/).

## Scaling Up

When you have a lots of requests coming to your Trinidad application, here are some (mostly general) tips to follow to try optimizing resource availability and usage:

* Make sure you're using the "server" (`jruby --server -S trinidad`) Java VM (Sun/Oracle/Open JDK). It has more elaborate optimizations and thus reduces long-term CPU load. 

* Increase the number of worker threads (e.g. to 500, default is 200). If the application reaches this limit too early, the application is slow because new incoming requests would wait for a worker thread to become free. Notice that there are usually about that many worker threads as there are parallel (HTTP) connections. Thus, a connection from a HTTP client which is just idle (e.g. due to HTTP keep alive) most likely consumes a worker thread as well (check [Connector](HTTP-Connector) documentation as well).

**NOTE:** do not forget to make sure a DB pool will have enough connections to handle all parallel requests.

* Decrease the time until the (next) HTTP request is expected (e.g. to 15000ms, default is 60000ms). This will reduce the number of idle worker threads waiting for the next HTTP request. Sample *config/trinidad.yml* :
```
http:
  maxThreads: 1000
  connectionTimeout: 15000
```
With a large (>= 1000) worker thread pool you might need to increase the number of file descriptors a single process can handle (e.g. to 16384, the default is often 1024). Each TCP connection consumes a file descriptor, each connection to the database also usually consumes a file descriptor. Using more threads means the server will need more memory as well, here's a sample using 2 GBs of memory :
```
ulimit -n 16384; jruby --server -J-Xmx2048m -J-Xms1024m -J-Xmn512m -J-XX:MaxPermSize=512m -S trinidad -e production --threadsafe --config config/trinidad.yml
```

Besides increasing the number of workers (>= 1000) and thus memory as well it's usually better to use 2 (or more) Trinidad server instances and put a proxy (Apache or Nginx) in front of them. This should be fine for most applications (with a cookie or memcached session store) unless you're using Java HTTP sessions, in that case you'll need to setup a cluster to replicate session data.

* Increase the size limit of the Java heap, to the amount of RAM you can afford for the Trinidad process, e.g. 70% of the physical RAM size (setting `jruby -J-Xmx2048m -S trinidad` as seen above).

* Consider forcing JRuby's compile mode (`jruby -J-Djruby.compile.mode=FORCE -S ...` default is JIT). This will increases the startup time considerably, but should save time later when traffic hits the application.

You may need to increase the size limit of the permanent generation heap (`jruby -J-XX:MaxPermSize=1024m` e.g. to 1-2GiB), especially if you have set compile mode to FORCE, as each Java class and method is stored there, and there may be lots of them if you force compilation.

* Try decreasing the per-thread stack size (e.g. to 512 - 1024 kB, the default is most likely 2048 kB). Notice that if the stack size is too small, deep recursion may fail. This happens in practice especially with Bundler.

You might want to look at JRuby's [Performance Tuning](https://github.com/jruby/jruby/wiki/PerformanceTuning) tips and our [JAVA/JRUBY OPTS](https://github.com/trinidad/trinidad/wiki/JOPTS) recommendations as well.

[Scaling Rails Series](http://railslab.newrelic.com/scaling-rails) provides a good start on scaling Ruby on Rails applications.

### Configuration

* If possible make your application **threadsafe!** (*jruby_min_runtimes* = *jruby_max_runtimes* = 1) thus allowing Trinidad to send multiple request to your application in parallel (no need to pool jruby runtimes).

* If pooling multiple runtimes make sure you initialize as many runtimes during application startup as possible (optimally *jruby_min_runtimes* = *jruby_max_runtimes* > 1), please also

* When using pooling decrease the runtime acquire timeout (*jruby_runtime_acquire_timeout* = 5.0) it's by default decreased by Trinidad to 5 seconds (JRuby-Rack default is 10 seconds) and is the timeout a request will wait for a runtime from the pool to become available processing the request (assuming all runtimes from the pool are busy).

### DB Connections

It's important to understand what `ActiveRecord`'s built-in database connection pooling does and thus how it's to be configured under JRuby. As JRuby can utilize multiple-threads in a single-process, in a DB "heavy" application setting the pool low might lower your throughput.

* If you're application is running `threadsafe!` you will most likely need to increase the pool settings under your environment's *database.yml* key or alternatively you can configure an external database pool (and thus remove the pool setting from the configuration).

* If you're not running `threadsafe!` you (most-likely) won't need connection pooling for your runtimes (each runtime has an isolated version of your application code loaded and thus a separate pool as well) - simply set the pool setting "low" in your *database.yml* e.g. :
```yaml
# ...
production:
  adapter: mysql
  database: sample
  username: root
  reconnect: false
  # pool: 5 # default
```

* Database connections are best managed externally to your application, as pooling is a domain outside of your application - you only care to get a connection when you need one. There are several advantages to using an external pool over the Rails built-in AR pool :

 * same logic applies no matter if you do use pooling or not
 * no need to throw away and rebuild the pool when application gets redeployed (potentially faster redeploys)
 * database connection pools can be shared by multiple apps running within the same process
 * external pools have usually better fine tuning configuration options
```yaml
# config/database.yml
<% if defined? $servlet_context %>
production:
  adapter: postgresql
  jndi: java:/comp/env/jdbc/SampleDB
  pool: 100 # AR can not be disabled
<% else %>
production:
  adapter: postgresql
  encoding: utf8
  database: sample
  username: sample
  password: secret
<% end %>
```
```yaml
# config/trinidad.yml
---
  threadsafe: true
  address: 0.0.0.0
  # ...
  extensions:
    postgresql_dbpool:
      jndi: 'jdbc/SampleDB'
      url: 'localhost:5432/sample'
      username: sample
      password: secret
      #maxActive: 50  # max nodes actives
      #maxIdle:   10  # max nodes idles
      #maxWait: 10000 # max nodes waiting
```
```ruby
# Gemfile
# ...
platform :jruby do
  gem 'trinidad', :require => false
  gem 'trinidad_postgresql_dbpool_extension', :require => false
end
```