MVC stands for Model View Controller. 

MVC pattern provides separation between parts of your code
*  _**Model**_: holds the models of objects represented in your app. This can represent either the data that is being transferred between the View and Controller components or any other business logic-related data.
*  _**View**_: is used for all the UI logic of the application. It is responsible to show the data present in the application.
*  _**Controller**_: responsible to accept a request from a user, modify a model and send it to the view which is shown to the user.

![](https://cdn.journaldev.com/wp-content/uploads/2017/11/MVC-Design-Pattern.png)

_**Key benefits of MVC**_ are that it allows you to:

* "attach multiple views to a model to provide different presentations" (view/model decoupling)
* "change the way a view responds to user input without changing its visual presentation" (view/controller decoupling)

The _**Observer Pattern**_ is a software design pattern in which an object, called the subject, maintains a list of its dependents, called observers, and notifies them automatically of any state changes, usually by calling one of their methods. Also known as: Dependents, Publish/Subscribe Part of Model/View/Controller (MVC)

The observer pattern 

* Define Subject and Observer objects, so that when a subject changes state, all registered observers are notified and updated automatically (and probably asynchronously).
* The sole responsibility of a subject is to maintain a list of observers and to notify them of state changes by calling their update() operation.
* The responsibility of observers is to register (and unregister) themselves on a subject (to get notified of state changes) and to update their state (synchronize their state with subject's state) when they are notified.
This makes subject and observers loosely coupled. Subject and observers have no explicit knowledge of each other. Observers can be added and removed independently at run-time.
This notification-registration interaction is also known as publish-subscribe.



