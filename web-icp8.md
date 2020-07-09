# **Name:**                                                                                         

SAI JASWANTH GATTIDI                                                                              

# **Class ID:**

15

## **Lesson Overview:**

Android is a mobile platform/OS that uses a modified version of the Linux kernel. It was initially developed by Android Inc., a firm later purchased by Google. It allows developers to write managed code in the Java language, controlling the device via Google-developed Java libraries. Today, we will learn how to create, build, run and debug a program in AndroidStudio.

## **Use Case Description:**

Hello World program for AndroidOS

## **Programming Elements:**

Basics of Android (Activity)

## **Source Code:**

https://umkc.box.com/s/gdhkllxu7dxu8nwgimqg1l3h42n2oyd8

## **In Class Programming:**

**Simple Login:**

Create a basic login application

Understand the starter code given for text view, button view and make a simple login application with the following requirements.

a. The main activity should look as below (make suitable changes to the login app!). 

b. Create the 'LOGIN' button in login screen

c. When clicked on 'LOGIN' button, the screen should navigate to welcome screen if the login credentials are valid otherwise app should display an appropriate message to the user

d. Create the 'LOGOUT' button in the welcome screen. 

e. When clicked on 'LOGOUT' button, the screen should navigate to the login screen.


Here I have created a basic android application using the platform Android Studio. Where the user with valid credentials can only login to the mobile application. Initially, I have downloaded the source code from the given link and implemented the code for both the login page and the homepage using these java classes.


**MainActivity.java**:

In this file, I have initialized some of the variables and flag(if false returns incorrect credentials, true it redirects to the home screen).These variables are assigned with the values from the ids in the XML file.

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP8(mobile)/Documentation/1.png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP8(mobile)/Documentation/2.png)


**activity_main.xml:**

 This XML file is used to design the user interface and background image can also be added from the local directory. 

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP8(mobile)/Documentation/3.png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP8(mobile)/Documentation/4.png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP8(mobile)/Documentation/5.png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP8(mobile)/Documentation/6.png)

**LoginPage.java:**

In this java file, I have written the code corresponding to the Logout button from the XML file and if the logout button is clicked it redirects to the original login page.

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP8(mobile)/Documentation/7.png)

**login_page.xml:**

This XML file is also used for User Interface design where I have drag and drop one text view field and one button that refers to the logout.

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP8(mobile)/Documentation/8.png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP8(mobile)/Documentation/9.png)

**AndroidManifest.xml:**

In this file, I have mentioned all the activities that include MainActivity.java functionalities and LoginPage.java functionality.

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP8(mobile)/Documentation/10.png)

**## OUTPUTS:**

These are the output screenshots corresponding to the simple mobile application.

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP8(mobile)/Documentation/11.png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP8(mobile)/Documentation/12.png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP8(mobile)/Documentation/13.png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP8(mobile)/Documentation/14.png)




