I have noticed how complicated it can get to use fragments. There is always a catch while rotating a device and going between one pane to multi pane, and other pane combinations. Ideally there has to be an easier way to do this without having to switch from one multi-pane Activity to a single pane Activity while still enabling to do back-stack navigation.

This project is based on a shoe store concept:

* **Stack** when fragments overlap in a container and only one is available to interact with. Just like having several boxes of shoes one on top of another.
* **Flow** when fragments are all on display in a container. Just like having shoe boxes lay in a shelf.

Then you have combinations:
* **a Flow of Stacks** a flow has several containers and each container has a stack of fragments. Think of a flow of shoe boxes having on each a stack of shoes. (the common way you have to look for your shoe size at a store)
* **a Stack of Flows** each fragment container is part of a stack and each stack can have a flow of fragments. Think instead of a stack of shoe shelves and each having a single flow of shoe boxes. (this is just an illustration).
* **more combinations can result** I know this can be very complex, and I am going to stop here.

Rotating:
Portrait and landscape can have your fragments rearrange in different ways. You need to create on each a structure. For example on landscape we define the structure of a Flow of fragments, then on portrait the structure of a Stack of the same fragments. We need to stop thinking so much on Android, and focus on data structures; That helps to understand a visualization in our code.

Think also of a shoe store stacking shoes by gender and categories. This project intends to work with multiple structures mapped through out an application. Each structure bundle can be part of an activity or a fragment alone and can be accesses anywhere as the current structure.

What is the secret recipe of a Stack? It is just a `RelativeLayout` where all your fragments live. Having one of its fragments active simply means having it displayed while the rest are hidden. This project uses an Observer Pattern which allows each Fragment to know when its being activated and deactivated, just like the way you have on an Activity onResume and onPause event handlers. The Observer Pattern applied is based on RxJava2.

How has this project being developed? It is based on increments of tests based on this book's approach: [TDD for Android](https://leanpub.com/tddforandroid). This technique emphasizes in working purely on a Java layer on top of Android where its developed and tested; thereafter, it is brought to life by using adapters. 

This project's is not going to skyrocket. It will simply expand based on a pure necessity.

 
 

 