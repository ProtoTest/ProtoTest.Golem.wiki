Golem.Core
 =====

###Event driven C# Framework

Golem is an event-driven test automation framework written in C# utilizing the Gallio/MbUnit testing platform.  It builds on Gallio's reporting capabilities and provides a basis for more flexible testing using the Page Object pattern.  Golem encapsulates the code and best practices most companies need for wrangling enterprise-scale test suites.

Golem test suites are structured as typical unit tests.  Each test is marked with the MbUnit unit [Test] attribute--each Test becomes executable separately by Gallio Icarus or Testdriven.Net.  Additionally, Golem provides a Config class and an App.Config file for greater control of the tests runtime settings. 
Further, since Golem is event-driven, there are a variety of events that get triggered automatically.  In your test class you can define methods that are called when these events are fired.

Golem has three goals: 
-	Simplify the design and coding costs of automation test suites by providing enhanced API’s and an intelligently designed library
-	Define and enforce a standard test structure which facilitates code readability and re-use
-	Provide features that enhance test automation such as diagnostic information (screenshots, HTTP requests, logging, etc.).

####Included Features:
-	Standard app.config file can be used to turn on/off or configure all features.  
-	Page Object design pattern makes tests a BDD style function chain : ```GoToWebPage().LogInWithUser(“GSmith”,”Password”).GoToProfilePage().EditName(“George Smith”).LogOut();```
-	Parallel test execution – Can execute up to 5 instances of a browser on each machine
-	Can run tests locally or on a remote machine
-	Multiple Browser support – Define multiple browsers and each test will run once per browser.
-	Logging of all WebDriver commands 
-	Screenshots on test failure
-	Video Recording on test failure
-	HTTP Traffic recording, metrics, and validations
-	Automatic spell check each page 
-	Log/Track all UI actions (like logging in) including AJAX waiting
-	Appium Support (mobile app automation)
-	Automatically validate pages loaded by defining a list of elements to check for  
-	Event-driven architecture makes customizations easy

###Getting Started With ProtoTest.Golem: 
####Requirements: 
- Visual Studio 2012 for C#
- NuGet 3.7 or later (Comes with VS 2012)
- TestDriven.net Visual Studio plugin 
- GallioBundle 3.4 (https://code.google.com/p/mb-unit/downloads/list)


###Things to know: 
- C# and .Net 4.0
- Built upon Gallio and MbUnit. (gallio.org)  Build the project into a dll, open dll in Gallio Icarus to execute.  
- Multi-threaded support (Parallel test execution)
- Fully configurable programatically or with an App.Config.  Config class reads the App.config and stores all values as properties.  Each value should have a default defined.
- Built on the Page Object Design Pattern.  Page Objects should inherit BasePageObject
- Test class should inherit TestBaseClass, and each test function should be marked with the [Test] attribute.
- You can use MbUnit.Framework.Assert to make assertions.  These will stop the test on failure.
- Supports data driven testing through MbUnit attributes.  
