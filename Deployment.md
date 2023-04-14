# Deployment

Here I'm looking into different kind of ways to deploy my application. I will look into what different kinds of hosting services there are and their differences. I will then decide which one fits my project best. 

## Hosting services 

Hosting services are online platforms that allow you to make your websites accessible on the internet. These services provide the necessary infrastructure, such as servers and storage space, for websites to function properly and be available to users 24/7. Hosting services can range from basic shared hosting plans to more advanced dedicated or cloud hosting solutions.

Hosting services sometimes also provide maintenance, security and connectivity. This depends on which kind of plan you get to deploy your website. In my case i'm looking for a basic hosting service that's free. Here I have found a list of different hosting services:
* [Heroku](https://www.heroku.com/)
* [Google App Engine](https://cloud.google.com/appengine)
* [Microsoft Azure App Service](https://azure.microsoft.com/nl-nl/free/apps/search/?&ef_id=Cj0KCQjw2cWgBhDYARIsALggUhqrWT6UbrotjAX5IKEIU2xQovWNaj3jV_y3fuj2jMoCyQ8z3YE17yEaAg5iEALw_wcB:G:s&OCID=AIDcmmy4pl1olr_SEM_Cj0KCQjw2cWgBhDYARIsALggUhqrWT6UbrotjAX5IKEIU2xQovWNaj3jV_y3fuj2jMoCyQ8z3YE17yEaAg5iEALw_wcB:G:s&gclid=Cj0KCQjw2cWgBhDYARIsALggUhqrWT6UbrotjAX5IKEIU2xQovWNaj3jV_y3fuj2jMoCyQ8z3YE17yEaAg5iEALw_wcB)
* [DigitalOcean](https://www.digitalocean.com/try/developer-brand?utm_campaign=emea_brand_kw_en_cpc&utm_adgroup=digitalocean_exact_exact&_keyword=digitalocean&_device=c&_adposition=&utm_content=conversion&utm_medium=cpc&utm_source=google&gclid=CjwKCAjw0N6hBhAUEiwAXab-TVbTIR2HLO--9YAeXbwBTWjwYJPd46JPIKFgfOrWWcCmvfIYKMNKhBoCOlYQAvD_BwE)

After comparing all these Heroku seems like the one to go with for deploying my webapplication. I am looking for something free and easy-to-use. There are a lot of [Youtube videos](https://www.youtube.com/watch?v=DQk3zJlY-eE) about Heroku that showed me how to deploy my application. That's why I chose Heroku as my deployment service.


## Heroku

![Sz0Iblgm](https://user-images.githubusercontent.com/96078643/231910558-3e30f89f-0a26-43f2-8089-4a216cb916c5.png)
<sub>https://twitter.com/heroku</sub>

Heroku is a cloud-based platform that provides a streamlined way to deploy, manage, and scale web applications. Heroku's platform is built on top of Amazon Web Services (AWS), which provides a secure, reliable, and scalable infrastructure.

Heroku is very accessible and free. The steps to deploy your application to heroku are listed down below.

1. Sign up for a Heroku account and install the Heroku CLI on your local machine.
2. Navigate to the root directory of your web app and create a new Git repository.
3. Use the Heroku CLI to create a new Heroku app and connect it to your Git repository.
4. Specify the required dependencies and configuration for your app, such as a runtime environment, buildpacks, and environment variables.
5. Commit your changes to Git and push them to the Heroku remote repository.
6. Monitor the progress of your app deployment using the Heroku CLI or the Heroku dashboard.
7. Test your deployed app to ensure that it is working correctly.