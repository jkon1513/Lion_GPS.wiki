# Building/Operating

In order to build lionGPS on your personal machine you must follow these steps:

* download android studio IDE from [here](https://developer.android.com/studio/?gclid=CjwKCAiAjNjgBRAgEiwAGLlf2htN_RO0PtKlEKwQyc51ykEuIXrItnh52xiHQgtfbA3rOXmiCMNf-hoCd1MQAvD_BwE)
* clone the LionGps repo on to your machine
* on your android studio you must select `open project` and navigate to the LionGps repo folder that was created when you cloned. clock `open` once that folder is selected
* you should now be able to build and develop for Lion GPS
* all user stories describing functionality are listed in the `final user stories` wiki page. you operate each organically while using app. for example when you log in or make an account your operating the login story, when you make searches and are provided suggestions your operating the auto suggest story and etc. 

# Testing

All unit tests for LionGps are in the `Test` package and are run in the following manner
* in your terminal navigate to the `src` directory where the `gradlew*` executable is located
* run `./gradlew test` in the terminal to run the entire test suite
* alternatively in android studio if you open any single test class you can run them individually by clicking the play icon next to the class header, or you can even run single test methods inside of that class by clicking the small play button next to the method headers. 
