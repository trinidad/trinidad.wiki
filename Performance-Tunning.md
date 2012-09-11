## Scaling Up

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
