We are writing this at the start of development for this website. Currently, we have initialised the repo and configured CI for build and testing. This page documents our plan, with the steps needed to complete this project.

### Learning
None of us know Angular, so we need to learn it! On top of that, we're all not very experienced in the creation of web apps, so this phase will consist of research and finding the best tools to make this app.

<hr>

### Requirements Elicitation
We need to figure out what everyone would want in a website. To do this, we could think amongst ourselves, seeing as we are all book society members, however we could:
* Ask in the group chat
* Ask specific members for input
* Create a Google Survey for input on certain ideas

<hr>

### Decision Making
The only main decision we need to make is the backend database we want to use. The current options are:
* Google Firebase
* AWS (Amazon Web Services)
* Microsoft Azure

However, **Firebase** is winning out, as it offers automated authentication, and is maintained by Google, who also maintain Angular.

Another decision we will eventually have to make is our UI/CSS framework. The options for this are:
* Bootstrap/ngBootstrap
* Angular Material Design

Material looks very Google (it is the framework they use for all of their websites) and integrates very well with Angular. On the other hand, Bootstrap is easier to work with (generally), but when used with Angular, is a bit more fidgety. We should look at the design for both of these and decide which would be better for what we want to do.

<hr>

### Architecture Planning
Once we have a list of requirements/features for this app, we need to plan out our architecture. With Angular, this means to plan out our components and services.

So, which services we'll need (get data from Firebase), and which components will inject that service as well as which pages will be in the app. (routing: maybe we could just have a flowchart for this)

### Design Planning
Once we have a general idea of the pages to be in the app, we should start designing these pages, _roughly_.

It isn't a problem to change design after this phase, but it'd just be a waste of time if we spend a lot of time at this stage. Also, it's very likely we'll change design after learning what we can do with animations, Bootstrap, Angular Material Design, etc. so it is an option to **go straight to core feature development**.

<hr>

### Work Delegation
Here we can see what everyone wants to start with. Throughout development of this app, we want to switch roles to give everyone an idea of what it's like to work on a particular section, so any decisions made at the start of the project won't be locked in place.

This way, everyone will know about the other bits of the app, and we'll (_hopefully_) be able to help each other when we encounter problems.

<hr>

### Database Integration and Authentication
Before we do anything, we need to figure out how to integrate our chosen backend database system with our Angular app. On top of that, we need to figure out how to do authentication so users can log in. Once we do this, and test it sufficiently, we can move onto the features of the app.

### Core Feature Development Phase
This part is ticking off all of the core features of the app. We shouldn't focus too much on UI here, just pretty much making sure all of the logic works as it should, and it is all tested appropriately.

<hr>

### UI Design Implementation
Using either Bootstrap or Angular Material to make the app look presentable.

This won't be easy: there's always tons of things to think about with responsive design, animations, etc. so this may take a while.

<hr>

### Refinement
Going through it all and making sure we're happy with everything. Also, bug fixing.

<hr>
