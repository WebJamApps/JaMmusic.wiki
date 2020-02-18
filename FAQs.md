# Getting Started

In order for our apps to run, you'll first need to clone [web-jam-back](https://github.com/WebJamApps/web-jam-back). After opening it up in your code editor, create a file named '.env' and copy the contents of the file '.env.example' to it. All of our projects have something similar and won't build correctly without this.

In a cmd prompt, locate where you stored web-jam-back and run 'yarn install' to install the initial files and then run 'yarn start' when it's finished to start up the back. This is crucial for our other projects to run and load things properly.

For our front end, we have a few projects, but they all will follow the same logic (except JaMmusic that requires another step.)

Clone [JaMmusic](https://github.com/WebJamApps/JaMmusic) or [CollegeLutheran](https://github.com/WebJamApps/CollegeLutheran) just pending on which you want to work on, create the .env file and copy over the .env.example file, open a cmd prompt, locate the file, and initiate it with yarn install and yarn start (Like the back end). If you're working on JaMmusic, you'll also need to clone [WebJamSocket](https://github.com/WebJamApps/WebJamSocket) which is our socket cluster client.

If you want the full credentials, feel free to email [Joshua](https://github.com/JoshuaVSherman) at joshua.v.sherman@gmail.com. In order to initiate things in the admindashboard portion of our projects, you'll also need to contact him (so that he can add you as a developer in the database.)

To login to our projects, simply run the backend and frontend and locate the Google Login button to the right side of the screen, in the menu. You'll need a gmail account to log in as of right now.

If you have any issues with any of this, feel free to contact Joshua by email or on GitHub.

## Help! I installed everything, but I'm getting a ton of errors when I run it!

The most likely errors are due to not running everything that's required for the project. Our project requires a Socket Cluster Client to be running in order to connect some parts together. If you're getting the error, for example, _**Uncaught TypeError: scc.on is not a function**_ or _**Uncaught (in promise) TypeError: scc.on is not a function**_ you should clone [WebJamSocket](https://github.com/WebJamApps/WebJamSocket) and run it in conjunction with the front end.

Some other errors might occur if you don't have a .env file setup. Our projects include a file named .env.example that includes some base examples of variables needed to properly run the projects. Simply make a file named .env and copy the contents of the .env.example file over to it prior to running the project. These two things will fix the majority of problems from a fresh install.

One last thing that's needed is the backend. Some portions of the site rely on examples from our development database, and without the back end running, they won't function properly. Simply clone [web-jam-back](https://github.com/WebJamApps/web-jam-back) and run it in conjunction with the Socket Cluster Client and front end project you're working on. Remember to create .env files from the examples provided for each project too, to prevent other errors!