
![Infrastructure architecture](https://github.com/user-attachments/assets/948e380f-b4bd-41fc-8b40-5712cdf62a6e)   
*Fig. IA.1*

The Project Black Iron infrastructure architecture is quite simple, as it currently serves only a single static HTML page. However, it could also be used for a backend application and the implementation of various services in the future.

As shown in Fig. [IA.1](https://github.com/user-attachments/assets/646a5063-636f-4d60-bfb0-e940e95eb555), the project will be hosted on the AWS cloud platform, where two main functionalities will be implemented:

* Serving the latest production version of the application to clients
* Continuous integration of the project for developers

AWS instance will have Ubuntu LTS OS.

## Development part

As show in Fig. [IA.1](https://github.com/user-attachments/assets/646a5063-636f-4d60-bfb0-e940e95eb555), for Continuous integration purposes infrastructure consists of Github hosted repository, from where latest changes will be served to the AWS cloud virtual machine.

## Client

Client serving side, as show in Fig. [IA.1](https://github.com/user-attachments/assets/646a5063-636f-4d60-bfb0-e940e95eb555), of infrastructure consists of:

* HTTP server Apache (2.4.43) - for HTTP server functions;
* DNS server - [nic.lv](https://nic.lv)