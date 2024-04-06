_Note: Anyone can review, make suggestions, and modify this AXIS Cypress wiki for improvement._
<h2 id="contents"> Table of Contents</h2>
1. <a href="#setup">AXIS Cypress setup steps:</a><br>
2. <a href="#fixture">Data-driven testing with the AXIS develop environment test level accounts:</a><br>
3. <a href="#issue">How to create an AXIS Cypress Issue:</a><br>
4. <a href="#pr">How to create a pull request (PR) for the AXIS Cypress issue:</a><br>
5. <a href="#git">Cypress PR git summary:</a><br>
6. <a href="#review">Cypress PR Review Criteria:</a><br>
7. <a href="#basics">Cypress Automation Testing Basics:</a><br>
8. <a href="#locators"> AXIS page elements locators:</a><br>
9. <a href="#querySelector"> Finding elements using querySelectorAll (tip shared by Lino Galido) </a><br>
<br>
<h2 id="setup"> AXIS Cypress setup steps:</h2>
<code>
<pre>#---------------------
# check versions of
# installed tools
#---------------------


git --version


-> 2.24.3 or higher


node --version


-> 16.4 or higher






#---------------------


# clone github


#---------------------


mkdir ~/cypressBranch


cd ~/cypressBranch


git clone https://github.com/sacdev/eos.git


cd ~/cypressBranch/eos


git checkout cypress


cd ~/cypressBranch/eos/cypress/test


npm install






#---------------------


# create commands


#---------------------


Create new files in folder where your path has (in this example,"~/bin")


type contents (without leading space)


make command files executable according to your OS


#---------------------






(unix, mac user)


~/bin/axis-dev.open






#! /bin/bash


cd ~/cypressBranch/eos/cypress/test


npx cypress open --browser=chrome --config-file cypress.axis-dev.json






~/bin/axis-dev.run






#! /bin/bash


cd ~/cypressBranch/eos/cypress/test


npx cypress run --browser=chrome --spec "integration/axis/$1-*.js"






(windows powershell user)


~/bin/axis-dev.open.bat






cd /Users/YOURID/cypressBranch/eos/cypress/test


npx cypress open --browser=chrome --config-file cypress.axis-dev.json






~/bin/axis-dev.run.bat






cd /Users/YOURID/cypressBranch/eos/cypress/test


npx cypress run --browser=chrome --spec "integration/axis/$1-*.js"


















</pre>


</code>






<h2 id="fixture"> Data-driven testing with the AXIS develop environment test level accounts:</h2>


AXIS test level accounts **users-develop.json** fixtures file in cypress/test/cypress/fixtures folder: <br>






<a href="https://raw.githubusercontent.com/sacdev/eos/cypress/cypress/test/cypress/fixtures/users-develop.json?token=AS6ASP722UO2PSEV3CYQW63AXASS2">https://raw.githubusercontent.com/sacdev/eos/cypress/cypress/test/cypress/fixtures/users-develop.json?token=AS6ASP722UO2PSEV3CYQW63AXASS2


</a>


<br>


<br>


The data in the JSON fixture file will be pulled using the cy.fixture() method in the Cypress test scripts:






<code>


