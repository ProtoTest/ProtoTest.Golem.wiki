=====

See the [API Documentation](http://prototest.github.io/ProtoTest.Golem/doc/html/annotated.html) for available classes in Golem.

### Test with WebDriver
* [The "Element" class](http://prototest.github.io/ProtoTest.Golem/doc/html/class_proto_test_1_1_golem_1_1_web_driver_1_1_element.html) provides methods for manipulating Selenium-WebDriver (browser tests).
* Your test suite should be an MBunit style class that implements [WebDriverTestBase](http://prototest.github.io/ProtoTest.Golem/doc/html/class_proto_test_1_1_golem_1_1_web_driver_1_1_web_driver_test_base.html).

### Test with Appium
* [The "TouchCommands" class](http://prototest.github.io/ProtoTest.Golem/doc/html/class_proto_test_1_1_golem_1_1_appium_1_1_appium_touch_commands.html) provides methods for manipulating Appium (native/hybrid app tests).
* Your test suite should implement [AppiumTestBase](http://prototest.github.io/ProtoTest.Golem/doc/html/class_proto_test_1_1_golem_1_1_appium_1_1_appium_test_base.html).


### Test a RESTful API
* See the [REST package](http://prototest.github.io/ProtoTest.Golem/doc/html/namespace_proto_test_1_1_golem_1_1_rest.html) for available REST helper classes.
* RESTful API test suites should implement [RestTestBase](http://prototest.github.io/ProtoTest.Golem/doc/html/class_proto_test_1_1_golem_1_1_rest_1_1_rest_test_base.html).

=====