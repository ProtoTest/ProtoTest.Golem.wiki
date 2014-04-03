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
```C# 
<add key="DegreeOfParallelism" value="5" />
```

And now our code.  This example just runs 5 copies of the same test simultaneously : 
```C#
[Test, Parallelizable,ThreadedRepeat(5)]
        public void TestThreadedRepeat()
        {
          OpenPage<GoogleHomePage>("http://www.google.com");
          Assert.AreEqual(testDataCollection.Count,5);
        }
```

###HTTP Proxy
Golem includes a HTTP proxy, BrowserMob.  It uses this proxy to capture HTTP traffic, and includes the .har file in the report.  It also includes various methods for validating HTTP traffic.  This is useful for testing services like Omniture or Google Analytics 
The proxy can be turned on using the following options : 
```C#
<add key="StartProxy" value="True" />
<add key="UseProxy" value="True" />
```
The ports can be configured as such : 

```C#
<add key="ProxyPort" value="18881" />
<add key="ProxyServerPort" value="18880" />
```

Traffic can be validated using the 'proxy' object's 'VerifyRequestMade' method included in the test : 
```C#
proxy.VerifyRequestMade("http://www.google.com/");
```

Or it can be gotten using the "FilterEntries" method : 
```C#
var entries = proxy.FilterEntries("www.google.com");
```
Full code example available in the Tests folder.

###Verifications and Waiting
Golem includes the ability to perform Waits and Verifications.  The two are identical, except that a Wait that fails will terminate the test, and a Verification will be logged with a screenshot and the test will continue.  This allows multiple errors to be logged for a single run.  By default, Golem will wait for an amount of time equal to the Config setting ElementTimeoutSec.  

A custom Verification can be added using the TestBase.AddVerificationError() method.  If no image is passed in a new screenshot will be taken.  
```C#
 TestBase.AddVerificationError("This is a failure message");
```
In addition verifications can be done using the driver object : 
```C#
driver.VerifyElementVisible(By.Name("q"));
driver.WaitForPresent(By.Id("id"));
```
Or using the IWebDriver extensions : 
```C#
driver.findElement(By.Name("q")).Verify().Visible();
```
Or using an Element;
```C#
 searchField.Verify().Value(searchTerm);
```

The verification can even wait for a given amount of time : 
```C#
 searchField.Verify(30).Visible();
```
The Verify() and WaitUntil() methods can be chained together:
```C#
 searchField.WaitUntil(30).Visible().Verify.Value(searchTerm).Click()
```

If the test should terminate, WaitUntil() can be used in place of Verify()
```C#
 searchField.WaitUntil(30).Visible();
```

###Image Validations (Beta)
Golem includes the ability to perform image based validations.  For simplicity, the functionality is built into the Element class.  Golem handles capturing, storing, and updating the images.  If no image is found on the local system, it will automatically store the live image on the next run.  In addition, all images can be updated using a Config value.  The images are saved on the filesystem using the element name, so it should be unique.  During runtime the new image is automatically scaled, so the image comparisons should work even when compared against an image of a different resolution, or rendered using a different browser or font.  
```C#
Element searchField = new Element("SearchButton",By.Name("q"));
searchField.Verify().Image();
```
Image validations are configurable as follows : 
```C#
<add key="UpdateImages" value="True" />
<add key="Fuzziness" value="50" />
<add key="Accuracy" value=".01" />
```
The image is analyzed in 256 sections.  Fuzziness is the difference each section can have.  Accuracy is the percentage of sections that can fail.   Each image failure should highlight the sections that don't match.  If a specific image needs to be tweaked, the fuzziness/accuracy parameters can be passed in : 
```C#
searchField.Verify().Image(70,.05);
```

###Slowing down the tests
If you want to slow down the rate of test execution, a sleep can be performed between each driver command : 
```C#
<add key="CommandDelayMs" value="500" />
```

###Data Driven Testing
MbUnit contains a number of data driven testing attributes.  This allows us to repeat any [Test] for a wide range of data permutations.  When using these attributes, remember each test will be repeated in its entirety, so make sure to return to the original state at the end of each test.  

Code examples of data driven tests are in the /Tests/TestDDT.cs file.  

If I want to repeat a test multiple times, and the data can be hard-coded into my class, I can use [Row(param1, param2, etc] attribute.  The Row() method can include as many parameters as I want, and each is passed into the test method through a parameter.  
```C#
[Row("Selenium","Selenium - Web Browser Automation")]
[Row("ProtoTest", "ProtoTest « Beyond Bugs")]
[Row("WebDriver", "Selenium - Web Browser Automation")]
[Test]
public void TestRowData(string term, string result)
{
   OpenPage<GoogleHomePage>("http://www.google.com/").SearchFor(term).VerifyResult(result);
}
```

However if the test data set is very large, or if it needs to be maintained outside of the code we need to use a Csv or Xml file.  The [CsvData] works the same as a Row, except that we pass in the location of the file.  The test method must include a parameter for each column, and the test is automatically repeated once for each row in the file.  Please note the file path is relative, this means that my .csv file must be copied to the output directory on build.  Edit the file's properties and mark it to copy to output directory.  
```C#
[CsvData(FilePath = ".\\Tests\\Data\\Data.csv", HasHeader = true)]
[Test]
public void TestCSV(string term, string result)
{
    OpenPage<GoogleHomePage>("http://www.google.com/").SearchFor(term).VerifyResult(result);
}
```

The XmlData attribute works very similarly to the CsvData.  Our test method contains parameters, just as before.  However because an Xml Document can have any format we want, we need to tell it what nodes to repeat on.  We do this using an xpath expression.  The tests will automatically repeat once for each item that matches the xpath.  In addition, we have to tell it what parts of the Xml document get passed into each parameter.  We do this using the @Bind attribute.  
Using this Xml File : 
```C#
<Searches>
  <Search term="Selenium" result="Selenium - Web Browser Automation"/>
  <Search term="prototest" result="ProtoTest « Beyond Bugs"/>
</Searches>
```
This test will repeat twice, once per Search node.
```C#
[XmlData("//Search",FilePath = ".\\Tests\\Data\\SearchData.xml")]
[Test]
public void TestXml([Bind("@term")]string search, [Bind("@result")]string result)
{
     OpenPage<GoogleHomePage>("http://www.google.com/").SearchFor(search).VerifyResult(result);
}
```

The last option for DDT is to use a [Factory].  A Factory is another method, that returns a list of items.  This list could be anything we want, including a complex object.  If a factory is used on a test method, the test will be repeated once per item in the list.  If a Factory is used on a class property the entire class will be repeated once per item.  

In this example I define a class called Search.  I use this just to store data.  
```C#
public class Search
{
   public string term;
   public string result;
}
```

Now I define my test method, and tell it that i'm using a method called GetDataList().  The GetDataList method returns a list of Search classes, passed into the parameter, and the test is repeated once each. 
```C# 
[Test,Factory("GetDataList")]
 public void TestFactory(Search search)
 {
    OpenPage<GoogleHomePage>("http://www.google.com/").SearchFor(search.term).VerifyResult(search.result);
 }
```

Here is my Factory method that gets called.  It returns a list of two Search classes.  
```C#
public List<Search> GetDataList()
{
   List<Search> searches = new List<Search>();
   searches.Add(new Search() { term = "WebDriver", result = "Selenium WebDriver" });
   searches.Add(new Search() { term = "Appium", result = "Appium: Mobile App Automation Made Awesome." });
   return searches;
}
```
