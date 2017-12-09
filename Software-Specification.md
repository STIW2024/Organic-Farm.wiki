# Organic Agriculture Information System - Software Specification

***

## Actor: Expert User / Info Admin

**1. Register new account**
   - Organic agriculture expert, as the info admin, click on 'Register' button on the homepage
   - The system shall display registration form that need to be filled by the info admin
   - Info admin need to fill in information marked '*', which are:
     - username
     - password
     - confirm password
     - organization of the expert (select one option in drop-down menu)
     - organizational e-mail of the user
   - Info admin shall click on 'Submit' button
   - The system shall save the inserted information in the database
   - The system shall display "This information is required!" error in red color on the form near the unfilled information if info admin do not fill in the information
   - The system shall display "Password does not match." error message if info admin insert unmatched password and confirm password and the system shall reset the password and confirm password information space
<br>

**2. Log in account**
   - Info admin shall click 'Sign In' button on the homepage
   - The system shall display Log in pop-up menu
   - Info admin need to fill in registered username and password
   - Info admin shall click on 'Sign In' button
   - The system shall authenticate the authorized user using the filled in username and password
   - The system shall display homepage of the website for info admin
   - The system shall display "This information is not filled." error in red color on the form near the unfilled information if info admin do not fill either the username or password
   - The system shall display "Username or password is not valid!" error message if info admin inserted either wrong username or wrong password, and the system shall reset the username and password information space
<br>

**3. Manage website details**
   - Info admin shall click on 'About Us' button
   - The system shall display 'About Us' page with footer of clickable add, edit and delete option
   - Info admin shall click on 'Add' button
   - The system shall display uneditable information of:
     - Mission
     - Vision
     - History of organic agriculture
   - Info admin cannot edit that section since info admin can only add new information, click 'Add' button to add more information and click 'Save Changes' button
   - The system shall save new added information into database and display new added information
   - Info admin shall click 'Cancel' button if info admin do not want to add any information and go to 'About Us' page
   - Info admin shall click on 'edit' button
   - The system shall display editable information section
   - Info admin shall edit the information and click 'Save Changes' button
   - The system shall save the edited information into database and display the edited information
   - Info admin shall click 'Cancel' button if info admin do not want to edit any information and go to 'About Us' page
   - Info admin shall click on 'Delete' button
   - The system shall display uneditable information section with remove 'x' button beside the information section
   - Info admin shall click on the remove 'x' button to delete the information displayed and click 'Save Changes'
   - The system shall display "Are you sure you want to delete this information?" confirmation message
   - Info admin shall click 'Yes' button to confirm deletion of information
   - The system shall save changes in information into database and display new changes in information displayed
   - Info admin shall click 'No' button to cancel deletion of information
   - The system shall not delete any information on the page and in the database
   - Info admin shall click 'Cancel' button if info admin do not want to delete any information and go to 'About Us' page
<br>

**4. Manage getting started information**
   - Info admin shall click on 'Getting Started' button
   - The system shall display 'Getting Started' page with footer of clickable add, edit and delete option
   - Info admin shall click on 'Add' button
   - The system shall display uneditable information of:
     - What is organic?
     - Why organic?
     - How to go organic?
   - Info admin cannot edit that section since info admin can only add new information, click 'Add' button to add more information and click 'Save Changes' button
   - The system shall save new added information into database and display new added information
   - Info admin shall click 'Cancel' button if info admin do not want to add any information and go to 'Getting Started' page
   - Info admin shall click on 'edit' button
   - The system shall display editable information section
   - Info admin shall edit the information and click 'Save Changes' button
   - The system shall save the edited information into database and display the edited information
   - Info admin shall click 'Cancel' button if info admin do not want to edit any information and go to 'About Us' page
   - Info admin shall click on 'Delete' button
   - The system shall display uneditable information section with remove 'x' button beside the information section
   - Info admin shall click on the remove 'x' button to delete the information displayed and click 'Save Changes' button
   - The system shall display "Are you sure you want to delete this information?" confirmation message
   - Info admin shall click 'Yes' button to confirm deletion of information
   - The system shall save changes in information into database and display new changes in information displayed
   - Info admin shall click 'No' button to cancel deletion of information
   - The system shall not delete any information on the page and in the database
   - Info admin shall click 'Cancel' button if info admin do not want to delete any information and go to 'Getting Started' page
<br>

**5. Manage farm location**
   - Info admin shall click on 'Our Farm' button
   - The system shall display 'Our Farm' page with footer of clickable add, edit and delete option
   - Info admin shall click on 'Add' button
   - The system shall display uneditable state of organic agriculture farm
   - Info admin cannot edit that farm state since info admin can only add new farm state, click 'Add' button to add more farm state
   - The system shall display "Insert google maps location" request message asking for link from info admin
   - Info admin shall insert state of farm google maps location and click 'Save' button
   - The system shall retrieve location from google maps
   - Info admin shall click 'Save Changes' button to save new added farm state location
   - The system shall save new added information into database and display new added information
   - Info admin shall click 'Cancel' button if info admin do not want to add any new farm state location and go to 'Our Farm' page
   - Info admin shall click on 'edit' button
   - The system shall display editable state of organic agriculture farm
   - Info admin shall edit farm state location by inserting new updated link of google maps and click 'Save Changes' button
   - The system shall retrieve current location to be replaced with new edited farm state location into database and display the edited information
   - Info admin shall click 'Cancel' button if info admin do not want to edit any farm state location and go to 'Our Farm' page
   - Info admin shall click on 'Delete' button
   - The system shall display uneditable farm state with remove 'x' button beside the farm state name
   - Info admin shall click on the remove 'x' button to delete the farm state location displayed and click 'Save Changes' button
   - The system shall display "Are you sure you want to delete this information?" confirmation message
   - Info admin shall click 'Yes' button to confirm deletion of information
   - The system admin shall retrieve current farm state location information to be deleted from database
   - The system shall save changes in farm state location into database and display new changes in information displayed
   - Info admin shall click 'No' button to cancel deletion of farm state location information
   - The system shall not delete any information on the page and in the database
   - Info admin shall click 'Cancel' button if info admin do not want to delete any farm state location information and go to 'Our Farm' page
