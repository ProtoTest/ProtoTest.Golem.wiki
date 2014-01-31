=====
### Golem White API
Golem supports creating automated tests for Windows desktop applications written in dotNet.  Golem.White is built using the TestStack.White framework.  Functionality for TestStack.White has been incorporated into Golem.White and Golem.White.Elements.  All the functionality provided by TestStack.White has been ported into Golem.  White tests are supported with the same Template design pattern that the WebDriver module uses.  Groups of functionality is divided into Screen Objects which are used by test objects to evaluate functionality of the application.  

### Screen Objects:
Screen Objects are created by the Automation engineer to combine similar functionality into groups that can easily be accessed by test objects.  Screen Objects consist of locating and manipulating elements such as Textboxes, ComboBoxes and other user interface properties.  Objects in the application being tested can be located using the Windows Development Kit's Inpsect.exe.

Once an object in the application being tested is found and identified it can be added to the screen object class.  Golem.White.Elements must have a **TestStack.White.UIItems.Finders.SearchCriteria** object passed into when the object is instantiated. Additionally, White.Elements can have a parent object passed in as well as a string that will serve as the name of the object.
 
###Example:
```C#
private WhitePanel CrossSectionPanel = new WhitePanel(SearchCriteria.ByAutomationId("CrossSectionViewPane"));
public WhiteCheckBox Nominal = new WhiteCheckBox(SearchCriteria.ByAutomationId("displayOptions1"), CrossSectionPanel);
```

###Example Screen Object
Below you will notice an complete example Screen object for an Open File dialog box.  

```C#
using Gallio.Framework;
using ProtoTest.Golem.White;
using System;
using System.Collections.Generic;
using System.Threading;
using ProtoTest.Golem.White.Elements;
using TestStack.White.UIItems;
using TestStack.White.UIItems.Finders;
using TestStack.White.UIItems.ListBoxItems;
using TestStack.White.UIItems.WindowItems;

namespace Golem.White.ScreenObjects.Example
{
    public class OpenFile_Dialog : BaseScreenObject
    {
        private static WhiteWindow OpenFileWindow = new WhiteWindow(SearchCriteria.ByText("Open"), WhiteTestBase.window, "OpenModal");
        private WhiteButton OpenButton = new WhiteButton(SearchCriteria.ByText("Open"), OpenFileWindow);
        private WhiteButton CancelButton = new WhiteButton(SearchCriteria.ByText("Cancel"), OpenFileWindow);
        private WhiteComboBox FileName = new WhiteComboBox(SearchCriteria.ByText("File name:"), OpenFileWindow);

        public void OpenaFile(String filepathtoOpen)
        {
            FileName.EditableText = filepathtoOpen;
            OpenButton.Click();
            List<Window> activeWindows = WhiteTestBase.app.GetWindows();
            while (activeWindows.Count > 1)
            {
               Thread.Sleep(250);
            }
        }
    }
}
```

### Element Interaction 
White.Elements can be interacted with as users typically would interact with their base element type.  Buttons can be clicked, TextBoxes can be read and set, and tables can be traversed and clicked on.  The actions that can be performed on an element are limited by their type.  

##Test Objects
As mentioned, Windows UI automation tests using Golem.White use the Screen Ojbects created by the engineer to perform the actions needed for the functionality being tested.  Golem.White tests must also contain information to facilitate the starting of the application being tested, as well as identify the main window launched by that application.  

###Test Setup
Each test object needs to set the Config.Settings.whiteSettings.appPath and the WhiteTestBase.window value before a test can be initiated.  This can be handled with MbUnit in the Test object.  Note that the title of the main window, as seen by Inspect.exe, should be used to set up the window in the WhiteTestBase object.

###Example:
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


