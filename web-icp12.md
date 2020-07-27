# **Name:**                                                                                         

SAI JASWANTH GATTIDI                                                                              

# **Class ID:**

15

## **Lesson Overview:**

In this lesson, we are going to discuss SQLite and Firebase databases.

## **Use Case Description:**

1. Employee/Employer with SQLite

2. Signup/Signing with Firebase

## **Programming elements:**

SQLite, Firebase and CRUD operations in both databases

## **Source Code:**

https://umkc.box.com/s/v8urrj1lzmbo4vm4ldxhf3ilkkqdegel

## **In Class Programming (ICP):**

### **SQLite:**

1. Open the use case SQLite provided in the source code and understand how the control flows from source code to UI

2. Add the following functionality to the app:

   •deleting employee or employer details

   •Updating employee details

### **Firebase:**

1. Open the use case 'Firebase' provided in source code and understand how the control flows from source code to UI

2. Add ANY ONE OF THE following functionalities to the app:

    •Log out

    •Delete feature

## **OPTIONAL Work:**

As the app has google-services.json from another user having an unpaid account, try to create one for yourself and update it with your console copy. Remember that for firebase package name at console UI and in your android project need to be the same and hence require extra effort.

# **SQLite SOURCE CODE:**

***This ICP involves the usage of the SQLite database which is an open-source embedded database. We were provided with the source code for an application that contains Employee and Employer activity.**

***The Employer activity consists of the fields like Company Name, Description, and the Established date and the Employee activity consists of the fields like Employee first name, Last name, DOB, Job Role, Joining Date, and Company Name.**

***The below is the source code for the EmployerActivity.java class. I have added the delete from DB() function in order to delete the records from the database.**

***Created an instance for the database and used the Where clause to select the record to be deleted and after deleting the record an appropriate message is displayed on the screen.**

## **EmployeeActivity.java:**

***Created instances for the database and used the Where clause to select the record to be deleted or updated and after performing the operation on the record an appropriate message is displayed on the screen.**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/1.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/2.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/3.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/4.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/5.JPG)

## **EmployerActivity.java:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/6.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/7.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/8.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/9.JPG)

## **MainActivity.java:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/10.JPG)

## **activity_employee.xml:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/11.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/12.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/13.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/14.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/15.JPG)

## **activity_employer.xml:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/16.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/17.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/18.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/19.JPG)

## **activity_main.xml:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/20.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/21.JPG)

## **employee_list_item.xml:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/22.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/23.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/24.JPG)

## **employer_list_item.xml:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/25.JPG)

## **strings.xml:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/26.JPG)

# **OUTPUT SCREENSHOTS:**

***The home page of the application consists of Employee Activity and Employer Activity buttons. When we click on the Employer Activity button then it will get redirected to the Employer Portal.**

***Here we need to fill in the details if we miss any of the fields then the data cannot be saved to the database. After filling all the fields then we need to click on the save button to save the record to the database.**

***Then we can click on the search button to view the data saved to the database in the list view. When we click on the delete button the data will be deleted from the database and nothing will be displayed in the List view.**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/27.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/28.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/29.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/30.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/31.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/32.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/33.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/34.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/35.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/SQLite/36.JPG)

# **FIREBASE SOURCE CODE:**

***Firebase is a service designed for real-time collaborative applications. In this ICP we were asked to add either 'logout' or 'delete' feature to the application.**

***Added Logout Feature to the application.**

***In the HomeActivity.java file I have added the functionality for the Logout button. When we click on the logout button we will get redirected from the home page to sign in page.**

## **ForgotPasswordActivity.java:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/1.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/2.JPG)

## **HomeActivity.java:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/3.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/4.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/5.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/6.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/7.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/8.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/9.JPG)

## **LoginActivity.java:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/10.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/11.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/12.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/13.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/14.JPG)

## **SignUpActivity.java:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/15.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/16.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/17.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/18.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/19.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/20.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/21.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/22.JPG)

## **User.java:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/23.JPG)

## **WelcomeActivity.java:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/24.JPG)

## **activity_forgot_password.xml:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/25.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/26.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/27.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/28.JPG)

## **activity_home.xml:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/29.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/30.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/31.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/32.JPG)

## **activity_login.xml:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/33.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/34.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/35.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/36.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/37.JPG)

## **activity_signup.xml:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/38.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/39.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/40.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/41.JPG)

## **activity_welcome.xml:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/42.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/43.JPG)

## **OUTPUT SCREENSHOTS:**

***Below are the output screenshots of the application. The home page of the application consists of two button 'signin' and 'signup'. Already registered users can directly login into the application using their credentials and new users need to click on the signup button here.**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/44.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/45.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/cam.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/46.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/47.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/48.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/49.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/50.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/51.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/52.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/53.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/54.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/55.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP12(mobile)/Documentation/Firebase/56.JPG)




