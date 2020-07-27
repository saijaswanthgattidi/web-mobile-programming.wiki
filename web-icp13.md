# **Name:**                                                                                         

SAI JASWANTH GATTIDI                                                                              

# **Class ID:**

15

## **Lesson Overview:**

In this lesson, we are going to discuss speech to text and text to speech applications.

## **Use Case Description:**

Text to speech and speech Recognizer

## **Programming elements:**

Speech to Text and Text to Speech

## **Source Code:**

https://umkc.box.com/s/qtuzr2vdw5bic4t0ess48trt7yvu4bm4

## **In Class Programming (ICP):**

**Create a Medical Assistant Application in the following steps.**

1. Use the layout given in the second use case speech to text.

2. As soon as the app opens,it should say hello

3. Then the user clicks on the mic button to say hello

4. Once the user said hello, the app should speak, "what is your name?"

5. Then the user clicks on the mic button to say, "My name is" +<your name>

6. Extract the name of the user and then save it as editor level.

## **Code snippet:**

**private SharedPreferences preferences;**

**private SharedPreferences.Editor editor;**

**preferences = getSharedPreferences(PREFS,0);**

**editor = preferences.edit();**

**editor.putString(NAME,<extracted name>).apply();//private static final String**

**NAME = "name";**

7. Also, show the name on the screen

8. When the user asks the following questions, appropriate answers should be given: 

## **Hint: (Java code to get time)**

**SimpleDateFormat sdfDate = new SimpleDateFormat("HH:mm");//dd/MM/yyyy**

**Date now = new Date();**

**String[] strDate = sdfDate.format(now).split(":");**

**if(strDate[1].contains("00"))**

**strDate[1] = "o'clock";**

**system.out.println("The time is " + sdfDate.format(now));**

## **MainActivity.java:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP13(mobile)/Documentation/1.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP13(mobile)/Documentation/2.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP13(mobile)/Documentation/3.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP13(mobile)/Documentation/4.JPG)

## **activity_main.xml:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP13(mobile)/Documentation/5.JPG)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP13(mobile)/Documentation/6.JPG)

## **AndroidManifest.xml:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP13(mobile)/Documentation/7.JPG)

## **styles.xml:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP13(mobile)/Documentation/8.JPG)

## **strings.xml:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP13(mobile)/Documentation/9.JPG)

## **OUTPUT SCREENSHOTS:**

**I have added icon to my medical assistant application.**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP13(mobile)/Documentation/OUTPUTS/1.jpg)

**As soon as the app opens, it should say hello**

**We were asked to display a message(Hello) from the assistant as soon as we open the application. The corresponding code is added to the MainActivity.java file.**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP13(mobile)/Documentation/OUTPUTS/2.jpg)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP13(mobile)/Documentation/OUTPUTS/3.jpg)

**Then the user clicks on the mic button to say hello. Once the user said hello, the app should speak, "what is your name?"**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP13(mobile)/Documentation/OUTPUTS/4.jpg)

**Then the user clicks on the mic button to say, "My name is" +. Also, show the name on the screen**

**When the assistant asks for the user name the user needs to reply back with his name by using the mic button. And also the name of the user is extracted from the user's reply and saved it as editor level. And the user name is displayed on the screen**

**Q: I am not feeling good. What should I do?**

**A: I can understand. Please tell your symptoms in short.**

**When the user says I'm not feeling good then the assistant will reply back with a message as: I can understand. Please tell your symptoms in short.**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP13(mobile)/Documentation/OUTPUTS/5.jpg)

**Q: Thank you, my Medical Assistant**

**A: Thank you too + + Take care**

**When the user says Thank you then the assistant will reply back with thank you too along with our name as shown below.**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP13(mobile)/Documentation/OUTPUTS/6.jpg)

**Q: What time is it?**

**A: The time is +**

**When the users ask what time is it then the assistant will reply back with the current time.**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP13(mobile)/Documentation/OUTPUTS/7.jpg)

**Q: What medicines should I take?**

**A: I think you have a fever. Please take this medicine.**

**When the user asks what medicines should I take then the assistant will reply back as: I think you have a fever. Please take this medicine.**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP13(mobile)/Documentation/OUTPUTS/8.jpg)
