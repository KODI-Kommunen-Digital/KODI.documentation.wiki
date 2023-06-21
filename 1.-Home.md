# Welcome to HEIDI - Heimat Digital 
### Why HEIDI? 
HEIDI - Heimat Digital is an open-source platform for cities, counties, and municipalities, offering residents digital citizen services and participation opportunities. The platform provides a range of functions accessible through a single login, enabling citizens, businesses, and associations to participate in city events and activities through digital means. These functions include booking appointments, interacting in association groups, forming carpools, and more. HEIDI is available nationwide and allows cities to customize their digital offerings by compiling modules to create tailored solutions.

### HEIDI DEVELOPMENT
HEIDI - Heimat Digital utilizes Node.js and server-side scripting for hosting and backend functions, React.js with Tailwind CSS for user interface design, and REST APIs with JSON responses for efficient communication with external systems. To ensure data transmission security, SSL encryption is employed, while the Open Telecom Cloud provides a dependable and scalable infrastructure for server hosting needs. HEIDI also takes advantage of Open Telecom Cloud's virtual machines, storage options, networking capabilities, and security features to provide customized digital solutions for cities, counties, and municipalities, ensuring a robust and secure environment for the application. Furthermore, HEIDI's mobile app is now accessible on iOS and Android devices, with a visually appealing and high-performing user interface created using Flutter, a UI software development kit. Residents can utilize the app to access digital citizen services, participate in city events, schedule appointments, interact with association groups, and more.

### SYSTEM ARCHITECTURE
The system architecture provides a blueprint for development, deployment, and maintenance. If the city wants to host their data on their server, we use this database structure, then move the city schema to the city server and connect it through our core database. OAuth 2.0 is widely used for third-party authentication and authorization scenarios, allowing users to grant limited access to their data on popular platforms like Google, Facebook, and Twitter. OAuth 2.0 uses an access token and a refresh token.  After successfully logging in, the platform generates two distinct tokens: the access token and the refresh token. These tokens serve the purpose of providing secure access to the user's account while maintaining the integrity of the system's security measures. It is important to note that the access token has a brief validity period and is utilized to gain entry into the user's account, while the refresh token is responsible for generating a new access token once it has expired. This ensures that the user does not need to log in every time the access token expires.


> [SystemArchitecture](https://github.com/HEIDI-Heimat-Digital/documentation/files/11718997/updated.Heidi.pdf)

> <img width="572" alt="Heidi-system-architecture" src="https://github.com/HEIDI-Heimat-Digital/documentation/assets/130048463/c10406ee-fb7e-429f-b31e-cb1daebec718">

### DATABASE SERVER
#### MYSQL
MySQL is a popular open-source database management system that offers scalability and reliability. It supports SQL and can be used for various purposes, such as storing user information and powering CMS or e-commerce platforms. MySQL is flexible and compatible with multiple programming languages and platforms. It also provides built-in security features and supports replication for redundancy and high availability. MySQL is free to use, modify, and distribute under GPL, with a commercial version available for those who need additional features and support. 

#### Data retrieval
When you send a request to the database in this system architecture, the REST APIs check if the request is for the core or city database. If it is core, it connects to the core database. if not, it connects to the appropriate city database using a connection string that includes the hostname, server name, and password associated with the request in the core database. Once connected to the correct city database, the requested data is retrieved and returned as a response. This means that requests are always processed through the core database first. The connection string is stored to retrieve the data from the corresponding city database if the request is for a specific city.


### BACKEND DEVELOPMENT
#### NodeJs
Node.js empowers to design of server-side apps with an event-driven, non-blocking I/O model that manages concurrent connections. It handles multiple requests simultaneously without obstructing other operations, making it suitable for scalable apps. Node.js simplifies development with JavaScript on the server side, a built-in package manager, and an extensive ecosystem of third-party libraries and frameworks. It's popular in web development, server-side scripting, API building, real-time apps, and microservices. Its multi-platform compatibility allows us to write code once and run it on various operating systems.

#### Server-side scripting

* Dynamic Web Pages: Server-side scripting enables the creation of dynamic web pages that can display customized content based on user input or database queries. The server can generate HTML, CSS, and JavaScript code on the fly, allowing for interactive and personalized user experiences.

* Data Processing and Storage: Server-side scripts are often used to process and manipulate data on the server. This can involve validating user input, performing calculations, interacting with databases, and handling file uploads.

* User Authentication and Authorization: Server-side scripting is crucial for implementing user authentication and authorization mechanisms. It allows servers to verify user credentials, manage user sessions, and control access to different parts of a web application.

* API Development: Server-side scripting is commonly used to build application programming interfaces (APIs) that allow different systems and services to communicate. APIs provide a standardized way for clients to request and receive data from the server.
#### SSL
SSL is a security protocol that encrypts data, verifies server and client identity, ensures data integrity, uses certificates to establish trust, and is often used with HTTP to create secure connections.
#### CLOUD
Open Telecom Cloud is a cloud computing platform offered by Deutsche Telekom. It provides server hosting services through scalable virtual machines (VMs) with configurable resources. OTC offers storage options and networking features for efficient data management and secure communication. It also includes APIs and automation tools for easy integration and provides robust security measures and compliance standards.

### FRONTEND DEVELOPMENT
#### HTML5, CSS3 and JavaScript
To design web pages, We use HTML and CSS. HTML structures content with tags, while CSS styles it with properties like fonts and colors. Together, they create the structure and design for the website.JavaScript is a programming language that is very versatile and is mainly used for web development. It allows interactive and dynamic elements to be added to web pages, making client-side scripting and manipulation of HTML and CSS possible.
#### ReactJs
React.js is a powerful tool for building web application user interfaces (UIs). Developed by Facebook, it has become popular due to its component-based architecture, reusability, and efficient rendering. React makes managing and maintaining large-scale applications easier with features like Virtual DOM, declarative syntax, and one-way data binding. JSX allows us to write HTML-like code within JavaScript, and React Router is a popular library for implementing routing in React applications. However, it's important to note that React.js is just one piece of the puzzle when building a complete web application. Additional tools and frameworks are needed to handle server-side logic, data storage, and API communication.
#### Tailwind CSS
Tailwind CSS is a customizable and responsive CSS framework that gives us more control over styling with utility classes instead of pre-designed components. It's great for rapidly prototyping user interfaces and ideal for frontend developers looking for a utility-first CSS framework.

### MOBILE APP DEVELOPMENT
#### Flutter
Flutter is an open-source UI software development kit (SDK) created by Google to build native mobile, web, and desktop applications from a single codebase. Flutter uses the Dart programming language and provides a rich set of pre-designed widgets and tools that make creating visually appealing and performant applications easy. Flutter has become a popular choice for cross-platform development with its remarkable reload for rapid development, reactive framework, and platform-specific APIs for accessing device features. We can write once and deploy to multiple platforms, saving time and resources.

### CONNECTION BETWEEN UI AND BACKEND 
### REST APIs and JSON 
REST APIs use HTTP to define conventions for creating web services that client apps can access. JSON is a standard format for exchanging data between client and server. It's lightweight, easy to read, and flexible, making it an excellent choice for web development.

