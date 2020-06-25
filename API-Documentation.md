Sign
--------------------------------------------
![image](https://user-images.githubusercontent.com/44629736/85746430-6b596780-b741-11ea-9f09-9aa184c8b956.png)

#### signin(String email, String password)
* Parameter : user email and password to sign in
* Return : none

#### saveAccountInfo(String email, String password)
* Parameter : user email and password to save account info
* return : none

#### createAccount(String email, final String password)
* Parameter : user email and password to create new account
* return : none


AR Photo Booth
--------------------------------------------
![image](https://user-images.githubusercontent.com/44629736/85746845-bc695b80-b741-11ea-8524-6cca439e4ffd.png)

#### createModel(AnchorNode anchorNode, int selected)
* Parameter : selected anchor
* Return : none

#### checkIsSupportedDeviceOrFinish(final Activity activity)
* Parameter : activity
* Return : bool (Whether or not a sceneform can be used)

#### generateFilename()
* Parameter : none
* Return : file name (form : directory path + date format file name + '_screenshot.jpg')

#### setBitmapToDisk(Bitmap bitmap, String filename)
* Parameter : bitmap and filename to save in disk
* Return : none


Parsing
--------------------------------------------
![image](https://user-images.githubusercontent.com/44629736/85747540-56310880-b742-11ea-8b3b-5c6437d6c5a7.png)

#### locationBasedData(String newURL)
* Parameter : url with data to parsing
* Return : none


Course System
--------------------------------------------
![image](https://user-images.githubusercontent.com/44629736/85747904-a4460c00-b742-11ea-8973-0d5c517fd4b3.png)

#### getString()
* Parameter : none
* Return : query string

#### fourSquareParsing(final MyCallback myCallback)
* Parameter : callback interface (use string in callback interface)
* Return : none

#### locationBasedData(String newURL)
* Parameter : data request url with content type id = 12 or 25
* Return : none


Firebase
--------------------------------------------
![image](https://user-images.githubusercontent.com/44629736/85747710-7a8ce500-b742-11ea-945f-f33097ee04fe.png)

#### CourseList(int idx)
* Parameter : course index
* Return : none

#### toMap()
* Parameter : none
* Return : HashMap<String, Object> - Data hash map to store in DB

#### ReadDB(final MyCallback myCallback)
* Parameter : callback interface (use string in callback interface)
* Return : none
