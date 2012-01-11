Starting from version 1.0 Trinidad allows to deploy Rails applications bundled with Warbler.

Before deploying an application we need to exclude the JRuby runtime and libraries that Warbler provides, so we can remove them from the warble.rb configuration:

<pre><code>config.java_libs.delete_if {|f| f =~ /jruby-(rack|core|stdlib)/}</code></pre>

Then we use the `--apps` option to specify where our war file is and Trinidad should load the application from it:

<pre><code>cp app.war foo/ && trinidad --apps foo</code></pre>

To keep your application log Trinidad explodes the war file into a directory, so the it can be found into `foo/app/WEB-INF/log/production.log` for instance.

## Example Warbler + Trinidad

An example of using warbler to compile a jar with trinidad can be found here: https://github.com/nicksieger/warbler-demos/tree/master/littleapp

## Hot deploy

The hot deploy extension also works with war files, but rather than monitorize a temporary file it keeps the status of the war file. So, if we modify it with new changes Trinidad should load the application again automatically.



