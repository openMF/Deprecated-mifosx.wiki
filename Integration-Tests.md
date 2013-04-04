**NEED OF INTEGRATION TEST :**

Integration Tests covers most of the application and do high value tests that are end to end.
i.e. loan disbursal could check many different aspects
These integration tests hits platform with API calls which hit common high-value parts, which test the server like a black box. 
If these 9/10 tests run fine, we can have good level of confidence this platform is working. Once this safety net is place can go through more granular unit testing.

Since UI is still in flux,we wrote tests to API to that do post/get to server. 

***

**WHERE WILL I FIND INTEGRATION TESTS :**

You'll find all the integration tests placed in the following folder :

_**/mifosng-provider/src/integrationTest/java/org.mifosplatform.integrationtests/**_

***

**RUNNING THE INTEGRATION TEST :**

For running the integration test, run the following command from the terminal:

_**gradle integrationTest**_

***

**TESTING TECH STACK :**

We are using **REST ASSURED** library for writing the integration tests.(https://code.google.com/p/rest-assured/)


***

**VIEWING THE TEST REPORTS:**

You can see the test reports in the following file:

**/mifosng-provider/build/reports/tests/index.html** 
 