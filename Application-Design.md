# Application Design   

Before commencing the development of our project, we had devised a security strategy based upon the two security principles: Defense in Depth and Economy of Mechanics. This chapter explores the reasoning behind our decision.

## Economy of Mechanics  

The main advantage of Economy of Mechanics was minimizing the risk of bugs and data exposure since less complexity ensures less unforeseen resulting vulnerabilities in our system. 

In order to keep the system simple we separated the concerns of Friendster and created modular components which are easy to read and test. Furthermore, to increase the efficiency of our application, we decided to create and separate our code based on the Model-View-Controller pattern.

Thus for each feature of our application we delegated presentation responsibility to the view, validation and storage of data to the model and, finally, the controller was responsible for capturing user input and updating the model. A great benefit of using MVC was the common interfaces each feature shared. This made it possible to display components dynamically depending on the requested route.

Another advantage of Economy of Mechanics was delivering maintainable, less error prone, high quality software by following recommended software design practices such as high cohesion and low coupling. 

A prime example of high cohesion is Database Manager through which all interaction with stored data is made. Another such example is the reuse of Validation Manager for multiple input fields. Both examples present high cohesion because they handle focused tasks. The application shows low coupling because a major change in the implementation of one manager class would usually not break the rest of the application. 

## Defense in Depth   

Furthermore, we selected Defense in Depth, because establishing the best possible security requires multiple layers of protection for each component of our system. With this in mind, we do multiple validation checks both on client, server side and apply additional security measures to host server. 

A great example of layered security in our application is the implementation of image handling in which we applied the numerous protection measures including:

* Validating file extension,

* Set max allowed file size,

* Random filename generation,

* Dedicated uploads folder outside the source code,

* Direct access denial via implementation of an image serving script,

* Execution denial in the uploads folder using .htaccess,

* Allow PHP read and write access for only source code and uploads folder.

This redundancy ensures that even if one or more security measures are penetrated, there are plenty of fallbacks for each feature we’ve implemented.