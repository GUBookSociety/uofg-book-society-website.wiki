# Form Implementation

Created the forms originally using the reactive tutorials found on in the angular docs, after getting an understanding of how reactive forms work, found a [tutorial](https://dottedsquirrel.com/angular/how-to-crud-in-angular-firebase-firestore/) online that implements a basic form to perform the 4 main database operations (Read,Update,Create and Delete).

To create a basic [reactive form](https://angular.io/guide/reactive-forms) the steps that should be performed are as follows 
* First ensure ReactiveForms are imported into the app module, which is already done for this app
* We will use FormGroups in this app, so import this into any component you wish to create a form for
* This FormGroup lets us group together multiple FormControls which can act as the fields for our entity in our database, this links all the fields together and makes it easier to manage the data
An example of this is as follows 
`profileForm = new FormGroup({
    firstName: new FormControl(''),
    lastName: new FormControl(''),
  });`
* These FormControl can now be accessed on the HTML of the component using `<form [formGroup]="profileForm" (ngSubmit)="onSubmit()">`
* Then input tags can be added as follows `<input type="text" formControlName="firstName">`
* This a basic example of a reactive form but for a few things to look out for, '(ngSubmit)' tells the forms what to do once the submit button is clicked, it knows this as the button is given the submit type

***
For a firebase form we need to do the following 
* Ensure firebase is installed and imported into a new service that will manage writing to and from the database
* Make sure when we create a new service it is imported into the app.module as it doesn't do this automatically 
* To properly use services, any form you want to use should be put into the service instead of a component and then the component should just _inject_ this service 
* Most of the code follows the basic reactive forms described above, but for the specific firebase stuff we can call `this.firestore.collection("items").add(data).then(res => {}, err => reject(err));`
* The 'data' will be given into a function that will call this method, the function will be called by the component that uses the service e.g. `(click)="addData(data)` which can be used in a ngFor loop to extract the dat. The addData function which is in the component will then call the a function in the service to actually add data to the firebase
* To delete the function `this.firestore.collection("items").doc(data.payload.doc.id).delete();`
* Another function should be added to the service to display the list of the items in the database, this can be done by using the code snippet `this.firestore.collection("items").snapshotCHanges();` then for whatever component wants to access this data, say our books-list, we subscribe to this service function using `getItems = () => this.bookstore.getItems().subscribe(res => (this.items = res));`

A more in depth look at all the functions can be found in the tutorial

