_Note: This QA debugging wiki can be modified by anyone for improvement._

## QA debugging process
1. Review the details of the issue in the project. Review it's title, description and specifications
2. Provide a QA debugging estimate for the issue
3. Update the schedule plan of the issue
4. Create test plan and test scenarios for the issue.
5. Review the development updates of the issue
5. Test the issue with the test scenarios.
6. If bugs are encountered with the test scenarios of the test, do the following steps:<br>
_a. Confirm the reproducibility of the bug. <br>_
_b. Search if the bug is already reported in the issues of the project. <br>_
_c. If the bug is not reported, prepare the test evidence of the bug. <br>_
_d. Upload the test evidence with the following folder and file hierarchy in the test evidence folder: {module folder of the project} / {issue number} / {environment (develop or staging)} / {test evidence file}. AXIS test evidence folder: [https://app.box.com/folder/105495458707](https://app.box.com/folder/105495458707) <br>_
_e. Create an epic issue for the bug in "Request in review / estimate" column of the AXIS project in ZenHub. Put a descriptive title of the bug in the title text box. Use the Epic template on the Template dropdown. Fill up the title with the {Module} | {title} format. Fill-up the description template. Label the epic with the "Dev" label. Create an issue in "Request in review / estimate" column and use the issue template on the Template dropdown. Fill up the title with the {Module} | {title} format. Fill-up the description template. Add the dev issue to the dev epic. Create a QA epic in "Request in review / estimate" column with the same content as the dev epic and label with the "QA" label. Create a QA issue in "Request in review / estimate" column with the same content as the dev issue and label with the "QA" label. Assign the QA issue to your name. Add the QA issue to the QA epic. <br>_
_f. Update the issue of the test with the test results and tag the issue of the bug, attach the test evidence in the comment, then put @mentions to @writerity-watanabe @trd-itamura @katsumok-morishita @trd-hitomi and @mentions to project teammates. <br>_
_g. Proceed to Step 10. <br>_
8. If no bugs are encountered with the test scenarios of the test, do the following steps: <br>
_a. Prepare the test evidence. <br>_
_b. Upload the test evidence with the following folder and file hierarchy in the test evidence folder: {module folder of the project} / {issue number} / {environment (develop or staging)} / {test evidence file}. <br>_
_c. Update the issue with the test results, attach the test evidence in the comment, then put @mentions to @writerity-watanabe @trd-itamura @@trd-hitomi @katsumok-morishita and @mentions to project teammates.<br>_


## Test data files:
Supported, unsupported, just over 100MB, multiple files with total size of over 1 GB and more uploaded files: https://app.box.com/folder/128038720061 <br>
Big files: https://app.box.com/folder/106034489704

## MySQL Workbench DB server connection setup:

**SSH Host:** 18.177.21.31<br>
**SSH User:** ec2-user

**MySQL Host:** eosdevelopdb-develop-instance.ccvgmjummgmc.ap-northeast-1.rds.amazonaws.com

**Username:** admin<br>
**Password:** _Please ask your manager for the password_

**default schema:** eosdevelopdb

## AXIS test level accounts:
https://docs.google.com/spreadsheets/d/1iKWMxckMdkxdegPfVrQ1Guh1pnwT1DvcUW4fPjNb4HA/edit#gid=97303715

## Postman Collaboration presented by Warren

Steps:
<ol type="1">
<li> Create workspace </li>
<li> Create collection </li>
<li> Create folder inside collection: </li>
<li> Create Postman requests inside folder: </li>
<ol type="a">
<li> POST Request TOKEN </li>
<li> GET Project API Export API Request </li>
</ol>

<li> Create variables in Environments </li>

Example: <br>
Create token variables with values

<li> Call variable inside two curly braces in values of data in the request </li>

Example: Headers Authorization key value <br>
<pre> Bearer{{variablename}} </pre>

<li> Create test assertions in Tests tab of request to assert request: </li>

Example: Assert request to contain specific Project ID <br> <br>
<pre>
pm.test("Body matches string", function() {
pm.expect(pm.response.text()).to.include(9247);
});
</pre>

<li> Invite people to workspace </li>
<li> Invited people can now run the shared Postman request in the workspace </li>
</ol>

Note:
- Test assertions can be found in Postman "Writing tests" documentation: https://learning.postman.com/docs/writing-scripts/test-scripts/. Asserting data are documented like asserting data in response body, headers, response times, etc...
- Postman tests are like Cypress tests where you can chain assertions.

## Check Composer Library Vulnerabilities

Note: Procedure to test: Please download the file provided in the link. <br>
https://drive.google.com/file/d/1v811aafkjkpqUREXrbLFVPmxFSjUYDhI/view?usp=sharing

**Steps:**<br>

1. Place the file inside eos/laravel<br>

**file-name.run.** (local-php-security-checker )<br>
* First, open the Terminal, then mark the file as executable with the chmod command. <br>
* chmod +x file-name.run.<br>
* ./file-name.run.<br>
* sudo ./file-name.run. <be>

2. run the command ./local-php-security-checker <br>
3. run composer update <br>

**Get Brach**<br>
* cd ..<br>
* git fetch && git checkout branchnamexx<br>
* afte pullout branch<br>
* next<br>
* cd laravel<br>
* enter<be>

4.run the command ./local-php-security-checker </br>

![](file:///home/trd-admin/Pictures/1.png)


































































