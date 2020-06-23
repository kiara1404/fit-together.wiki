I've done some research on hosting websites to deploy my application. I've looked at 
* Heroku
* Glitch
* Digital Ocean

#### Heroku

Heroku is free cloud-based application that offers free hosting for your Node.js project. It has many great aspects:
* Github intigration
* has their own CLI, you could work from your terminal with Git
* Very good documentation
* Many helpful tutorials on YouTube
* Free hosting

The free hosting comes with it's limitations though:

* 512MB of memory
* Sleeps after 30 minutes of inactivity
* Only one user
* Comes with a limit of 1,000 “dyno hours” for your entire account (if you verify with a credit card – otherwise it’s only 550)



#### Glitch

Glitch is a completely free hosting application. It's great for small projects but for more serious projects, you might want to use another platform.
Glitch has many useful features: 
* You can link your Github, Facebook and Google account to Glitch
* For instance, it has it's own in-browser code-editor. You could literally build your whole app in the browser when using Glitch.
* You can also upload an existing project and git repository.
* When you upload your repository (or files from your computer) you can still edit these with the Glitch code editor.

Also for Glitch you can find an abundance of tutorials on how to deploy your project there.
I actually wanted to try using Glitch but I constantly got an error message and I couldn't continue.  
 
![](https://github.com/kiara1404/fit-together/blob/master/img_wiki/Screenshot%202020-06-23%20at%2012.08.22.png?raw=true)


#### Digital Ocean

Digital Ocean is a popular cloud infrastructure service. It's said to be quite challenging for inexperienced users. Also, it's not free. The minimal price is $5,-
It has some other great aspects though:
* It's has a great documentation with their own tutorials.
* Also a lot of tutorials on YouTube.
* It has a community where people help each other.

But I'm not going to pay to deploy my application before I tried the other options.


### Decision

So I wanted to try Heroku and Glitch but because of the error from Glitch, I only tried Heroku. I followed a YouTube tutorial that was shared in the 'Topics doc' from backend. 
I also found working with the command line very easy after this tutorial. I did the following things:

- Downloaded NPM Heroku 
- Made a new project in the Heroku browser
- Made a new remote for my github repo
- git push heroku master in terminal 

So after these steps, my application should have been deployed but I got an error, so I typed `heroku logs --tail` and I saw some errors. 
I looked these up in Google and got an StackOverflow with some real useful tips. So the changes I needed to make to make sure it would work:
* In my package.JSON I had to make a start script: 
 
        "scripts": {
          "start": "node index.js"
         }

* After this it still didn't work, so I had to make a procfile that said `web: npm start` . 
Turns out, you have to let Heroku know where to start your application.

So here is the link to my feature: https://cmd-fit.herokuapp.com/


### Sources   
3.5 Web Application Deployment (Glitch and Heroku) - Working with Data and APIs in JavaScript. (2019, 28 juni). [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=Rz886HkV1j4&list=PLRqwX-V7Uu6YxDKpFzf_2D84p0cyk4T7X&index=20

Error when deploying app to Heroku. (2016, 6 januari). Geraadpleegd op 23 juni 2020, van https://stackoverflow.com/questions/34631300/error-when-deploying-app-to-heroku

Newcomer, C. (2020, 27 mei). 9 of the Best Node.js Hosting Platforms of 2020 (Free and Paid). Geraadpleegd op 20 juni 2020, van https://www.codeinwp.com/blog/best-nodejs-hosting/

