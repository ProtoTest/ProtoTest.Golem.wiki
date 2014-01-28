# Golem.Rest
Golem includes an API built to execute and validate REST requests.  It is built on top of RestSharp, and all rest sharp objects are available in the test.  It uses a BDD-style syntax: Given, When, Then.  This allows our tests to explicitly state which parts we are actually testing, and which parts are merely needed for set up.  Additional methods can be added to the Given/When/Then classes using C# Extensions, or overriding the classes.  

# The Verbs:
## Given :
The Given object contains function to set all request information: the Url, Verb, Headers and Body can all be set.  
## When : 
The When object contains methods that will physically call the Service we are testing. 
## Then : 
The Then object contains methods for dealing with the response.  It contains methods to get data out of the response, as well as methods to verify the response was correct.  

# Example : 
`    internal class Tests : RestTestBase
    {
        [Test]
        public void TestGetStringFromBody()
        {
            string id = Given.Domain("http://www.thomas-bayer.com")
                .When.Get("/sqlrest/CUSTOMER")
                .Then.GetStringFromBody("//CUSTOMER[10]/text()");

            Given.Domain("http://www.thomas-bayer.com")
                .When.Get("/sqlrest/CUSTOMER/" + id)
                .Then.Verify().BodyContainsText("<ID>" + id + "</ID>");
        }
    }
`






