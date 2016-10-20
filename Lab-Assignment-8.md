###Name : Barath Naravula Loganathan

###UMKC Student ID : 16628941

###Class Student ID : 35

***

For this Lab 8 assignment , I have created a Weather service web application for Kansas City named **KansasCity WeatherCheck**.

In **ServerRest1.java** , [(Link to ServerRest1.java)](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%208/Source/RESTservice/src/com/restService/ServerRest1.java) I have made call to external API **(http://api.openweathermap.org/data/2.5/weather?q=KansasCity,usa&appid=b7ab086f927e0422985a206f54f9b5bb&units=metric)** and extracted only CURRENT WEATHER details like temp min , temp max, humidity and so forth as below

**_Server_1 JSON:_**

![](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%208/Documentation/server1JSON.JPG)

***

In **ServerRest2.java** , [(Link to ServerRest2.java)](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%208/Source/RESTservice/src/com/restService/ServerRest2.java) similarly made call to get different set of weather data such as forecast weather for upcoming day **(http://api.openweathermap.org/data/2.5/forecast?q=KansasCity,usa&appid=b7ab086f927e0422985a206f54f9b5bb&units=metric&cnt=7)**

**_Server_2 JSON:_**

![](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%208/Documentation/server2JSON.JPG)

***

Finally in **serverMahup.java** , [(Link to ServerMashup.java)](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%208/Source/RESTservice/src/com/restService/ServerMashup.java) mashed up these above data by constructing single JSON data contain both above Server_1(Current Weather data) and Server_2 (Forecast Weather)

**_Server_Mashup JSON:_**

![](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%208/Documentation/serverMashupJSON.JPG)

![](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%208/Documentation/json.JPG)

***

_**Kansas City WeatherCheck UI :**_ 

![](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%208/Documentation/KC%20Weather.JPG)

**_Two JUnit_**

Successfully tested two testcase 

![](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%208/Documentation/Junit.JPG)


