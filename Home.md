# Welcome to HEIDI - Heimat Digital 
### Why HEIDI? 
HEIDI - Heimat Digital is an open-source platform for cities, counties, and municipalities, offering residents digital citizen services and participation opportunities. The platform provides a range of functions accessible through a single login, enabling citizens, businesses, and associations to participate in city events and activities through digital means. These functions include booking appointments, interacting in association groups, forming carpools, and more. HEIDI is available nationwide and allows cities to customize their digital offerings by compiling modules to create tailored solutions.

### DATABASE SERVER
#### Why MYSQL? 
MySQL is a popular open-source database management system that offers scalability and reliability. It supports SQL and can be used for various purposes, such as storing user information and powering CMS or e-commerce platforms. MySQL is flexible and compatible with multiple programming languages and platforms. It also provides built-in security features and supports replication for redundancy and high availability. MySQL is free to use, modify, and distribute under GPL, with a commercial version available for those who need additional features and support. 

#### How is the data retrieved? 
When you send a request to the database in this system architecture, it first goes to the core database. The core database then checks if the request is for it. If not, it connects to the appropriate city database using a dynamically created connection string that includes the hostname, server name, and password associated with the request. Once connected to the correct city database, the requested data is retrieved and returned as a response. This means that requests are always processed through the core database first, and if the request is for a specific city, the connection string is generated to retrieve the data from the corresponding city database.

> [SystemArchitecture.pdf](https://github.com/HEIDI-Heimat-Digital/documentation/files/11675207/Flow.pdf)

> <img width="613" alt="Heidi-Heimat Digital" src="https://github.com/HEIDI-Heimat-Digital/documentation/assets/130048463/3b5777bf-0fe0-4dbd-84b0-3c24b7d6d7ce">
