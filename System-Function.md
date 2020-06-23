## System Function
### AR photo booth
A key function of AR photo booth is classification. Here, classification uses the mobilenet_v1 of the tensorflow <https://github.com/tensorflow/models/tree/master/research/slim/nets/mobilenet>. Mobilenet is a fast and light model suitable for use in mobile environments. MobileNet is a CNN([Convolutional Neural Networks](https://cs231n.github.io/convolutional-networks/)) architecture designed for use in places where computer performance is limited or battery performance is important. Mobilenet turns on-device and recognizes quickly.The classification identifies the environment around it. For example, things like park, sea, mountain.

Then, We need to receive the result of classifying the background as a word(string) and recommend the appropriate assets to the user. To use 3D assets, first, import .fbx files and create .sfa and .sfb files. Once the asset is compiled in .sfb format, you can build a model renderable and connect it to the node in the scene. At this time, each asset is set as a source. When a user selects an asset on the device screen, the id of the clicked asset is received and displayed on the screen.
When the user presses the camera button, the user can take a picture with the selected asset. At this time, if you proceed to screen capture for the regular view, a black screen will appear, so the user will not be able to take pictures with the asset. Therefore, we use pixelcopy to form a bitmap for the ar scene view and request to copy the view's display content to the provided bitmap. When the copy was successful, the photo was stored in a designated path of the device.

![image](https://user-images.githubusercontent.com/44629736/83740550-f5a63280-a691-11ea-832c-3884a1e06d60.png)

### Parsing

Tour API was used to import domestic tourism information into this system. Requests data with category 'tourism' and 'course' of content type of place. Then, the xml data is processed using the xml parser. Data items to be used in tourism data include map coordinates and addresses, images, telephone numbers, and titles. The data items to be used in the course data include title and image, overview, tourist attractions, and number(sequence).
After processing the data like this, we store the data in firebase. Information on tourism categories is stored in 'place_list'. The course is divided into two categories, 'course_basic_info', where you can see only the title and representative image of the course, and 'course_list', which contains the order and details of each course.

4square was used to indicate where restaurants, cafes, and hotels are located around me. We need to request a query with the current location coordinates on 4square. At this time, examples of queries include hotels, cafes, and restaurants, etc. Receive the requested data in json format and process each data to get only the place name and location coordinates. Thereafter, the processed data is connected to the map, and a marker is displayed at the corresponding location of the map.


### Map Service
This app provide various tour information on T Map

![course](https://pbs.twimg.com/media/EbNXRJnVAAE7mmL?format=jpg&name=large){: width="30%" height="30%"}

With TourAPI, this application show location information of these spots. When user tap its ping, name of location displayed above the ping.
1. Tourist spots/landmarks
2. Hotel/Food/Cafe

[Firebase](https://firebase.google.com/) is used as backend. Tourist spot data(JSON) from TourAPI are uploaded to Firebase database. Using T
 map, application get tourist spots near current location and displayed as red ping. Hotel/Food/Cafe location displaying function works as same as tourist spots displaying, but data are from [Foursquare](https://developer.foursquare.com/) API. To distinguish these categorized pings, they have different color. 
Hotel/Food/Cafe information is hidden in bottom navigation view because those information should not interrupt the tourists spots information, the main feature of this application. Hotel/Food/Cafe ping can be turned on or off when button in bottom navigation tapped. 


### Course system
Course feature suggest various touring course provided by Korea Tourism Organization. These touring course data are also from TourAPI uploaded in Firebase DB. Course feature display not only what tourist spots are included in the course but also navigation guide on T Map. By using T Map API, application display which route user should follow to complete the course. Navigation guide are displayed as red line following locations of each tourist spots from start to end. 
User can also create their own course data and share with other users. When user want to create their own course, they can create one. User can select multiple tourist spots among the spots in TourAPI. When user finish creating course, course data uploaded to Firebase  course database. Then, user can find the course they created in course list.      