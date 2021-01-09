## Our todo-list-app is an application using MVC architecture.

MVC stands for **MODEL** - **VIEW** - **CONTROLLER**.

MODEL, VIEW, and CONTROLLER are three different entities separate from each other.

![mvc model](https://www.google.com/url?sa=i&url=http%3A%2F%2Fwww.mit.edu%2F~6.005%2Ffa14%2Fclasses%2F22-graphical-user-interfaces%2F&psig=AOvVaw0LAtRnbX3OlRRA0MsTRMM1&ust=1610275674576000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCJjTnsvWju4CFQAAAAAdAAAAABAD)

MODEL and VIEW never interact together. They can do it only through CONTROLLER. MODEL and VIEW can interact only with CONTROLLER. CONTROLLER is only one entity that can interact with MODEL and VIEW and it acts as a connection between them.

**MODEL**
Model is responsible for managing the data of the application. It receives user input from the controller. It is responsible for CRUD (create, read, update, and delete) operations. Our model is using local storage to save our todos.

**VIEW**
The view is a presentation of the model in a particular format - in our case displaying All, Active, or Completed todos (route). It also lets the user interact with the displayed data.

**CONTROLLER**
The controller responds to the user input from View and performs interactions with Model. It also reads data from the Model and passing it to the view.

By using MVC architecture our application works like Single Page Application (SPA) - that means users can interact with todos without reloading the webpage.