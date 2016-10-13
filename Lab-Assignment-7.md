###Name : Barath Naravula Loganathan

###UMKC Student ID : 16628941

###Class Student ID : 35

***

1) Extended my Lab 5 Mobile application of movieRate with SMS inviatation.

Used $cordovaSMS - ngcordova Plugin to send invite Friend invitation about the movie via SMS 

![](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%207/Documentation/SMS_invite_1.png)

2) Enter valid mobile number and hit Send SMS button to send SMS invitation about the movie you browsed currently.

     	var options = {
          replaceLineBreaks: false, // true to replace \n by a new line, false by default
          android: {
          intent: '' // send SMS with the native android SMS messaging
                     //intent: '' // send SMS without open any other app
                     //intent: 'INTENT' // send SMS inside a default SMS app
        }
       };
  
       $scope.sendSMS = function() {
		  var search=document.getElementById("skey").value;
		  var mobile=document.getElementById("mobile_num").value;
		  var msg='Your friend has invited for movie '+search;
         $cordovaSms
          .send(mobile, msg, options)
          .then(function() {
              alert('Success! SMS was sent');
              // Success! SMS was sent
         }, function(error) {
              alert('Error in sending SMS');
              // An error occurred
         });
       }

![](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%207/Documentation/SMS_invite_2.png)

3) On success sending the SMS , it will give you success message alert.

![](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%207/Documentation/SMS_invite_3.png)

4) SMS received on the friend phone.

![](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%207/Documentation/SMS_invite_4.jpg)

5) Yslow Screenshoots : 

![](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%207/Documentation/Yslow2.JPG)

![](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%207/Documentation/Yslow1.JPG)

![](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%207/Documentation/Yslow3.JPG)





