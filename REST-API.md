This extension adds a REST API to manage applications deployed. 
Right now the API only supports XML format.

The entry point is the applications URL, we'll get the list of all applications managed doing a **GET** to `http://example.com/sandox/apps.xml`:
```
<applications>
  <application>
    <name>example</name>
    <available>true</available>
    <link href='/sandbox/apps/example/start.xml' rel='start' />
    <link href='/sandbox/apps/example/stop.xml' rel='stop' />
    <link href='/sandbox/apps/example/restart.xml' rel='restart' />
    <context-parameters>
      <parameter name='jruby.min.runtimes' value='1'></parameter>
      <parameter name='rails.root' value='/'></parameter>
      <parameter name='rails.env' value='development'></parameter>
      <parameter name='jruby.initial.runtimes' value='1'></parameter>
      <parameter name='jruby.max.runtimes' value='5'></parameter>
      <parameter name='public.root' value='/public'></parameter>
    </context-parameters>
  <application>
<applications>
```

If we send a **POST** to `http://example.com/sandbox/apps/example/stop.xml` Trinidad will stop the application "Example" thus changing the "available" state:
```
<application>
  <name>example</name>
  <available>false</available>
  <link href='/sandbox/apps/example/start.xml' rel='start' />
  <link href='/sandbox/apps/example/stop.xml' rel='stop' />
  <link href='/sandbox/apps/example/restart.xml' rel='restart' />
  <context-parameters>
    <parameter name='jruby.min.runtimes' value='1'></parameter>
    <parameter name='rails.root' value='/'></parameter>
    <parameter name='rails.env' value='development'></parameter>
    <parameter name='jruby.initial.runtimes' value='1'></parameter>
    <parameter name='jruby.max.runtimes' value='5'></parameter>
    <parameter name='public.root' value='/public'></parameter>
  </context-parameters>
<application>
```