<pre>describe('Automation Test Suite - Fixtures', function () {


//Use the cy.fixture() method to pull data from fixture file


before(function () {


cy.fixture('users-develop').then(function (data) {


//For example to populate the email and password input boxes in the login page with the


// User A / Level0 credentials which is the second set of test data in the JSON file


cy.get("input[id='email']").type(users-develop[1].email);


cy.get("input[id='password']").type(users-develop[1].password)


})


})</pre>


</code>






<a href="#contents">Back to TOC</a>






<h2 id="issue"> How to create an AXIS Cypress Issue:</h2>






1. Navigate to the AXIS Cypress project https://github.com/sacdev/eos/projects/25


2. Add a card in the Backlog column


3. Enter the Cypress issue title


4. Convert the card to an issue


5. Enter on the description textbox the link of the specification.


6. Enter your account name as Assignee in the Assignee section


7. Label issue with the "cypress" label


8. Save the issue






<a href="#contents">Back to TOC</a>






<h2 id="pr"> How to create a pull request (PR) for the AXIS Cypress issue: </h2>






1. Change directory to the cloned eos project folder from the `git clone https://github.com/sacdev/eos.git` command during Cypress setup<br>


$ `cd eos`






2. Get latest update from the repo:<br>


$ `git pull`






3. Change directory to the eos/eos_ld folder and change branch to latest cypress<br>


$ `git checkout -t origin/cypress`






4. Navigate to the eos/cypress/test/integration/development folder and create a folder of the function area of your script using one of the folder names below.


<code><pre>


a. user-register


b. login


c. password-change


d. project-list


e. project-create


f. project-edit


g. project-view


h. project-status-change


i. project-user-change


j. notifications


k. chat-public-room


l. chat-public-room-send-receive-side


m. chat-private-room


n. custom-mail


o. v1.13-test-case


p. v1.14-test-case


</pre></code>






5. Create your Cypress script with a '.js' extension inside the function folder. The filename should be the text in the "Confirmation contents" column in Google sheets but each word (in small letters) should be separated by underscores. For example, if the "Confirmation contents" is "Can search by "label" from the advanced search modal", the filename will be search_by_label_from_advanced_search_modal-spec.js.






6. Code the test in Cypress then save the script.






7. Define that path of your script of your "cypress run --spec" command in the scripts object in your package.json in /cypress/test/package.json






<pre>


scripts: {


test: "cypress run --spec /test/integration/development/login/axis_login-spec.js"


}


</pre>






8. Test your script:<br>


<pre>


a. Change directory to the eos/eos_ld folder and run the following commands:


1. sudo docker-compose up -d --build


2. sudo docker-compose exec workspace bash


3. composer install


4. composer update


5. php artisan migrate


6. php artisan db:seed


7. npm install


8. npm run watch-poll






b. Run web browser and navigate to https://develop.axis-sacbms.com






c. Open a new terminal and change directory to the eos/cypress folder and run:


sudo docker-compose build --no-cache cypress


sudo docker-compose up -d






d. Run the Cypress runner UI test command:


sudo docker-compose build --no-cache cypress`


sudo docker-compose up -d






e. Click your script under the Integration Tests list on the left






f. The test web browser will open then executes the tests in the script. The test result will be displayed on the left pane of the test web browser.


</pre>






9. If the script works as intended, run the script again but in headless mode with the following command `sudo bash exec.sh -e development -i -a`. A video evidence will be generated in the eos/cypress/test/cypress folder with the following folder-file hierarchy: /videos/{testmodule}/{videotestfilename}.mp4.






10. Remove the "--spec /test/integration/development/login/eos_login-spec.js" line in the scripts object in package.json then save the package.json file.






11. Raise your changes to your Cypress repository fork. <br>


$ `git add .`






12. Create a snapshot to your Cypress repository fork with your changes<br>


$ `git commit -m "Put you pull request title here"`






13. Upload your changes to your Cypress repository fork<br>


$ `git push -u origin cypress`






14. Click the Compare & pull request button in GitHub.






15. Change base branch in Github to Cypress






16. A github pull request form will be displayed. Fill the form with these steps


<pre>


a. Start the title with the issue number with a pound sign of the Cypress issue


b. Label the issue with the "cypress" label


c. Enter the Reviewers in the Reviewers section


d. Enter your account name as Assignee in the Assignee section


e. Set project to Cypress in the Projects section


f. Comment with mentions for Hide-san, Morishita-san and Claive: @writerity-watanabe, @katsumok-morishita and @trd-claivealvinacedilla


g. Populate the Corresponding issues, Work description, Specific content/important thing, Note/Concern/Memo, Others information section the description box. Enter None if no information can be provided in the section and N/A if section is not applicable.


h. Enter the Cypress issue number with a pound sign under the "Corresponding issues" section


i. Enter the description of the of the pull request in the "Work description" section


j. Enter the Specific content/important thing section under the Specific content/important thing section.


k. Enter the note/concern/memo under the Note/Concern/Memo


l. Enter the row link of the script of the Cypress Google Sheets under under the Others (Specifications, Article URL..)






AXIS Cypress Google Sheets: https://docs.google.com/spreadsheets/d/1iKWMxckMdkxdegPfVrQ1Guh1pnwT1DvcUW4fPjNb4HA/edit#gid=1792662757


</pre>






17. Click the "Create pull request" button






18. The pull request will appear the bottom of your Cypress issue.






19. Update the File, Function Name, Command, GitHub URL, Progress and Estimate time columns in the Cypress Google sheets.






<h2 id="git"> Cypress PR git summary:</h2>






1. Change directory to the cloned eos project folder from the `git clone https://github.com/sacdev/cfm.git` command during Cypress setup<br>


$ `cd eos`






2. Get latest update from the repo:<br>


$ `git pull`






3. Change directory to the eos/eos_ld folder and change branch to latest cypress<br>


$ `git checkout -t origin/cypress`






4. Make your changes in the clone folder (create the module folder and script file)






5. Raise your changes to your Cypress repository fork <br>


$ `git add .`






6. Create a snapshot of your changes to your Cypress repository fork <br>


$ `git commit -m 'Put your pull request title here'`






7. Upload your changes to your Cypress repository fork <br>


$ `git push origin cypress`






<a href="#contents">Back to TOC</a>






<h2 id="review"> Cypress PR Review Criteria and Process:</h2>






1. Check if Epic, Issue and PR are labeled "Cypress"


2. Check if the PR and issue are assigned to the QA


3. Check if the PR is committed to the Cypress branch


4. Check if the Issue is linked w/ related Epic


5. Check if the code has comments


6. Check if the PR title starts with the issue number and title is correct


7. Check if the issue number link in the Corresponding issues section is correct


8. Check if the folder location of the "Files changed" are correct


9. Check if the Cypress code works for the test


10. Check if the Cypress Google Sheets is updated with all necessary and correct information


11. Click the Review Changes button. Put your approval comment, select the Approve radio button then click Submit Review


12. If you are the final approver, comment, approve then merge the PR. Go to the issue of the PR and move the issue to the "Local Done" column in the Projects section of the issue.






<a href="#contents">Back to TOC</a>






<h2 id="basics">Cypress Automation Testing Basics:</h2>


<h3>Cypress automation testing steps:</h3>


<pre>


1. Open the web app


2. Find the locators and take actions


3. Evaluate the app response


</pre>






Sample test script: Search "Leo Panthera" in Wikipedia.org






Test steps:


1. Visit the page of your app


2. Query Search box and type Leo Panthera


3. Query the Submit button then click


4. Verify search result






The describe() function will let you create a group of tests.






The it() function will let you create tests to control the browser.






Test script:


<pre>


describe('Testing Wikipedia', () => {


it('I can search for content', () => {


// 1. Visit the page of your app


cy.visit('https://www.wikipedia.org');






// 2. Query Search box and type Leo Panthera


cy.get("input[type='search']").type('Leo Panthera');






// 3. Query the Submit button then click


cy.get("button[type='submit']").click();






// 5. Verify search results page heading


cy.contains('Search results');






// 6. Verify search results contain Leo Panthera


cy.contains('Leo Panthera');


});


});


</pre>






<h3>Browser Commands</h3>


<pre>


cy.visit


cy.go("back")


cy.go("forward")
Click on browser's "forward" button
cy.reload


cy.viewport


cy.url


cy.window


cy.title


.scrollIntoView
Scroll element into view
.scrollTo


.clearCookies()
Clears cookies of the webpage
clearLocalStorage() Clears the Local storage of the web page


</pre>






<h3>Element Selection Commands </h3>






<pre>


cy.get


cy.contains


.first


.last


.next


.prev


.parents


.children


.siblings


.closest


.find


<p>


Example:


cy.get("input[name='firstname']")






More examples:






Get Element (returns Cypress Chainer object)


cy.get(â€˜#cssSelector)






Find elements off parent element


cy.get(â€˜#cssSelector).find(â€˜#anotherSelectorâ€™)






Return the first element from array of elements


cy.get('nav listâ€™).first()






Iterate through array of elements


cy.get('nav listâ€™).each(() => {...})






Create alias for element


cy.get('table').find('tr').as('rows') cy.get('@rows').first().click()






Get the element that contains the passed text


cy.get(â€˜buttonâ€™).contains(â€˜Click meâ€™)


</pre>






<h3>Interacting with Elements</h3>






<pre>


.click


.dblclick


.rightclick


.type("foobar")
Type "foobar" into an element
.clear


.check


.uncheck


.focus


.blur


.submit


.trigger(''click")
Trigger any DOM event
.hover


.select


<p>


Examples:


Element interaction command chain






Click an element


cy.get("button[type='submit']").click();






cy.get(â€˜buttonâ€™).contains(â€˜Loginâ€™).click()


cy.get(â€˜buttonâ€™).contains(â€˜Loginâ€™).dblclick()


cy.get(â€˜buttonâ€™).contains(â€˜Loginâ€™).rightclick()






Enter text in an input or text field


cy.get("input[name='firstname']").type('John');






cy.get("input[name='lastname']").type('Cruz');






Select an option from a dropdown


cy.get(â€˜dropdownselectorâ€™).select('user-1')






Trigger an event


cy.get('alink').trigger('mousedown')






Clear text in an input or text field


cy.get(â€˜textfieldâ€™).clear()


</pre>






<h3>.should & Common Chainers assertions</h3>






<pre>


.should


have.class


have.css


be.visible


exist


have.length


have.value


be.checked


contains


not.exist Check if exists


be.enabled Check if enabled


have.value Check value, Example: cy.get('textarea').should('have.value',â€™value is correctâ€™)


have.length Check length , Example: cy.get('li.selected').should('have.length', 3)


<p>


Example:


cy.get('checkboxelementâ€™).should('be.checked')


</pre>






<h3>Context and Hooks</h3>


<pre>


describe


it


before


after


beforeEach


afterEach


</pre>






<h3>Utility Commands </h3>






<pre>


cy.log


cy.fixture


.then( callback )
Work with yeilded subject
.wait


.pause


.then( callback )
Work with yeilded subject
.screenshot


.debug


</pre>






<h3>Interact with a checkbox </h3>






<pre>


cy.get("input[id='profession-1']").check();


cy.get("input[id='profession-1']").uncheck()


</pre>






<pre>


Focus on an element in the DOM


cy.get(â€˜textfieldâ€™).focus()






Blur a focused element


cy.get(â€˜textfieldâ€™).blur()






Force an action even if element may not be actionable


cy.get('button').click({ force: true })






Then


Use the subject yielded from the previous action


cy.get('.nav').then(($nav) => {})






cy.get(â€˜buttonâ€™).then((element) => { assert.include(element.text().toLowerCase(), â€˜loginâ€™) })






cy.wrap(1).then((num) => { cy.wrap(num).should('equal', 1) }).should('equal', 1)






cy.get('.brand').then(function(logoElement){ cy.log(logoElement.text()) )}


</pre>






<h3>Handling checkboxes:</h3>






<pre>


check():


cy.get("input[id='profession-1']").check().should('be.checked').and('have.value','Automation Tester')






for behavior things we should be use 'be'Â






uncheck():


cy.get("input[id='profession-1']").uncheck().should('not.be.checked')






Check multiple checkboxes:


cy.get('input[type="checkbox"]).check(['profession-0','profession-1'])






Radio buttons:


cy.get("input[id='exp-6']").check().should('be.checked')


</pre>






<h3>Handling dropdowns:</h3>






<pre>


static dropdowns:


select supports value or text as parameter






cy.get('select').select('option1').should('have.value','option1')






dynamic dropdowns:


enter the value and click on the value.






cy.get('#country').type('dev').each(($el,index,$list)=>{






if($el.text()==="Dev"){






$el.click()


}


)}






$el.get('#country').should('have.value','Dev')


</pre>






<h3>Handling visible and invisible elements:</h3>






<pre>


cy.get('#displayed-text').should('be.visible')






cy.get('#hide-textbox').click()






cy.get('#displayed-text').should('not.be.visible')






cy.get('#show-textbox').click()






cy.get('#displayed-text').should('be.visible')


</pre>






<h3>Alerts:</h3>






<pre>


Cypress auto accepts alerts and popups(clicks on ok/accept button)






cy.get('#alert').click()


cy.get('[value="Confirm"]').click()
// which opens ok/cancel button alert but cypress clicks on confirm button




Cypress has the capability to listen to browser events and fires the browser events


Takes control of DOM and manipulates the DOM of the browser






window:alertÂ is the event which gets fired on alert open






cy.on('window:alert',(str)=>{


//mocha


expect(str).to.equal('Hello there');


})






window:confirmÂ is the event which gets fired on confirm popup


cy.on('window:confirm',(str)=>{


//mocha


expect(str).to.equal('Bye');


})


</pre>






<h3>Handling child tab:</h3>






<pre>


We can't switch child taps using cypress directly.but we have a work around to overcome this issue.


we need to manipulate the dom to open the link in the same window and remove the target attribute






invoke ():Â  Â invokes jquery function


Cypress supports all jquery functions.






cy.get('#opentab').invoke('removeAttr','target').click();






Navigating browser controls:


cy.go('back');//navigate to the previous page






cy.url().should('include','abc.com')






cy.go('forward');//navigate forward


</pre>






<h3>Handling web tables:</h3>






<pre>


cy.get('tr td:nth-child(2)').each(($el,index,$list)=>{


Â  Â


Â  Â const rowText= $el.text()


Â  Â if(rowText.includes('mango'))


Â  Â {


Â  Â  Â Â


Â  Â  Â cy.get("tr td:nth-child(2)").eq(index).next()


Â .then(function(price){


Â  Â const priceText= price.text()


Â  Â expect(priceText).to.equal('23')


Â }


Â  Â }






}


</pre>






<h3>Traverse to sibling elements:</h3>






<pre>


next() gets the immediate following sibling of the element. This works only on top of get method.






cy.get('#link1').next()






prev() gets the immediate preceding sibling of the element






cy.get('#t1').prev()






Similarly we have prevAll(),nextAll(),prevUntil(),nextUntil()






siblings() gets the siblings of dom elements.






cy.get('#id1').siblings('.test')


</pre>






<h3>Handling mouse hover:</h3>






<pre>


mouse hover events are not supported by default, work around is to use jquery or force click.






cy.get('div.mouse-hover-content').invoke('show')


cy.contains('Top').click()


(or)


cy.contains('Top').click({force:true})






cy.url().should('include','top')






force a click regardless of it's action state-






cy.get('button').click({force:true})


</pre>






<h3>Handling child windows:</h3>






<pre>


Just like child tabs, child windows handling can't be done using Cypress.






child window/tab:


1st method-


remove target attribute of the a tag






2nd method-


href attribute






prop(attr) is a jquery method






cy.get('#opentab').then(function(el){


const url=el.prop('href')


cy.log(url)


cy.visit(url)
//fails if the domain of website is different to handle this issueÂ
}


</pre>






<h3>Closing browser windows:</h3>






<pre>


Cypress automatically closes the browser once the test is


being executed. we need not explicitly close the browser


window.


</pre>






<a href="#contents">Back to TOC</a>






<h2 id="locators"> AXIS page elements locators:</h2>






### How to find element selectors:






1. Open a webpage


2. Right-click on any desired element on the page


3. Click Inspect


4. Elements tab of DevTools will open with the corresponding HTML source code of the element will be highlighted


5. check out the elementâ€™s tag, classes, attributes, contents, parents, and children.






or






1. Open a webpage


2. Press F12


3. Click the â€œselectâ€ tool in the upper-left corner of the DevTools pane. (It looks like a square with a cursor on it.) The icon should turn blue.


4. Move the cursor to the desired element on the page. You will see each element highlighted in different colors as the mouse moves over. The corresponding HTML source code in the Elements tab will simultaneously be highlighted, too. Click on the desired element to set the highlighting so that it wonâ€™t disappear when you move the cursor elsewhere.


5. Check out the elementâ€™s tag, classes, attributes, contents, parents, and children.






### Cypress element selection best practice: <br>


https://docs.cypress.io/guides/references/best-practices#Selecting-Elements






<h2 id="querySelector"> Finding elements using querySelectorAll (tip shared by Lino Galido) </h2>






* type document.querySelectorAll("typeOfElement") in console tab of the web browser dev tools pane <br>






Example: <br>


To see all input elements in the page: <br>


1. Click Console tab in dev tools pane <br>


1. Click on the console tab prompt '>' then type document.querySelectorAll("input") <br>


1. Press Enter key


1. An array list will be displayed below


1. Click on the 'forward' button at the left of the array list


1. The array list will be displayed vertically with their array index numbers






Output: Output will be a NodeList array <br>


NodeList(3) [input#email.form-control, input#password.form-control, input#rememberme] <br>


0: input#email.form-control <br>


1: input#password.form-control <br>


2: input#rememberme <br>


length: 3 <br>


[Prototype]: NodeList <br>






document.querySelectorAll can also be typed as '$$': <br>


$$("input")






Output: Oututput will be an array <br>


(3)Â [input#email.form-control, input#password.form-control, input#rememberme] <br>


0: input#email.form-control <br>


1: input#password.form-control <br>


2: input#rememberme <br>


length: 3 <br>


[Prototype]: Array(0) <br>






Step 7. Hover on the items in the array list, the element of the page will be highlighted on the webpage on the left part of the web browser window.










<a href="#contents">Back to TOC</a>




















































