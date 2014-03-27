Trinidad allows for customizations for some of it's Java parts and defaults.
Since it's built upon [Tomcat 7.x](http://tomcat.apache.org/tomcat-7.0-doc/) a Java Servlet 3.0 Container, the following might require some understanding of at least the [Servlet API](http://www.oracle.com/technetwork/java/index-jsp-135475.html).

<a name="configuration">
## Configuration

The configuration template presented in [Advanced Configuration](Advanced-Configuration) already provides us with a way to turn Java parameters, but there's actually more and the template ain't complete. 

* [Rack Servlet](#rack_servlet)
* [Default Servlet](#default_servlet) (serving static assets)
* [JSP Support](#jsp_support)

<a name="rack_servlet">
### Rack Servlet

Trinidad built upon [JRuby-Rack](https://github.com/jruby/jruby-rack) needs to configure an entry point for every application deployed so that requests are correctly routed into the Rack / Rails runtime.
To do this it sets up a servlet provided to handle all requests (mapping `/*`). Here's how it might look like if it were configured using the "usual" (Java Servlet) way in a *web.xml* file called deployment descriptor :
```xml
<web-app>
  <servlet>
    <servlet-name>rack</servlet-name>
    <servlet-class>org.jruby.rack.RackServlet</servlet-class>
  </servlet>
  <servlet-mapping>
    <servlet-name>rack</servlet-name>
    <url-pattern>/*</url-pattern>
  </servlet-mapping>
</web-app>
```

It's similar to a Rails **routes.rb** file (although it might seem less powerful), it is the standard for every Java web framework and application frameworks might do their own internal routing (just like Rails does) but still need to map a piece of their code as an entry point in this "meta" routing configuration file. And since JRuby-Rack might be considered yet another Java web framework (that happens to run Ruby on Rails applications) it needs an entry point specified.

**WARNING:**: Further configuration samples won't go into detail explaining every piece and as already noted will assume understanding of the Java Servlet terminology basics.

The default setup for the `RackServlet` might be changed in Trinidad's configuration :

```yaml
---
  port: 3000  # port where Trinidad is running
  #
  # These can be specified (and thus overriden) per web-application :
  #
  #java_lib: lib/java # directory where libraries packed as jars can be found
  #java_classes: lib/java/classes # directory where compiled java classes can be found
  rack_servlet:
    class: org.sample.rack.CustomRackServlet
    mapping: /*
    init_params:
      debug: true
```
This will change the "rack" servlet class being responsible to route to the Ruby application (in does not have to inherit from `org.jruby.rack.RackServlet`). Than there's a mapping for the servlet, you can specify multiple mappings if you need to using the YAML list syntax. And optinally some init paramaters might be configured which are going to be used to initialize the servlet (this is once again a Servlet API memento - since you specify a class and the container creates an instance of the servlet init params provide you with a way to tune the instance before it gets handling requests).

Alternatively you can set this up in a *config/web.xml* but to let Trinidad know that it does not need to setup the `RackServlet` (there might be multiple unrelated servlets configured in a descriptor) you should name such a servlet **"rack"** e.g. the above is similar to the following snippet :

```xml
  <servlet>
    <servlet-name>rack</servlet-name> <!-- ! naming convention ! -->
    <servlet-class>org.sample.rack.CustomRackServlet</servlet-class>
    <init-param> 
      <param-name>debug</param-name>
      <param-value>true</param-value>
    </init-param>
  </servlet>
  <servlet-mapping>
    <servlet-name>rack</servlet-name>
    <url-pattern>/*</url-pattern>
  </servlet-mapping>
```

Since JRuby-Rack supports the filter mode as well, you can configure the filter and Trinidad will not set-up a "rack" servlet in such case either : 

```xml
  <filter>
    <filter-name>rack</filter-name>
    <filter-class>org.jruby.rack.RackFilter</filter-class>
    <!-- optional filter configuration init-params : -->
    <init-param> 
      <param-name>resetUnhandledResponse</param-name>
      <param-value>true</param-value> <!-- true (default), false or buffer -->
    </init-param>
    <init-param> 
      <param-name>addsHtmlToPathInfo</param-name>
      <param-value>true</param-value> <!-- true (default), false -->
    </init-param>
    <init-param> 
      <param-name>verifiesHtmlResource</param-name>
      <param-value>false</param-value> <!-- true, false (default) -->
    </init-param>
  </filter>
  <filter-mapping>
    <filter-name>rack</filter-name>
    <url-pattern>/*</url-pattern>
  </filter-mapping>
```

Yet again if you do use a custom filter class to do a similar job as `RackFilter` you simply name it as **"rack"** and Trinidad assumes there's no need for a rack servlet to be configured.

<a name="default_servlet">
### Default Servlet

Tomcat provides a default servlet mapped to the application root for every deployed app, this servlet is also responsible for [serving (static) assets](/trinidad/trinidad/wiki/Serving-Assets) - all requests (unless matched by a specific mapping) are first rooted to the default **/** mapping and if handled are not rooted elsewhere. Besides the `DefaultServlet` is capable of acting as an "asset" consumer (handled PUT/DELETE requests with files) if configured so.

The default `DefaultServlet` configuration is left as is for all apps but since Rack applications usually contain a *public* directory to be mapped to the root path when static files are requested, Trinidad uses a custom-class to accomplish this, here's how the configuration looks like by default (even if nothing is specified) :

```ruby
Trinidad.configure do |config|
  # ...
  config[:default_servlet] = {
    :class => 'rb.trinidad.servlets.DefaultServlet',
    :mapping => [ '/' ]
    :load_on_startup => 1
  }
  # you can even set a servlet instance when using the Ruby 
  # configuration (will be assumed to be configured already) :
  #config[:default_servlet] = org.sample.MyDefaultServlet.new
end
```
Just like previously with the **rack_servlet** configuration you can tune this as you wish (assuming you do understand what is that you're doing :)) or you might preferably add supported init parameters to tune the servlet, for example to get debugging (about asset serving) in the logs :
```yaml
---
  # ...
  default_servlet:
    init_params:
      debug: 1
```

<a name="jsp_servlet">
<a name="jsp_support">
### JSP Support

[JSP](http://en.wikipedia.org/wiki/JavaServer_Pages#Syntax) is a technology similar to ERB in Java land. However, most framework invented their own view layer thus it's not used that much as one might expect, still it's a pretty useful concept to write "scripted" Java pages since they're compiled to Java classes and usually provide exceptional performance (once compiled). Since one can obtain the Java request and response objects using `env['java.servlet_request']` and `env['java.servlet_response']` in a Rack app deployed to Trinidad it's possible to use those to forward or include to a .jsp page (e.g. using `servlet_request.getRequestDispatcher(path).forward(servlet_request, servlet_response)`).

There's even short-cuts provided as (rack) request extensions :

```ruby
request.forward_to('/path/mapped/to/jsp') # forwards to a JSP (or servlet)
request.render('/path/mapped/to/jsp') # "renders" the response from a JSP
```

But to use JSPs you're need to configure it since it's disabled by default (for Rack applications) e.g. in *trinidad.yml* :
```yaml
---
  # ...
  jsp_servlet: true
```

Alternatively you can provide servlet init parameters or specify different mappings than the default ones or even use a custom servlet class in case you need to adapt it, here's a sample (actually the same as what happens by default when you specify simply "true") setup :
```yaml
---
  jsp_servlet:
    class: org.apache.jasper.servlet.JspServlet
    mapping:
      - "*.jsp"
      - "*.jspx"
    load_on_startup: 3
    init_params:
      fork: false
```


**NOTE:** Trinidad does not include a compiler to compile down JSPs into .class files, [Ant](http://tomcat.apache.org/tomcat-7.0-doc/jasper-howto.html) might be used if it's available or (preferably) Eclipse's **ECJ** which ships with Tomcat by default (but is not included to keep Trinidad at bare minimum for Rack/Rails) and provides a high performance batch compiler. Just make sure it's available on the Class-Path e.g.
```ruby
gem 'ecj_jar'
require 'ecj/jar'
ECJ.load_jar
```
or simply auto-load it with Bundler by declaring `gem 'ecj_jar', require: 'ecj/load_jar'`