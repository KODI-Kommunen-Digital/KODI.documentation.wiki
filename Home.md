# Welcome to HEIDI - Heimat Digital 
### Why HEIDI? 
HEIDI - Heimat Digital is an open-source platform for cities, counties, and municipalities, offering residents digital citizen services and participation opportunities. The platform provides a range of functions accessible through a single login, enabling citizens, businesses, and associations to participate in city events and activities through digital means. These functions include booking appointments, interacting in association groups, forming carpools, and more. HEIDI is available nationwide and allows cities to customize their digital offerings by compiling modules to create tailored solutions.

### DATABASE SERVER
#### MYSQL
MySQL is a popular open-source database management system that offers scalability and reliability. It supports SQL and can be used for various purposes, such as storing user information and powering CMS or e-commerce platforms. MySQL is flexible and compatible with multiple programming languages and platforms. It also provides built-in security features and supports replication for redundancy and high availability. MySQL is free to use, modify, and distribute under GPL, with a commercial version available for those who need additional features and support. 

#### Data retrieved
When you send a request to the database in this system architecture, it first goes to the core database. The core database then checks if the request is for it. If not, it connects to the appropriate city database using a dynamically created connection string that includes the hostname, server name, and password associated with the request. Once connected to the correct city database, the requested data is retrieved and returned as a response. This means that requests are always processed through the core database first. The connection string is generated to retrieve the data from the corresponding city database if the request is for a specific city.


### BACKEND DEVELOPMENT
#### NodeJs
Node.js empowers to design of server-side apps with an event-driven, non-blocking I/O model that manages concurrent connections. It handles multiple requests simultaneously without obstructing other operations, making it suitable for scalable apps. Node.js simplifies development with JavaScript on the server side, a built-in package manager, and an extensive ecosystem of third-party libraries and frameworks. It's popular in web development, server-side scripting, API building, real-time apps, and microservices. Its multi-platform compatibility allows us to write code once and run it on various operating systems.

#### Server-side scripting

* Dynamic Web Pages: Server-side scripting enables the creation of dynamic web pages that can display customized content based on user input or database queries. The server can generate HTML, CSS, and JavaScript code on the fly, allowing for interactive and personalized user experiences.

* Data Processing and Storage: Server-side scripts are often used to process and manipulate data on the server. This can involve validating user input, performing calculations, interacting with databases, and handling file uploads.

* User Authentication and Authorization: Server-side scripting is crucial for implementing user authentication and authorization mechanisms. It allows servers to verify user credentials, manage user sessions, and control access to different parts of a web application.

* API Development: Server-side scripting is commonly used to build application programming interfaces (APIs) that allow different systems and services to communicate. APIs provide a standardized way for clients to request and receive data from the server.

> [SystemArchitecture](https://github.com/HEIDI-Heimat-Digital/documentation/files/11675207/Flow.pdf)

> <img width="613" alt="Heidi-Heimat Digital" src="https://github.com/HEIDI-Heimat-Digital/documentation/assets/130048463/3b5777bf-0fe0-4dbd-84b0-3c24b7d6d7ce">

### FRONTEND DEVELOPMENT
#### HTML5, CSS3 and JavaScript
To design web pages, We use HTML and CSS. HTML structures content with tags, while CSS styles it with properties like fonts and colors. Together, they create the structure and design for the website.JavaScript is a programming language that is very versatile and is mainly used for web development. It allows interactive and dynamic elements to be added to web pages, making client-side scripting and manipulation of HTML and CSS possible.
#### ReactJs
React.js is a powerful tool for building web application user interfaces (UIs). Developed by Facebook, it has become popular due to its component-based architecture, reusability, and efficient rendering. React makes managing and maintaining large-scale applications easier with features like Virtual DOM, declarative syntax, and one-way data binding. JSX allows us to write HTML-like code within JavaScript, and React Router is a popular library for implementing routing in React applications. However, it's important to note that React.js is just one piece of the puzzle when building a complete web application. Additional tools and frameworks are needed to handle server-side logic, data storage, and API communication.
#### Tailwind CSS
Tailwind CSS is a customizable and responsive CSS framework that gives us more control over styling with utility classes instead of pre-designed components. It's great for rapidly prototyping user interfaces and ideal for front-end developers looking for a utility-first CSS framework.

### MOBILE APP DEVELOPMENT
#### Flutter
Flutter is an open-source UI software development kit (SDK) created by Google to build native mobile, web, and desktop applications from a single codebase. Flutter uses the Dart programming language and provides a rich set of pre-designed widgets and tools that make creating visually appealing and performant applications easy. With its remarkable reload for rapid development, reactive framework, and platform-specific APIs for accessing device features, Flutter has become a popular choice for cross-platform development. We can write once and deploy to multiple platforms, saving time and resources.

### CONNECTION BETWEEN UI AND BACKEND 
### REST APIs and JSON 
REST APIs use HTTP to define conventions for creating web services that can be accessed by client apps. JSON is a common format for exchanging data between client and server. It's lightweight, easy to read, and flexible, making it an excellent choice for web development.