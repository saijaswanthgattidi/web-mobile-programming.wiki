# **Name:**                                                                                         

SAI JASWANTH GATTIDI                                                                              

# **Class ID:**

15

## **Lesson Overview:**

This lesson helps in understanding some important aspects of android such as fetching JSON data from APIs, parsing the JSON data, handling errors, using the Async Task Class, and some Java elements along with usage of ListView.

## **Use Case Description:**

**Earthquake Info App:** 

Displaying the recent earthquake information

## **Programming Elements:**

RESTful Services, ListView, Adapter, Recycling, Multi-Threading, and Async Task

## **Source Code:**

https://umkc.box.com/s/o74fmkqyxbyr3kvlwuh7a9br3fqkk09d

## **In Class Programming:**

**Earthquake Info App:**

Create a mobile application with the following requirements.

1. The main activity should be a list of earthquakes with information as shown below.

2. On clicking any item Earthquake, the user must be directed to the webpage of USGS which contains further information about the earthquake in the web browser. 

3. Follow all the three TODO instructions in the QueryUtils.javafile and two more TODO instructions in the EarthquakeActivity.javafile and AndroidManifest.xmlto complete the functionality.

**//TODO: 1. Create a URL from the request URL string and make a GET request to it**

In this TODO, I was asked to create a URL from the request URL string and we need to make a GET request to it.

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP10(mobile)/Documentation/Screenshot%20(44).png)

**//TODO: 2. Read from the Url Connection and store it as a string(JSON response)**

**//TODO: 3. Parse the JSON response string obtained in step 2 above into JSONObject to extract the values of "mag", "place", "time", "URL" for every earthquake and create corresponding Earthquake objects with them Add each earthquake object to the list(earthquakes) and return it. //**

In the above TODO lists mentioned, we have to read from the URL connection and store it as a string(JSON response) and parse the JSON Response string obtained in step 2 above into JSONObject to extract the values of "mag", "place", "time", "URL" for every earthquake and create corresponding earthquake objects with them add each earthquake object to the list(earthquakes) and return it.

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP10(mobile)/Documentation/Screenshot%20(45).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP10(mobile)/Documentation/Screenshot%20(46).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP10(mobile)/Documentation/Screenshot%20(47).png)

**//TODO: 4. Create a new intent to view the earthquake URI. Send the intent to launch a new activity**

Here we have to create a new intent to view the earthquake URI and send the intent to launch a new activity.

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP10(mobile)/Documentation/Screenshot%20(48).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP10(mobile)/Documentation/Screenshot%20(49).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP10(mobile)/Documentation/Screenshot%20(50).png)

**//TODO 5: Add internet permission**

Finally, we have to add the internet permissions.

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP10(mobile)/Documentation/Screenshot%20(51).png)

## **OUTPUTS:**

For this application, I have given Icon for the application by using the image asset in the res folder.

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP10(mobile)/Documentation/Screenshot%20(52).png)

Below are the screenshots regarding the list of earthquakes that happened at that particular instant of time.

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP10(mobile)/Documentation/Screenshot%20(53).png)

When I click on any of the items in the list. It will redirect to the USGS website and displays information regarding the earthquake.

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP10(mobile)/Documentation/Screenshot%20(54).png)

![](https://github.com/saijaswanthgattidi/web-mobile-programming/blob/master/ICP10(mobile)/Documentation/Screenshot%20(55).png)