# How To Run

Instructions for Windows System.

1. Install all prerequisites mentioned in README
2. Download/clone repository
3. Start Database Server : Go to `C:\Program Files\MongoDB\Server\4.2\bin` and open windows powershell. With powershell open, type - `./mongod --dbpath <Enter Path where you want to save database files>`. This will start your database server on default settings, so that application can use database.
4. Open 'backend' directory and then open 2 Windows powershell or CMD with admin rights, and type and enter `node app` and `node socketServer` in separate CMDs or Powershells. This will start both servers. (This project utilises 2 servers, 1 HTTP server and other socket server.)
5. In main directory, open Windows powershell or CMD and type `ng serve`. This will start angular server. 
6. Application is accessible on URL `http://localhost:4200` 

7. **NOTE 1 : Database is not attached with this project. So it will start from scratch, to see dashboards, you will have to create dummy accounts.**
8. **NOTE 2 : This Application uses GOOGLE MAPS JAVASCRIPT API for Frontend. So, you will have to use your own API KEY and enter in src/index.html in place of "ENTER YOUR GOOGLE MAPS API HERE".**

