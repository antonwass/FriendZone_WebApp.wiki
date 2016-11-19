Welcome to the FriendZone_WebApp wiki!

UNDER DEVELOPMENT

FriendZone is a social community where users can meet other people, post on walls and send messages to each other in real-time!

Front-end consists of a Apache Webserver that will do load-balancing to two separate servers hosting webserver (the web-application). The webapplication is developed in Java Server Faces.

Back-end consists of two different application-servers that offers RESTful webservices to front-end. One server handles the user logic (friends, requests, walls and posts) and the other server handles chatting.

Database communication is handled by Java Persistance API with Hibernate as provider.

An SQL Server database hosted in azure is used for persistence.
