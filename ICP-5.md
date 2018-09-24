# ICP-5
This project consisted of having an android application that will display the device's current location on a map using Google's API and also showing a snippet of information including the latitude and the longitude of the current location for where the device is. Following the tutorial, I can say that I learned a lot more about building android applications and the use for Activities, Fragments, Android Manifest xml, gradle scripts, and how all of it is supposed to come together to make an application. 

## Added code
All that was really needed from me after the tutorial was to add a few lines of code when onMapReady calls getDeviceLocation. You move the camera based off of the latitude and longitude of the last location and then add a marker with a position that is the same as the device's current location, and then add some marker information with title and snippet for to display text box above the marker.

![code](https://github.com/clszz6/CS5551_11-1_ICP5/blob/master/documentation/Screen%20Shot%202018-09-24%20at%207.22.39%20AM.png)

## In action 
Once you get the application running, it take loads the map and your current device location and you will be able to hover over the marker to get the extra information you need to see your latitude and longitude.

![action](https://github.com/clszz6/CS5551_11-1_ICP5/blob/master/documentation/Screen%20Shot%202018-09-24%20at%207.23.32%20AM.png)