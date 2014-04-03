###Running Multiple Browsers
In your App.Config you can set as many browsers as you want.  All Tests will be repeated once per key that contains BrowserX.  
```C#
<add key="Browser1" value="Firefox"/>
<add key="Browser2" value="Chrome"/>
<add key="Browser3" value="IE"/>
<add key="Browser4" value="Firefox"/>
```

###Parallel Tests
Multiple tests can be executed simultaneously using the [Parallelizable] attribute in MbUnit.  Each test will automatically be spun up in a separate thread, with one driver each.  The framework handles all this for you, use the driver class or Elements as normal.  Use the [DependsOn("TestName")] attribute to order test execution.  
The number of simultaneous threads must be set in the config.  I don't recommend going over 5 when running locally : 
In the App.Config :
```C# <add key="DegreeOfParallelism" value="5" />```

###HTTP Proxy
Golem includes a HTTP proxy, BrowserMob.  It uses this proxy to capture HTTP traffic, and includes the .har file in the report.  It also includes various methods for validating HTTP traffic.  This is useful for testing services like Omniture or Google Analytics 
```C#

```

