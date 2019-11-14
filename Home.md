Welcome to the amman-301d1 wiki!

You can view information about your running app using one of the heroku logs --tail.
To stop streaming the logs press control+c
We will use Node.js for our project. Node.js is an open source, cross-platform runtime environment, which allows you to build server-side and networking applications.
To create a web server you should:
1.we need to create a JavaScript file. 
2.To make sure it's working use node server.js command in your terminal.
*NOTE* Node provides you with non-blocking and event-driven behavior
*NOTE* Heroku is a cloud platform as a service. It allows you to deploy your web server, so everyone could see it.
3.after you install Heroku log in to the system from your computer: heroku login.
4.create your project directory. And then create the server.js file inside of it.
5.create the package.json file and fill it with proper information.
6.after you type in npm install, it will create node_modules folder and place all the files inside of it.
7.create an function that will handle the sending of 404 error.
8.create a function that returns the content of the requested file or the 404 error.
9.create the HTTP server.
10.start your server. --> http.createServer(<some code here>).listen(3000).
11.create an index.html file.
To start your server locally run --> node server.js. And then click the first link.
Heroku:
1.open your terminal within your project folder
2.run --> git init
3.run --> git add .
4.run --> git commit -m "your comment here"
5.to create heroku run --> heroku create
6.run --> git push heroku master
7.to ensure that at least one instance of the app is running, run --> heroku ps:scale web=1
8.choose a proper name for it by running --> heroku apps:rename yourNameHere
9.to open it run --> heroku open





