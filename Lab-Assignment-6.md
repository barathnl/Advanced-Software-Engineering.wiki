###Name : Barath Naravula Loganathan

###UMKC Student ID : 16628941

###Class Student ID : 35

***
**1) Register Page**

Below Register page is the basic empty page

![](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%206/Documentation/Signup1.png)

**2)Alert builder with Choice of Camera and Gallery**

On clicking the profile icon on the corner ,it load alert builder with Camera and Gallery option

![](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%206/Documentation/AlertBuilder.png)

**3)Camera Action**

    //Invoke camera - Code Snippet 1
     Intent cameraIntent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
     startActivityForResult(cameraIntent, TAKE_PHOTO_CODE);

    //Handling Image in camera action - Code Snippet 2
    if (requestCode == TAKE_PHOTO_CODE && resultCode == RESULT_OK && data != null) {
            photo = (Bitmap) data.getExtras().get("data");
            userImage.setImageBitmap(photo);
            Log.d("CameraDemo", "Pic saved");
        }


![](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%206/Documentation/CameraAction.png)

**4)Gallery Action**

    //Invoke Gallery of image only - Code Snippet 1
      Intent intent = new Intent();
      intent.setType("image/*");
      intent.setAction(Intent.ACTION_GET_CONTENT);//
      startActivityForResult(Intent.createChooser(intent, "Select File"),SELECT_FILE);

    //Hadling Image from Gallery - Code Snippet 2
      if(requestCode == SELECT_FILE && resultCode == RESULT_OK && data != null){
            try {
                photo = MediaStore.Images.Media.getBitmap(getApplicationContext().getContentResolver(), data.getData());
                userImage.setImageBitmap(photo);
            }catch (IOException e) {
                e.printStackTrace();
            }
        }

![](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%206/Documentation/Gallery.png)

**5)Register Power after uploading of image**

![](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%206/Documentation/Signup2.png)

**6)Map with image marker**

    mMap.addMarker(new MarkerOptions().position(userCurrentLocationCorodinates)
                .title("Your current address.").snippet(userAddress.toString())
                .icon(BitmapDescriptorFactory.fromBitmap(bmp)));

![](https://github.com/barathnl/CS5551_ASE_LabAssignments_by_Barath/blob/master/Lab%206/Documentation/Map.png)


