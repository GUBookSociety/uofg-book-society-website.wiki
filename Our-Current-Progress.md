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

#### 31/05/20 - UI Framework Research (Angular Material and Bootstrap)
* Initially, we thought we would have to use one or the other between Angular Material and Bootstrap
* Angular Material allows native integration with Angular, while Bootstrap has a phenomenal layout and utility system
* After experimenting with both options, we realised we could "mix and match"
* From this, we are now using **both Angular Material and Bootstrap** in this project
* **Angular Material for components, and Bootstrap for layout/other utilities**
