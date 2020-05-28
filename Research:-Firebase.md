We're going to use [Firebase](https://firebase.google.com/) to act as an online database to store user and book information.

We will use the [official angular library](https://github.com/angular/angularfire) to integrate Firebase into our app. The quickstart guide can be found [here](https://github.com/angular/angularfire/blob/master/docs/install-and-setup.md).
But a summary of the main steps involves 
* Installing AngularFire using the angular ci
* Getting our firebase config information and adding it to our environments variable
* Setting up the root node to include the FireModule
* Need to look and add the individual Modules that our app requires
* Inject AngularFirestore

This page is basic research, more information on the backend implementation will be added later 