We started this repository on **25/05/20**. This page documents our journey in the creation of this website.

<hr>

#### 25/05/20 - Initial Project Creation
* Created Angular project and uploaded to GitHub
* Organised GitHub project

#### 26/05/20 - Continuous Integration
* Research was done on potential GitHub runners
* Attempted CircleCI, however the pricing was too steep
* Settled on GitHub Actions for CI
* Created .yaml file for automated builds
* Figured out how to run Chrome headless to configure a GUI-less runner to build an Angular project
* Configured .yaml file to execute unit and end to end tests
* **We can now build and test every push/pull request with [actions](https://github.com/GUBookSociety/uofg-book-society-website/actions)**

#### 27/05/20 - Backend Database Research (Firebase)
* Research was done possible backend database infrastructures
* The options considered were Firebase, AWS and Azure
* However upon researching, Firebase seemed the best option as it:
  * is also created by Google (as is Angular), allowing easier integration
  * will be maintained for the foreseeable future (large company: Google)
  * comes with an authentication system, stopping us from needing to create our own
* So, from this, **we have decided to use Firebase for our backend database system**

#### 30/05/20 - UI Framework Research (Angular Material and Bootstrap)
* Initially, we thought we would have to use one or the other between Angular Material and Bootstrap
* Angular Material allows native integration with Angular, while Bootstrap has a phenomenal layout and utility system
* After experimenting with both options, we realised we could "mix and match"
* From this, we are now using **both Angular Material and Bootstrap** in this project
* **Angular Material for components, and Bootstrap for layout/other utilities**

#### 10/06/20 - Initial Firebase Integration
* Luke has linked the project to Firebase
* Data can be read and displayed from the database
* Data can be deleted from the database through the app
* A form was created to also input data into the database

#### 11/06/20 - Form Page UI Overhaul
* Luke improved the UI of the current form page
* A wiki page was also written detailing how integration with Firebase was done

#### 19/06/20 - Firebase Authentication + Sign In/Sign Up UI Improvements
* Liam implemented user authentication into the app
* You can now sign in via the sign in page
* You can now make a new account via the sign up page
  * This creates a new entry in the database for that user
  * This also creates a Authentication Account that stores the password (hashed) on Firebase
* You can **block** users from accessing accounts if they aren't signed in
* You can easily get the data of the currently signed in user
  * This is done via local storage to workaround pulling from the database on every refresh
* The UI of the sign in and sign up pages were made and improved on