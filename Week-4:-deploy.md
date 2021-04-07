
Inhoud:
* [Heroku link](https://github.com/EdizYegenoglu/ProjectTech/wiki/Week-1:-Concept#Heroku-link)
* [Hosting service](https://github.com/EdizYegenoglu/ProjectTech/wiki/Week-1:-Concept#Hosting-service)
* [Bronnen](https://github.com/EdizYegenoglu/ProjectTech/wiki/Week-1:-Concept#bronnen)

***

### heroku link
https://edizyegenoglu-projecttech.herokuapp.com/

### Hosting service
**Digital ocean**

Pros
* Developer-friendly tools and APIs
* Great documentation
* Awesome community and support.
* Nice collection of products which is growing all the atime adding new products every year.

Cons
* Some products/services available on other Cloud providers aren't available.
* New monitoring agent only works on Linux.
* There are no regions available on south America.
* They don't seem to offer enterprise-level products, even basic ones as Windows Server, MS SQL Server, Oracle products, etc.

http://trustradi.us/WTHCK

**Vercel**

Pros
* Easy to setup and very cheap. The pro version is even better.
* Deploying a serverless function to handling form and database with Vercel is very easy and much better then using other software.

Cons
* It will be confusing on how to use the platform for the first time, as not many guides and manual are available or provided by the software.
* Vercel has taken the burden of deploying websites from our heads and give us all features for lowest costs in the market.

https://www.capterra.com/p/203626/Vercel/reviews/

**Heroku**

Pros
* Continuous deployment via repositories
* Abstraction of computing resources
* Add-ons mechanism (databases, message-queue services, etc.)

Cons
* Some Heroku-specific errors are hard to debug.
* Heroku does not provide static IP addresses. For most applications this is not a concern, but in particular cases, especially around explicitly sensitive data, this makes Heroku prohibitive.
* It can get pretty expensive if you also take the actual infrastructure into the cost calculation.

https://www.trustradius.com/products/heroku-platform/reviews?qs=pros-and-cons

Ik heb zelf gekozen voor Heroku. Ik had even iets meer moeite met het opzetten dan verwacht maar met behulp van onderstaande video's kwam ik er snel weer uit. Dat Heroku constant up-to-date blijft met mijn Repository werkt fijn, zo kan ik snel mijn aanpassingen online zetten. Wel zou het handig zijn in een volgend project binnen mijn repository meerdere branches aan te maken, een offline branche en een online branche. Dit is om eventuele fouten te voorkomen die ervoor zorgen dat je site offline gaat.

### bronnen
Beste bronnen:
* https://www.youtube.com/watch?v=MxfxiR8TVNU&ab_channel=JonnyKalambay
* https://www.youtube.com/watch?v=xxua85cCiT0&ab_channel=HaryPhamDev

***

* Configuration and Config Vars | Heroku Dev Center. (z.d.). Geraadpleegd van https://devcenter.heroku.com/articles/config-vars#view-current-config-var-values
* Connecting Heroku App to Atlas MongoDB Cloud service. (2017, 10 februari). Geraadpleegd van https://stackoverflow.com/questions/42159175/connecting-heroku-app-to-atlas-mongodb-cloud-service
* Doubrovkine, D. & Daniel Doubrovkine Site GitHub @dblockdotorg. (2012, 15 november). How to Monitor 503s and Timeout Requests on Heroku - Artsy Engineering. Geraadpleegd van https://artsy.github.io/blog/2012/11/15/how-to-monitor-503s-and-timeout-on-heroku/#:%7E:text=What%20does%20503%20mean%3F,the%20application%20failed%20to%20boot.
* HaryPhamDev. (2020, 8 mei). Heroku deploy failure - Top 3 error newbies always have. Geraadpleegd van https://www.youtube.com/watch?v=xxua85cCiT0&ab_channel=HaryPhamDev
* Heroku: “No default language could be detected for this app” error thrown for node app. (2017, 12 april). Geraadpleegd van https://stackoverflow.com/questions/43362014/heroku-no-default-language-could-be-detected-for-this-app-error-thrown-for-no#:%7E:text=Heroku%20has%20a%20set%20of,the%20language%20of%20your%20app.&text=json%20to%20be%20located%20at,root%20of%20your%20git%20repository.
* How to fix an error “CODE NOT FOUND” in Vercel? (2020, 28 december). Geraadpleegd van https://stackoverflow.com/questions/65475998/how-to-fix-an-error-code-not-found-in-vercel
* Ihatetomatoes. (2020, 11 december). How to deploy Next.js App to Vercel. Geraadpleegd van https://www.youtube.com/watch?v=GfyBwnWbR5c&ab_channel=Ihatetomatoes
* Jonny Kalambay. (2018, 21 juli). Deploy your first App with Heroku and Node.js. Geraadpleegd van https://www.youtube.com/watch?v=MxfxiR8TVNU&ab_channel=JonnyKalambay
* Node.js Heroku Deployment on Mac - sh: 1: nodemon: not found / npm ERR! `nodemon fileName.js` / npm ERR! Failed at the...start script. (2019, 8 mei). Geraadpleegd van https://stackoverflow.com/questions/56047981/node-js-heroku-deployment-on-mac-sh-1-nodemon-not-found-npm-err-nodemon
* The Procfile | Heroku Dev Center. (z.d.). Geraadpleegd van https://devcenter.heroku.com/articles/procfile
* Using MongoDB Atlas on Heroku. (z.d.). Geraadpleegd van https://developer.mongodb.com/how-to/use-atlas-on-heroku/
* What is process.env.PORT in Node.js? (2013, 18 september). Geraadpleegd van https://stackoverflow.com/questions/18864677/what-is-process-env-port-in-node-js