# MVC

_**MVC**_ stands for _**Model View Controller**_.

MVC pattern provides separation between parts of your code
*  _**Model**_: Model works directly with the database.In real world scenario, you will simply use model to fetch, insert, update and delete data from your database.
*  _**View**_: is the User Interface on which our customer/user can perform some actions. It contains HTML,CSS,JS, XML or any other markup language that we can use to create a beautiful user interface. It also contains code to show the data that it receives form our application. The only two things that a View has to do is to show data to the customer/user on User Interface and to respond to the events. 
*  _**Controller**_:  is the part in which we process the data after we get a request from View and before updating anything in our database with our Model. 

![](https://cdn.journaldev.com/wp-content/uploads/2017/11/MVC-Design-Pattern.png)

_**Key benefits of MVC**_ are that it allows you to:

* "attach multiple views to a model to provide different presentations" (view/model decoupling)
* "change the way a view responds to user input without changing its visual presentation" (view/controller decoupling)

### Advantages of MVC architecture:
* Development of the application becomes fast.
* Easy for multiple developers to collaborate and work together.
* Easier to Update the application.
* Easier to Debug as we have multiple levels properly written in the application.

### Disadvantages of MVC architecture:
* It is hard to understand the MVC architecture.
* Must have strict rules on methods.

# Observer Pattern 

The _**Observer Pattern**_ is a software design pattern in which an object, called the subject, maintains a list of its dependents, called observers, and notifies them automatically of any state changes, usually by calling one of their methods. Also known as: Dependents, Publish/Subscribe Part of Model/View/Controller (MVC)

The observer pattern 

* Define Subject and Observer objects, so that when a subject changes state, all registered observers are notified and updated automatically (and probably asynchronously).
* The sole responsibility of a subject is to maintain a list of observers and to notify them of state changes by calling their update() operation.
* The responsibility of observers is to register (and unregister) themselves on a subject (to get notified of state changes) and to update their state (synchronize their state with subject's state) when they are notified.
This makes subject and observers loosely coupled. Subject and observers have no explicit knowledge of each other. Observers can be added and removed independently at run-time.
This notification-registration interaction is also known as publish-subscribe.

### Advantages of Observer pattern:

* It supports the principle of loose coupling between objects that interact with each other
* It allows sending data to other objects effectively without any change in the Subject or Observer classes
* Observers can be added/removed at any point in time

### Disadvantages of the Observer pattern:

* The Observer interface has to be implemented by _ConcreteObserver_, which involves inheritance. There is no option for composition, as the Observer interface can be instantiated.
* If not correctly implemented, the Observer can add complexity and lead to inadvertent performance issues.
* In software application, notifications can, at times, be undependable and result in race conditions or inconsistency.



