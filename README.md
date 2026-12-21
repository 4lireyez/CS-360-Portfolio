# CS 360 Mobile App Development Portfolio

## Project Overview

For my CS 360 project, I developed an Employee PTO mobile application using Java and Android Studio. The goal of the application was to provide employees and managers with a convenient way to access and manage workplace information through a mobile device. The app was designed to make common tasks easier, including managing employee information, viewing schedules, tracking attendance, and accessing employee dashboards.

## User Needs and Application Design

The application was designed with two different user experiences: employees and managers. Each user type needed access to different information and functionality. I developed separate dashboards to make sure users could access the features relevant to their roles.

The main screens and features included a login screen, employee dashboard, manager dashboard, shift management, and attendance tracking. I also incorporated SMS permissions as part of the application's functionality. My design focused on keeping navigation straightforward and making important features easy to locate. I wanted the application to be functional without making the user experience unnecessarily complicated.

## Development Approach

I developed the application using Java in Android Studio and used SQLite to store application data. I approached development by breaking the application into smaller components rather than trying to build everything at once. This made it easier to focus on individual features, identify errors, and make adjustments as needed.

I also implemented password protection using PBKDF2 rather than storing passwords as plain text. This helped me better understand the importance of security when developing applications that handle user information. In future projects, I plan to continue using a structured development approach and prioritize security, functionality, and usability from the beginning.

## Testing and Functionality

Throughout development, I tested individual features to make sure they worked as expected. This included checking the login functionality, database operations, employee and manager dashboards, shift creation, and attendance tracking. I also worked through the SMS permission requirements to understand how an application interacts with device permissions.

Testing was important because it helped me identify problems that were not always obvious when looking at the code alone. It also allowed me to verify that different components worked together properly. This experience reinforced the importance of testing throughout development rather than waiting until the application is finished.

## Challenges and Innovation

One challenge I encountered was getting the different application components to work together while maintaining separate functionality for employees and managers. I also had to work through database operations, authentication, and Android permissions. I addressed these challenges by troubleshooting individual components, making adjustments, and testing functionality as I developed the application.

Working through these challenges helped me become more comfortable with Android Studio and understand how different parts of a mobile application depend on one another.

## Areas of Success

I was particularly successful in developing the application's login and authentication functionality and connecting it to the SQLite database. Implementing password hashing with PBKDF2 helped me apply concepts related to application security in a practical way. I was also proud of creating separate dashboards for employees and managers because it allowed me to demonstrate how an application's design and functionality can be adapted to different user needs.

Overall, this project helped me gain practical experience with Java, Android Studio, SQLite, mobile application design, and software testing. It also gave me a better understanding of the full development process, from identifying user needs to building and testing a functional application.
