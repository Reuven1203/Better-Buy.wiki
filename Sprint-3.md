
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
    3 Core Features to be worked on in Sprint 3:
        - Browsing for available items (#59) - Add more categories and item info pages
        - Managing your profile (#60) - Add seller and admin pages
        - Sellers posting ad about products on the application (#61) - Implement ads

### User Story Points
    The scale that we will be using when assigning story points is [1, 2, 3, 5, 8, 13, 21].

### Acceptance Test Suites
### Test 1
    (#37) - As a user, I want to be able to see the description of an item once I select it so that I can learn more about the item.
[#37](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/37)

| No. | Acceptance Requirements | Results | Pass/Fail | Tester |
| --------------- | --------------- | --------------- | --------------- | --------------- | 
| 1 |  Say a user was looking for to purchase a phone and they are on the phone category page. |  | | 
| 2 | When they click on the phone they would like to get info on, a window (modal) will pop-up with more info. If the window does not pop-up then the item has not been properly linked. | | | 
| 3 | The window will display the **info** of the item in more detail and the user will be able to make a decision on that item. | | |

### Test 2
    (#55) - As a customer, I want to able to browse Items so that I can look for items that interest me.
[#55](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/55)

| No. | Acceptance Requirements | Results | Pass/Fail | Tester |
| --------------- | --------------- | --------------- | --------------- | --------------- | 
| 1 | If the user would like to browse items on the website, they will look towards the navbar, hover over **Shop**, and click on **Shop Category**. | | | 
| 2 | After clicking on **Shop Category**, the user should be directed to the category page where they will be able to view multiple categories (Phones, Tablets, Laptops). If this does not direct them to that page then there is an error. | | | 
| 3 | Now they will be able to select the category they will like to browse. If they select laptops for example and the page is not redirected to the laptops page with the list of laptops then an error has occurred. | | |
| 4 | The final result will be able to go to any category and view all items. | | |

### Test 3
    (#56) - As a customer, I want to be able to create and manage my account because I want to save or change my information for future logins.
[#56](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/56)

| No. | Acceptance Requirements | Results | Pass/Fail | Tester |
| --------------- | --------------- | --------------- | --------------- | --------------- | 
| 1 | The user will navigate to the "Register" page to register for an account for the website. | | | 
| 2 | They will enter a valid email address and if invalid, an error will appear and not allow them to register for an account. | | | 
| 3 | The user will also enter a password that meets the length requirement (8 characters or higher) or their registration will be invalid and an error will appear. | | |
| 4 | After all requirements are met, they will be able to create their account and will be navigated back to the home page. | | |
| 5 | If logged out, they will be able to log in with these credentials. | | |
| 6 | In the case that they forgot their password, they can reset it by clicking "Forgot Password" and entering their email. | | |
| 7 | If they click to view their profile, they will get the chance to change their password by entering a password that meets the requirements. | | |

### Test 4
    (#57) - As a user, I want to see the price of the item once I select it.
[#57](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/57)

| No. | Acceptance Requirements | Results | Pass/Fail | Tester |
| --------------- | --------------- | --------------- | --------------- | --------------- | 
| 1 | Say a user was looking for to purchase a phone and they are on the phone category page. | | | 
| 2 |  When they click on the phone they would like to get info on, a window (modal) will pop-up with more info. If the window does not pop-up then the item has not been properly linked. | | | 
| 3 | The window will display the **price** of the item in more detail and the user will be able to make a decision on that item. | | |

### Test 5
    (#62) - As a seller, I want to add and manage my items for sale so that customers can see my products.
[#62](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/62)

| No. | Acceptance Requirements | Results | Pass/Fail | Tester |
| --------------- | --------------- | --------------- | --------------- | --------------- | 
| 1 | After logging into your seller account, click your username on the top right to add products to your store. If nothing happens when clicking your username then there was an error. | | | 
| 2 | After that click on 'Products' to view the product list, then click 'Add Product'.  | | | 
| 3 | When entering the Name, Brand, Price, Image, Stock, Description, and Category of the product, all fields must be filled and the price field must have a number. If not, an error message will appear. Click 'Create' to add the product. | | |
| 4 | You will also be able to edit products and delete them. When deleting them, they will disappear from the list and when editing them, the changes will appear after saving them. | | |

### Test 6
    (#63) - As an Admin, I want to manage users' and sellers' profile so that I can monitor all accounts and products.
[#63](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/63)

| No. | Acceptance Requirements | Results | Pass/Fail | Tester |
| --------------- | --------------- | --------------- | --------------- | --------------- | 
| 1 |  After logging into the admin account, click on admin username on the top right to arrive on the admin profile management page. If nothing happens when clicking your username then there was an error. | | | 
| 2 |  When on the admin profile page, two buttons will be presented on the top left of the screen right next to the BetterBuy logo, one saying 'Products' and one saying 'Users'. If not, you do not have permission to view these pages and you will only see the pages your account type is meant to see. | | | 
| 3 | Upon clicking on the 'Products' button, you will be presented with a table containing all of the individual products listed on the website, including name, price, stock number, image and two buttons 'Edit' and 'Delete'. The 'Delete' button will remove a product from the table and completely from the database, and the 'Edit' button will bring you to a page to alter attributes of the product. On top of the table is a big green button named 'Add Product' which will add a product to the table and database. If you do not have permission to execute you will see an error. | | |
| 4 | Upon clicking on the 'Users' button, you will be presented with a table containing all of the individual users listed on the website, including name, email, role, and two buttons 'Edit' and 'Delete'. The 'Delete' button will remove a user from the table and completely from the database, and the 'Edit' button will bring you to a page to alter attributes of the user. If you do not have permission to execute you will see an error. | | |

### Test 7
    (#64) - As a seller, I want to post advertisements for my products so that customers can see and buy my products.
[#64](https://github.com/Reuven1203/TeamF_SOEN341Project2022/issues/64)

| No. | Acceptance Requirements | Results | Pass/Fail | Tester |
| --------------- | --------------- | --------------- | --------------- | --------------- | 
| 1 | The user will need to be signed in as a seller to advertise their product. | | | 
| 2 | The user will need to navigate to the "Sponsor Product" page to sponsor their product on the front page of the website. | | | 
| 3 | All of the seller's product will be listed on the page and the will be able to click on the item he desires to advertise. | | |
| 4 | Once the desired product is selected, the user can click submit to sponsor the product. | | |
| 5 | The product will now appear on the front page under the "Sponsored Product" section. | | |





### PHP Unit Tests
        These tests were done using PHP Unit Testing Software.

<img width="1181" alt="Screen Shot 2022-03-17 at 10 55 13 PM" src="https://user-images.githubusercontent.com/35436139/158928762-b2f07ee2-f020-4587-ba9c-6974483e3661.png">



### Task Breakdown
    Adir Ben-David 40190551 - (beezzyy) 
        - Worked on Managing your profile (Core Feature #60)
        - Worked on the customer page (User Story #56)
        - Worked on the admin page (User Story #63)
        - Worked on the seller page (User Story #62)
        - Worked on the functionalities of an admin & seller & client (Task #76 #77) 

    Jonathan Abitbol 40190550 - (yoniabitbol)
        - Worked on Managing your profile (Core Feature #60)
        - Worked on the customer page (User Story #56)
        - Worked on the admin page (User Story #63)
        - Worked on the seller page (User Story #62)
        - Worked on the functionalities of an admin & seller & client (Task #76 #77)

    Reuven Ostrofsky 40188881 - (reuven1203)
        - Worked on Managing your profile (Core Feature #60)
        - Worked on the customer page (User Story #56)
        - Worked on the admin page (User Story #63)
        - Worked on the seller page (User Story #62)
        - Worked on the functionalities of an admin & seller & client (Task #76 #77)

    Michael Roubeiz 40170491 - (mikeflof)
        - Worked on Browsing for available items (Core Feature #59) (User Story #55)
        - Worked on header, footer, and navbar (Task #67)
        - Worked on the documentation and wiki for Sprint 3.
        - Worked on item descriptions (User Story #37)
        - Worked on the acceptance tests suites
        - Worked on price viewing for items (User Story #57)

    Alex Wai-wah Ye 40172491 - (alexye0810)
        - Worked on Browsing for available items (Core Feature #59) (User Story #55)
        - Worked on header, footer, and navbar (Task #67)
        - Worked on item descriptions (User Story #37)
        - Worked on price viewing for items (User Story #57)
        - Worked on the modals for the item descriptions (Task #65 - #66)

    Anjali Bhardwaj 40170314 - (anjalibhardwaj1)
        - Worked on Meeting Minutes 
        - Create Static Sponsored Products Section on Home Page 
        - Worked on Static Page for Seller Listing
        - Worked on Creating Dynamic Page Sponsored Products 
        - Worked on Creating Dynamic Page for Seller Listing

    William Au 40133101 - (williamau8985)
        - Worked on Static Page for Sponsored Products 
        - Worked on Static Sponsored Products Section on Home Page
        - Worked on Static Meeting Minutes
        - Worked on the acceptance test for the Sponsored Products



### Plan for Sprint 4
	The plan for Sprint 4 will be to finish up the website and have everything ready for the final presentation. 
        We will be implementing the last Core Feature (Adding items to the shopping cart) and performing tests on the website to ensure quality. 
        Do the last coding that need to be done so the website is complete.

# Meeting Minutes 
## Meeting Minutes #5 03/18/2022

***

## 1:00 - 1:30
Created our user Stories for Sprint #3
   1. As a seller, I want to post advertisements for my products so that customers can see and buy my products
   2. As an Admin, I want to manage users’ and sellers’ profile so that I can monitor all accounts and products
   3. As a seller, I want to add and manage mu items for sale so that customers can see my products

***

## 1:30-1:45 
Discussed about Core Features:

 Core Feature: 
              1. Sellers posting ad about products on the application 
              2. Managing your profile
              3. Browsing for available items

***

## 1:45-1:55
### Closing Remarks:
Everyone should create their own tasks.

## 1:55-2:30

Walkthrough to show everyone how to access the website from the server. 
              


                