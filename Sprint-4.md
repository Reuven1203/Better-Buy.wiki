
### Cover Page
    Website: BetterBuy
    Course: SOEN 341 Section S
    Instructor: Joumana Dargham
    Group: F
    Members: Adir Ben-David 40190551 - (beezzyy), 
             Jonathan Abitbol 40190550 - (yoniabitbol), 
             Reuven Ostrofsky 40188881 - (reuven1203), 
             Michael Roubeiz 40170491 - (mikeflof), 
             Alex Wai-wah Ye 40172491 - (alexye0810), 
             Anjali Bhardwaj 40170314 - (anjalibhardwaj1),
             William Au 40133101 - (williamau8985)

### Project GitHub Access
    To access the GitHub repository for BetterBuy, navigate to the following link -> https://github.com/Reuven1203/TeamF_SOEN341Project2022
    From there, you will be able to view the source code for the project, the user stories, and wiki pages with more information.

### Core Features
    1 core feature was completed in Sprint 4:
        - Adding items to the shopping cart

### Additional Feature
    - Security for user accounts (2 factor authentication, displaying of user sessions (log-ins))

### User Story Points
    The scale that we will be using when assigning story points is [1, 2, 3, 5, 8, 13, 21].

### Acceptance Test Suites
### Test 1
[#52](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/52)

    As a customer, I want to be able to add items to my shopping cart so that I can checkout my items
| Step | Acceptance Requirements | Results | Pass/Fail | Tester |
| --------------- | --------------- | --------------- | --------------- | --------------- | 
| Add item by clicking cart icon |  Say a user was looking to purchase a phone and they are on the phone category page. They hover over the phone and click the shopping cart icon. This should add the item to the shopping cart. If this does not work, the user can try the alternative since there is a problem with the button. |  | | 
| Alternative: Add item to cart by modal | If the shopping cart icon is not working or the user does not want to click on it, the user can click on the item where they can view more information and on the modal that appears, there will be a shopping cart button that they can click and it will add the item to the cart. If it is not added to the cart, this means that there is a problem with the website. | | | 
| Looking at cart | Clicking the shopping cart will display all the items that were added to the cart. It will also display the total of the items. If nothing is displayed, there are no items in the cart or the cart is broken. If the shopping cart is empty and the client wishes to view it, they will not be able to see anything. | | |
| Proceed to Checkout | Clicking **Proceed to Checkout** will direct the client to the Checkout page where they can enter their information to complete a purchase. If after clicking the button, they are not brought to the checkout page, then there is an error. No alternative to get to the checkout page. | | |

Test Cases: 
- Add an item to the shopping cart then log in with a seller account and change the item name. The item in the clients shopping cart will have a different name. (Good)
- Add an item to the shopping cart then log in with a seller account and change the item name. The item in the clients shopping cart will have the same name. (Bad)

***

### Test 2
[#93](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/93)

    As a customer, I want to be able to checkout and complete my purchase with my payment information
| Step | Acceptance Requirements | Results | Pass/Fail | Tester |
| --------------- | --------------- | --------------- | --------------- | --------------- | 
| Checkout page | On the checkout page, clients will enter their information, address, and credit card info. | | | 
| Confirming the order | After all the user information is added, the client can click on **Confirm Order** and be brought back to the home page. If they are not brought back to the home page then something has gone wrong with the website. | | | 

Test Cases: 
- Leave fields empty for the users information and they will not be able to confirm their order (Bad)
- Fill every field for the users information and they will be able to confirm their order (Good)

***

### Test 3
[#106](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/106)

    Add extra functionalities to user accounts for security
| Step | Acceptance Requirements | Results | Pass/Fail | Tester |
| --------------- | --------------- | --------------- | --------------- | --------------- | 
| Navigating to 2 Factor Authentication | When the user clicks their profile name on the top right. They will be brought to their account and when they scroll down they will see a **Two Factor Authentication** section. If they are not brought to their account they are either not logged in/registered or something is wrong. | | | 
| Enabling | When the user clicks the **Enable** button, they must enter their password for security. If the password is incorrect, they will not be able to enable it until they enter the correct one. | | | 
| After enabling | After it is enabled, a QR code will appear. The user must take their phone and scan the QR code with an authenticator app. In the case that the user's phone is lost, they will be given a list of recovery codes that can be entered to recovery the user's account. The user must write down or save these codes | | |
| Disabling | If a user no longer wishes to use 2 factor authentication, they can click on the **Disable** button. If it is not disabled then an error has occured. | | |

Test Cases: 
- Input incorrect password and the user will not be able to enable 2 factor authentication (Bad)
- Input correct password and the user will be able to enable 2 factor authentication (Good) 



| Step | Acceptance Requirements | Results | Pass/Fail | Tester |
| --------------- | --------------- | --------------- | --------------- | --------------- | 
| Sessions | Under the 2 Factor Authentication section, there will be a **Browser Sessions** section. The sessions will display the device, browser, and IP of the user logged in. Users can view the sessions where they are logged in and in the case where they don't recognize the location of the log in, they can click **Log Out Other Browser Sessions**. User's will need to enter their password for security and to confirm the logging out of all sessions. | | |
| Logging out of sessions | Users can view the sessions where they are logged in and in the case where they don't recognize the location of the location, they can click **Log Out Other Browser Sessions **. User's will need to enter their password for security and to confirm the logging out of all sessions and if the password I incorrect, they will not be able to log out of sessions. | | |
| Done | If the password is correct, they will receive a small message saying **Done.** that will confirm that the logging out is complete. Note: Performing this should not log the user out of their current session. Their session will be the only one that remains active. | | |

Test Cases: 
- Input incorrect password and the user will not be able to clear sessions
- Input correct password and the user will be able to enable clear sessions

### Continuous Integration
    Automated and Continuous Integration was achieved by using SemaphoresCI -> https://github.com/semaphoreci-demos.
    The Continuous Integration is set up to follow the workflow in the image below. The workflow runs for very commit and verifies every PR.
<img width="489" alt="Screen Shot 2022-04-13 at 1 58 33 AM" src="https://user-images.githubusercontent.com/35436139/163110100-daddec3b-336e-46e0-b5fb-765b04cb2057.png">
<img width="905" alt="Screen_Shot_2022-04-13_at_1 53 15_AM" src="https://user-images.githubusercontent.com/35436139/163193307-4befc210-aecb-4cf7-835e-f8b3a86904aa.png">
<img width="923" alt="Screen_Shot_2022-04-13_at_1 54 16_AM" src="https://user-images.githubusercontent.com/35436139/163193321-84b56e1f-ea5f-426b-b573-60494d1ef4d2.png">
<img width="1266" alt="Screen_Shot_2022-04-13_at_1 54 37_AM" src="https://user-images.githubusercontent.com/35436139/163193334-bbe3e0e4-da57-404d-aed3-8b7e81304174.png">

    


### PHP Unit Tests
    The unit testing was done using the PHP Unit testing framework -> https://phpunit.de. This testing was achieved by running the following commands:
    ➜ composer require --dev phpunit/phpunit ^9    //Install PHPUnit
    ➜ ./vendor/bin/phpunit --version               //Verify the installation
    ➜ ./vendor/bin/phpunit tests                   //Run the Unit Tests
          
<img width="1235" alt="Screen Shot 2022-04-13 at 1 01 53 AM" src="https://user-images.githubusercontent.com/35436139/163103858-39fbd269-1686-43d5-a5ed-c559771cadf1.png">

    When running unit tests on specific files or classes, the VSCode plugin **PHPUnit** has a command that runs a specific test. After it is installed, open the command pallet and type 'PHPUnit Test' and the results will print in the terminal.

### Static Analysis
[Psalm](https://psalm.dev)

    The static analysis tool that was used for our project is Psalm. Psalm wa used for the static analysis of our code due to its ease of setup/use and that it works well with large amounts of code. 
    Steps to install Psalm for our repository:
    1. Open an integrated terminal for the ‘project341’ folder.
    2. Run the following command in the terminal:
        composer require --dev vimeo/psalm
        ./vendor/bin/psalm --init
        ./vendor/bin/psalm

    3. The results of this test will appear in the terminal and you are then prompted with the option to automatically fix some of the issues in the code.



***



### Task Breakdown
    Adir Ben-David 40190551 - (beezzyy) 
        - Create Custom Cart Page Matching Theme 
        - Enforce User Login Before Cart Can be Used
        - Individual Cart Assigned by ID per User
        - Cart Logic between Model/View/Controller
        - Adde 2 factor authentication and sessions
        - Worked on the powerpoint for the presentation
(User Story [#52](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/52))
(Core Feature [#92](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/92))
(Additional Feature [#106](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/106))

***

    Jonathan Abitbol 40190550 - (yoniabitbol)
        - Create Custom Cart Page Matching Theme 
        - Enforce User Login Before Cart Can be Used
        - Individual Cart Assigned by ID per User
        - Cart Logic between Model/View/Controller
        - Adde 2 factor authentication and sessions
        - Worked on the powerpoint for the presentation
(User Story [#52](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/52))
(Core Feature [#92](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/92))
(Additional Feature [#106](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/106))

***

    Reuven Ostrofsky 40188881 - (reuven1203)
        - Create Custom Cart Page Matching Theme 
        - Enforce User Login Before Cart Can be Used
        - Individual Cart Assigned by ID per User
        - Cart Logic between Model/View/Controller
        - Adde 2 factor authentication and sessions
        - Worked on the powerpoint for the presentation
(User Story [#52](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/52))
(Core Feature [#92](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/92))
(Additional Feature [#106](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/106))

***

    Michael Roubeiz 40170491 - (mikeflof)
        - Worked on displaying orders for clients
        - Worked on the wiki for Sprint 4 documentation
        - Wrote acceptance tests for user stories 
        - Performed Unit Tests with PHPUnit
        - Implemented Continuous Integration using SemaphoreCI
        - Fixed issues with displaying products for clients
(Task [#107](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/107))
***

    Alex Wai-wah Ye 40172491 - (alexye0810)
        - Worked on the powerpoint for the presentation
        - Created checkout page so clients can purchase their products
        - Fixed issues with displaying products for clients
(User Story [#93](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/93))
(Core Feature [#92](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/92))

***

    Anjali Bhardwaj 40170314 - (anjalibhardwaj1)
        - Cleaned up repository and website 
(Task [#94](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/94))

***

    William Au 40133101 - (williamau8985)
        - Worked on Meeting Minutes
        - Worked on displaying orders for clients
(Task [#107](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/107), [#97](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/97))
***


	

# Meeting Minutes 
## Meeting Minutes #6 5.04.2022


### 8:00pm - 8:10pm
***
Quick discussion on Sprint #3

### 8:05pm - 8:15pm
***
Discussion on remaining features and tasks:
* What needs to be added
* What needs to be fixed
* Going over some queries

Assingning remaining features and tasks.

### 8:10pm - 8:25pm
***
Going over the logistic for the presentation. 
* Powerpoint Layout 
* Key things to present
* Who wants to present
* Demo

### 8:25pm - 8:30pm
***
Closing remarks:
* Making sure everyone knows what they need to do.
* Setting some early deadlines due to end of semester work load. 




