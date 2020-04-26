As our architecture is simple rest API style architecture. So, we have to set up **frontend, backend, and database** here.
# Front-end Setup
1. Clone the develop branch of [muskdaily repo](https://github.com/mdmuidulalam/muskdaily/tree/develop)
2. Install Node.js (Recommended version: 12.16.0)
3. Install npm (Recommended version: 6.13.4)
4. In windows, set the environment variable to get node and npm accessible from any location of the computer.
5. Now go to the project directory and run ```npm install``` in terminal. It will download all the dependencies.
6. At last, run ``` npm start``` in terminal. Wala, A react site will be created in localhost port: 3000. It will be accessible by http://localhost:5000/ 

# Back-end Setup
1. Clone the develop branch of [muskdailyapi repo](https://github.com/mdmuidulalam/muskdailyapi/tree/develop)
2. Install [go](https://golang.org/doc/install)(Tested Version: 1.14.2)
3. Setup go path so that go is accessible from local work space.
4. Install [GCC](http://mingw.org/wiki/Install_MinGW). And set up environment variable.
5. Run ```go run main.go``` command on root directory. Api should be up and running on ```http://localhost:3000/```.

# API Documentation
1. API documentation should be done with Back-end Setup.
2. We have used [swaggo](https://github.com/swaggo/swag#api-operation) for documentation. So, formating and other related information are described in [swaggo](https://github.com/swaggo/swag#api-operation).
3. After changing documentation comment need to run ```swag init```. Then run the back-end application.
4. Now, if we access '/swagger/index.html', we can see the Api documentation. 

# MongoDB Setup 
1. Install MongoDB Community Server (Version: 4.2.6)
2. Start MongoDB (Normally it starts itself)
3. Setup mongodb in backend.

# Mail Service Setup


