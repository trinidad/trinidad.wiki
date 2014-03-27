## JAVA_OPTS

The `JAVA_OPTS` environment variable is picked up every time a Java application is launched, thus might be used to tune JRuby applications such as running the Trinidad server as well. Settings specified in `JAVA_OPTS` can also be set using `JRUBY_OPTS` just use the **-J** prefix e.g. `JAVA_OPTS="-Xmx1500M"` might be set using `JRUBY_OPTS="-J-Xmx1500M"`

Tuning JVM options is very individual and should be based on application size and requirements, the configuration presented here my serve as a good starting point but it's certainly not universal for everyone. Most of these options assume OpenJDK / OracleJDK 6-7 :

* `-server` (`JRUBY_OPTS="--server"`) with HotSpot it's best to use the Server VM for "server-side" applications

* `-Djava.awt.headless=true` (`JRUBY_OPTS="--headless"`) often there's no window-toolkit necessary for serving requests

* `-Xss1248k` JRuby sets the thread stack size at 2048k, unless you're running `bundle install` from within the server you won't need it that high

* `-XX:CompileThreshold=10000` sometimes it makes sense to tune this down a bit for faster JIT compilation of Java's hot methods

* `-XX:+UseCompressedOops` (for 64-bit Java installation) compresses pointers which usually improves performance a bit

### Memory

**NOTE:** PermSize setting will no longer apply when using Java 8, since a separate perm-gen no longer exists.

* `-Xmx1000m` maximum heap memory size - this is were all the objects live and it's not unusual to set it in giga-bytes (e.g. 2g)

* `-XX:MaxPermSize=300M` default is 64M but JRuby is likely increasing this one, for zero down-time redeploys you probably want to set this high enough to hold your application's classes loaded twice

### Re-Deploys

For re-deploys one should make sure the JVM enables class unloading - otherwise perm-gen might get full as not all GCs collect garbage there by default. This is specially true with Java 6, you should use :

* `-XX:+UseConcMarkSweepGC -XX:+CMSClassUnloadingEnabled`

* `-XX:+UseCodeCacheFlushing -XX:ReservedCodeCacheSize=80m` (optional) if you run into code-cache size getting full errors

### GC Low Level

for the hard-core: `JAVA_OPTS="-verbose:gc -Xloggc:${HOME}/logs/gc.log -XX:+PrintGCDetails -XX:+PrintGCTimeStamps"`

## JRUBY_OPTS

* `-Xcext.enabled=false` C-extensions might just be a JVM's nightmare

* `-Xcompile.mode=FORCE` if you're really into compiling down all .rb to Java byte-code (use with caution will eat up a lot of perm-gen memory)

* `-Xreify.classes=true` useful for easier Ruby classes identification when using a Java tool such as VisualVM
