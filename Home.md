
# Around Me

![App icon](https://github.com/akshayjkumar/MapPlaces/blob/master/screenshots/ic_launcher.png?raw=true)

This is a simple map application that lets user search for locations or places around them. Data for location and places are fetched from Google Maps & Places APIs using Retrofit networking library for Android. Model View Presenter (MVP)  pattern is implemented in this project, using Dagger for dependency injection and Reactive extensions for asynchronous and event-based design. MVP makes view independent of the underlying data itself, making it decoupled from interfaces and data access mechanisms. This improves code Extensibility, Maintainability and Testability due to well separated layers. Realm is implemented for data persistence. Storing data is not in-scope of implemented functionalities, but will become handy for future enhancements. Data access through DAO provides functionality to fetch from both Retrofit and Realm. 

This project also includes unit tests using Robolectric, Mockito and PowerMock.


## App Screenshots
![Main Map screen](https://github.com/akshayjkumar/MapPlaces/blob/develop/screenshots/Ss2_Map.png?raw=true)

![Search for places](https://github.com/akshayjkumar/MapPlaces/blob/develop/screenshots/Ss3_Search.png?raw=true)

![Search quick peek](https://github.com/akshayjkumar/MapPlaces/blob/develop/screenshots/Ss4_Quick_Details.png?raw=true)

![More details page](https://github.com/akshayjkumar/MapPlaces/blob/develop/screenshots/Ss5_More_Details.png?raw=true)


## Project Configuration Details
Minimum SDK Version - 21
Compile SDK Version - 26
Android Studio - 2.3


## Libraries Used
1. Retrofit2 - A great networking library for Android
2. Realm - Faster and lightweight database alternative to SQLite/ ORM in Android
3. Dagger - Dependency injection
4. RxJava/ RxAndroid - Reactive extension for JVM and Android
5. Butter Knife - View injection using annotations
6. Lambok - Generate getter and setters
7. Picasso - Image library
8. Google Play Services - Map & Location
9. Mockito, Power Mock & Robolectric - Android Unit Testing

## Unit Testing

MVP pattern helps to abstract many dependencies out thereby making production code highly testable.
Unit tests are implemented using Robolectric, Mockito and PowerMocks. Unit tests for Realm is not part of this
project as data persistence is not required. However, Data access objects provides mechanism for Realm too ;). 

### Unit test cases implemented covers 
1. Models
2. Data Sources
3. Presenters and View interactions

## Troubles running Robolectric Unit tests?
It is not unusual that Robolectric tests fails due to configuration issues. Most common issues are related to accessing AndroidManifest.xml file and other project resources. Ensure that $MODULE_DIR$ is set in the test configuration.





