=====
### Golem White API
Golem supports creating automated tests for Windows desktop applications written in dotNet.  Golem.White is built using the TestStack.White framework.  Functionality for TestStack.White has been incorporated into Golem.White and Golem.White.Elements.  All the functionality provided by TestStack.White has been ported into Golem.  White tests are supported with the same Template design pattern that the WebDriver module uses.  Groups of functionality is divided into Screen Objects which are used by test objects to evaluate functionality of the application.  

=====

### Element Interaction 
White.Elements can be interacted with as users typically would interact with their base element type.  Buttons can be clicked, TextBoxes can be read and set, and tables can be traversed and clicked on.  The actions that can be performed on an element are limited by their type.  

### Test Objects
As mentioned, Windows UI automation tests using Golem.White use the Screen Ojbects created by the engineer to perform the actions needed for the functionality being tested.  Golem.White tests must also contain information to facilitate the starting of the application being tested, as well as identify the main window launched by that application.  

### Test Setup
Each test object needs to set the Config.Settings.whiteSettings.appPath and the WhiteTestBase.window value before a test can be initiated.  This can be handled with MbUnit in the Test object.  Note that the title of the main window, as seen by Inspect.exe, should be used to set up the window in the WhiteTestBase object.

#### Example:
```C#
[FixtureInitializer]
 public void Setup()
 {
    Config.Settings.whiteSettings.appPath = "C:\\Program Files\\ProtoTest\\AwesomeSauce.exe";
 }

 [SetUp]
 public void setup()
 {
   WhiteTestBase.window = new WhiteWindow("ProtoTest's AwesomeSauce™");
 }
```


