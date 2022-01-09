Let's take a look at the class diagram of our project:

 <p align="center">
<img align="center" src="https://github.com/haimgoldfisher/OOP_Ex4/blob/master/diagram.png?raw=true" height=500 weight=1000/>
</p>

We would like to look at the project as four different divisions:
1. The initialization of the graph and everything it needs. Includes the objects/classes: location, node, graph, etc. And also, functions on graphs - shorstest path and dykstra. In addition, we need Pokemon and agents. They, too, fit into this division.
2. The server. Is basically our data base. From where the cases come, he gives us the problem and defines the rules of the game for us.
3. The graphical interface. The place where we can actually execute our program and present it in a way that we can understand what is actually happening on screen.
4. The fourth and most important part, the part that actually constitutes our brain. The one that connects the server, the algorithms and the graphical interface.

In this way we actually mean to say, that our project is realized through a design pattern called MVC (Model-View-Controller):

 <p align="center">
<img align="center" src="https://developer.mozilla.org/en-US/docs/Glossary/MVC/model-view-controller-light-blue.png" height=500 weight=1000/>
</p>

Note that we have created three classes named after this method (Control, Model and GUI) and perform what is assigned to each of them. If you want to read more about this method: https://developer.mozilla.org/en-US/docs/Glossary/MVC

Although we implemented this model, we found difficulties in synchronization between divisions. It seems that the server is not made properly and this causes a lot of difficulties during the running of the program. For example, we wanted to use threads but the server made a lot of errors as a result until we gave up on this idea. We are confident that with the intelligent use of threads, synchronization can be created much better and thus improve the results of the algorithm and also the visibility of the graphical interface.
