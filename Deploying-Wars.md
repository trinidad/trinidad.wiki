Trinidad being built upon [Tomcat](http://tomcat.apache.org/) supports deploying plain-old Java .war files, which are self contained Java wep applications.

**NOTE:** It is not recommended to deploy [Warbler](https://github.com/jruby/warbler) packaged JRuby on Rails/Rack applications as packaged .war files on Trinidad as they package up JRuby in the archive while Trinidad uses the installed JRuby.

## Deployment Sample

As a (Java) web application we're going to use the "Pet Clinic" sample built using [Grails](http://grails.org/) (a.k.a. Grails on Trinidad/JRuby to keep it "really" cool). Do not worry you won't need to install Groovy or Grails.

* checkout the application from https://github.com/grails-samples/grails-petclinic (you might download master as a [zip](https://github.com/grails-samples/grails-petclinic/archive/master.zip) as well)
* run `./grailsw run-app` from the application root (extracted zip root) ... this might take a while ... make a tea (this is *TDD*)
* check that your application works by looking at [http://localhost:8080/petclinic](http://localhost:8080/petclinic) (command line should have prompted you)

**NOTE:** of course it would not have been a Java framework sample.war if it worked out of the box, since it uses Grails 2.1.1 which had a [critical bug](http://jira.grails.org/browse/GRAILS-9422?page=com.atlassian.jira.plugin.system.issuetabpanels:worklog-tabpanel) we shall first make sure to use (downgrade) a working version - edit *application.properties* and change the first line to **app.grails.version=2.1.0**

* now package it up as .war for production using: `./grailsw war` (could take a few secs - check if your tea is ready)
* finally the hard part: copy the "petclinic.war" file into your (configured) Trinidad app base directory and (optionally) configure e.g. in *trinidad.yml* : 
```yaml
---
  port: 3000
  app_base: <%= File.expand_path('..') %> # e.g. 'webapps'
  web_apps:
    # assuming there's a rails/rack app at current directory
    default: # http://localhost:3000/
      root_dir: <%= Dir.pwd %> # assuming pwd is a Rails app
      jruby_compat_version: 1.9
      extensions:
        sqlite_dbpool:
          jndi: jdbc/ProductionDB
          url: <%= File.expand_path('db/production.sqlite3') %>
          maxActive: 10
          maxIdle: 5
          maxWait: 5000
    grails:
      root_dir: petclinic-0.1.war # assuming relative to app_base
      context_path: /pet-clinic # http://localhost:3000/pet-clinic
```
* ... and so they lived happily  side-by-side until the universe decided to start over again :
```
deploying application from /home/kares/workspace/examples/rails32 as /
deploying application from /home/kares/workspace/examples/app_base/petclinic-0.1.war as /pet-clinic
Initializing ProtocolHandler ["http-bio-3000"]
No Spring WebApplicationInitializer types detected on classpath
Initializing Spring root WebApplicationContext
Creation of SecureRandom instance for session ID generation using [SHA1PRNG] took [3,426] milliseconds.
Initializing Spring FrameworkServlet 'grails'
jruby 1.6.8 (ruby-1.9.2-p312) (2012-09-18 1772b40) (Java HotSpot(TM) Client VM 1.6.0_37) [linux-i386-java]
using a shared (threadsafe!) runtime
Connecting to database specified by database.yml
Starting ProtocolHandler ["http-bio-3000"]
Initializing Spring FrameworkServlet 'gsp'
GSP servlet initialized
```