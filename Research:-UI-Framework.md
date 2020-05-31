I've done lots of research on whether we should use Bootstrap or Angular Material for our UI framework, and I've just decided to use the best parts of each.

Bootstrap:
* Great responsive layout system (can get stuff where we want it fairly effortlessly, and it re-scales dependent on screen size)
* Great utility system (for aligning text, responsive margins, etc)
* Components don't work natively with Angular (need to use JavaScript or ngBootstrap)

Angular Material:
* The same components Google use
* Native integration with Angular (no additional word needed to use them)
* Only a preset number of themes (but we can make our own)
* Good number of components, but not as thorough as Bootstrap

So, I want to **use the native Angular components from Angular Material alongside the layout and utility system from Bootstrap**.

This is an example of the Angular Material components with some Bootstrap layout features. (I've changed the theme from the default violet and pink to black and blue)
<br><br>
![image](https://user-images.githubusercontent.com/3074923/83342335-2b3fca00-a2e6-11ea-84a0-eb33db2443ec.png)