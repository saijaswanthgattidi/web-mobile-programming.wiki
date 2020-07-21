# **Name:**                                                                                         

SAI JASWANTH GATTIDI                                                                              

# **Class ID:**

15

## **Lesson Overview:**

In this lesson, we will learn how to access the different components of the Android system such as the camera, location, and sensors. These can be incorporated in any apps to add more features in addition to apps that are built entirely on these components.

## **Use Case Description:**

**Android Hardware:**

Maps, Camera, Audio, Storage

## **Programming Elements:**

Accessing the different hardware components of the Android system(location, camera, microphone, Accelerometer, Gyroscope)

## **Source Code:**

https://umkc.box.com/s/ueml3igkextm23r9ranufk44cjk9p5ie

## **In Class Programming:**

We have provided most of the code and you can update the given source code to complete the ICP. However, don't limit yourself to given example screens and you can be more creative.

**1.Google Maps:**

a. Modify the LocationActivityclass to display the user's current location with a marker on the map.

b.Hint: Use Location service and Geocoder classes to complete the task.

c.Reference: https://developers.google.com/maps/documentation/android-api/current-place-tutorial.

**2.Camera:**

Modify the CameraActivityclass to capture the image.

**3.Audio (microphone):**

Modify the AudioRecordingActivityclass to record and reply to the audio.

**4.Storage:**

Modify the StorageActivityclass to store and display the stored text.

In this ICP we are asked to access the hardware components of the android system such as camera, location of the user, storage of the system, Microphone.

## **MainActivity.java:**

In this MainActivity.java file, there will we buttons that are related to the android hardware components. If the user clicks on his requirements it will redirect to the corresponding java file that related.

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(68).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(69).png)

## **CameraActivity.java:**

In this CameraActivity.java if the user clicks on capture a photo then this java file will be read.

In this Java file, the function such as ACTION_IMAGE_CAPTURE is used when the user clicks on the camera option then it will redirect to the camera application and it will capture the image and the image will be displayed in the image view field given below the camera button.

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(70).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(71).png)

## **LocationActivity.java:**

In this LocationActivity.java file when the user clicks on the location button in the main page this page will be read and the corresponding location of the user will be displayed by providing the access permission by the mobile.

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(72).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(73).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(74).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(75).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(76).png)

## **RecordingActivity.java:**

In this RecordingActivity.java file when the user clicks on the record button the below page will be read.In this page there will be three options 

**1.START**

**2.STOP**

**3.PLAY**

When the user clicks on the start button the permission should be given to the microphone to access the audio of the user.

In this java file, I have written methods such as start record(), stop record(), play record() to obtain the required functionality for accessing the microphone hardware components of the android system.


![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(77).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(78).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(79).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(80).png)

## **StorageActivity.java:**

In this StorageActivity.java file when the user clicks on the Notes button the below page will be read.

In this, the user needs to enter the text to be stored in the empty text field and click on the save button provided and the user clicks on the load button the data saved will be displayed in the given field.

If the user wants to save more information, We can add to the field provided and the added text will be appended to the already text that is existing.

In this file, methods such as to save and load methods to perform the required functionality.

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(81).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(82).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(83).png)

The below are the XML pages related to the android application that will access the android hardware components.

## **activity_main.xml:**

This the XML file, the main functionality is shown on this below page.

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(84).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(85).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(86).png)

## **activity_camera.xml:**

In this XML page, the user camera button is drag and drop and clicks on the camera option then the app will be opened.

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(87).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(88).png)

## **activity_location.xml:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(89).png)

## **activity_recording.xml:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(90).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(91).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(92).png)

## **activity_storage.xml:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(93).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(94).png)

## **strings.xml:**

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(95).png)

# **OUTPUT SCREENSHOTS:**

Below are the screenshots that show the User Interface of the android application and the functionality screenshots of the hardware components.

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(96).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(97).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(98).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(99).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(100).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(101).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(102).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(103).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(104).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP11(mobile)/Documentation/Screenshot%20(105).png)