<br>

**6. Manage expert contact information**
   - Info admin shall click on 'Contact Us' button
   - The system shall display 'Contact Us' page with footer of clickable add, edit and delete option
   - Info admin shall click on 'Add' button
   - The system shall display uneditable social media icon and link
   - Info admin cannot edit the social media icon and link since info admin can only add new social media icon and link, click 'Add' button to add more icon and link, and click 'Save Changes' button
   - The system shall save new added contact information into database and display new added contact information
   - Info admin shall click 'Cancel' button if info admin do not want to add any contact information and go to 'Contact Us' page
   - Info admin shall click on 'edit' button
   - The system shall display editable social media icon and link
   - Info admin shall edit either social media icon or link and click 'Save Changes' button
   - The system shall save the edited contact information into database and display the edited contact information
   - Info admin shall click 'Cancel' button if info admin do not want to edit any contact information and go to 'Contact Us' page
   - Info admin shall click on 'Delete' button
   - The system shall display uneditable social media icon and link with remove 'x' button beside the information section
   - Info admin shall click on the remove 'x' button to delete the contact information displayed and click 'Save Changes' button
   - The system shall display "Are you sure you want to delete this information?" confirmation message
   - Info admin shall click 'Yes' button to confirm deletion of information
   - The system shall save changes in information into database and display new changes in information displayed
   - Info admin shall click 'No' button to cancel deletion of information
   - The system shall not delete any information on the page and in the database
   - Info admin shall click 'Cancel' button if info admin do not want to delete any information and go to 'Contact Us' page
<br>

**7. Manage agriculture-related new**
   - Info admin shall click on 'News' button
   - The system shall display 'News' page with footer of clickable add, edit and delete option
   - Info admin shall click on 'Add' button
   - The system shall display uneditable news section
   - Info admin cannot edit that section since info admin can only add new agriculture-related news, click 'Add' button to add more news and click 'Save Changes' button
   - The system shall save new added news into database and display new added news
   - Info admin shall click 'Cancel' button if info admin do not want to add any news and go to 'News' page
   - Info admin shall click on 'edit' button
   - The system shall display editable news section
   - Info admin shall edit the information and click 'Save Changes' button
   - The system shall save the edited information into database and display the edited information
   - Info admin shall click 'Cancel' button if info admin do not want to edit any news and go to News' page
   - Info admin shall click on 'Delete' button
   - The system shall display uneditable information section with remove 'x' button beside the news section
   - Info admin shall click on the remove 'x' button to delete the news displayed and click 'Save Changes' button
   - The system shall display "Are you sure you want to delete this information?" confirmation message
   - Info admin shall click 'Yes' button to confirm news deletion
   - The system shall save changes in information into database and display new changes in information displayed
   - Info admin shall click 'No' button to cancel news deletion
   - The system shall not delete any news on the page and in the database
   - Info admin shall click 'Cancel' button if info admin do not want to delete any news and go to 'News' page
<br>

***

## Actor: Public User

**1. View website details**
   - Public user shall click 'About Us' button on the homepage
   - The system shall display website details information, which are:
     - Mission
     - Vision
     - History of organic agriculture
<br>

**2. View getting started information**
   - Public user shall click on 'Getting Started' button on the homepage
   - The system shall display image related to organic agriculture and a short description above 'Learn More' button on:
     - What is organic?
     - Why organic?
     - How to go organic?
   - Public user shall click on 'Learn More' button in 'What is organic?' section
   - The system shall display image of organic agriculture and details description on what is organic
   - Public user shall click on 'Learn More' button in 'Why organic?' section
   - The system shall display image of organic agriculture and details description on why organic is chosen
   - Public user shall click on 'Learn More' button in 'How to go organic?' section
   - The system shall display image of organic agriculture and details description on what is organic
<br>

**3. Locate organic farm**
   - Public user shall click on 'Our Farm' button on the homepage
   - The system shall display the google map of Malaysia with marked of organic agriculture farm
   - Public user shall search farm by clicking on 'Search by State' button
   - The system shall display state that have organic farm
   - Public user shall click state button displayed
   - The system shall display google maps of the state organic farm which can be zoom in and zoom out
<br>

**4. Contact expert**
   - Public user shall click on 'Contact Us' button on the homepage
   - The system shall display icon of social media and link used by the website
   - Public user shall click on either social media icon or link
   - The system shall bring user into social media homepage where user need to sign in their social media account to contact the expert
<br>

**5. View agriculture-related news**
   - Public user shall click on 'News' button on the homepage
   - By default, the system shall display five news of organic agriculture in Malaysia
   - Public user shall choose number of news to be displayed in a page by choosing one option from drop-down menu with option of:
     - 10
     - 15
     - 20
     - All
   - The system shall display number of news according to what public user chose
   - Public user shall search news by choosing year and month
   - The system shall display news according to what year and month chosen by public user
   - Public user shall search news by inserting keyword in news search box
   - The system shall display all news that related to the keyword inserted by public user
   - The system shall display "No result match -keyword-." if the inserted keyword does not match any news in the database

***