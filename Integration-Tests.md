### The Need for Integration Tests

Integration Tests covers most common, and high value end to end scenarios. For instance: loan disbursal integration test could check many different aspects of the system right from client creation, to loan creation, disbursal, Principal & Interest calculations, and approval workflow for loans. 
 
Our aim is to have a low number (8-10) of high-value, high-coverage integration tests, so that we can have good level of confidence that MifosX platform is working fine. These integration tests hit the platform with REST API calls and treat the server as a black box. 

Sample scenarios for loan functionality are documented here: https://mifosforge.jira.com/wiki/display/MIFOSX/Integration+Test+Scenarios

We are using [REST_Assured](https://code.google.com/p/rest-assured/) library for writing the integration tests.

***

### Where Can you find the Integration Tests for MifosX

You'll find all the integration tests placed in the following folder :

`/mifosng-provider/src/integrationTest`

***

### Running the Integration Tests

Run the following command from the terminal. This command will start tomcat in daemon mode and execute all integration tests:

`gradle integrationTest`

You can see the test reports in the following file:

`/mifosng-provider/build/reports/tests/index.html`

 