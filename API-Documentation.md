Sign
--------------------------------------------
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
#### locationBasedData(String newURL)
* Parameter : url with data to parsing
* Return : none


Course System
--------------------------------------------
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
#### CourseList(int idx)
* Parameter : course index
* Return : none

#### toMap()
* Parameter : none
* Return : HashMap<String, Object> - Data hash map to store in DB

#### ReadDB(final MyCallback myCallback)
* Parameter : callback interface (use string in callback interface)
* Return : none
