## Table of Contents

- [Overview](#Overview)
- [Maintain the Member Page](#Maintain-the-Member-Page)
- [Contribute to the Member Page](#Contribute-to-the-Member-Page)
   - [Code for Server Side](#Code-for-Server-Side)
   - [Code for Handlebar/Client Side](#Code-for-Handlebar-or-Client-Side)
   - [Code for Style](#Code-for-Style)

## Overview
This is the member page, where you can see who is part of the HCSA/HonorsX club. Note that these people may or may not be part of the HCSA/HonorsX club.
![Member Page](https://github.com/MrKangs/HCSA-HonorsX-Website/blob/documentation/Documentation/Member_Page/Member_Page.png)

As you see above, you can see the self-portrait of the member, their bio, and three links that are associated with them. In the bio, you will find(not in this example) what position they are held in the HCSA/HonorsX club. If you have any questions, you are welcome to contact to them over their link that is provided on this website. 


## Maintain the Member Page
***
There are several parts that you need to maintain the member page.  
1. Change Images up to date of each member.
2. Change the bio or links if they want to modify it.
3. If the member is added or removed, then you also need to do that as well. 

Both of them can be maintained by accessing MongoDB in the peopleData Collection. 
If you want to change the image, you need to reupdate the image link.
If you want to modify their bio, then rewrite the description part.
If you want to update the link of their account, then you can modify it as well. However, the order must be as the following:

1. Email link: must start with ``` "mailto:[email address]" ```
2. LinkedIn link: just the normal LinkedIn profile link
3. Social Media link: whatever it is for their profile link

If you want to remove a member, then simply click the trash icon then update the button on the bottom right on the member information box you want to remove.

If you want to add a new member, then click Add Data, then Insert Document. Then copy and fill the area where it is in [].
```
{
    "source": "[Link for Picture]",
    "name": "[name]",
    "description": "[bio]",
    "link1": "mailto:[email address]",
    "link2": "[LinkedIn Profile Link]",
    "link3": "[Social Media Link]"
}
```  

![MongoDB Member Page](https://github.com/MrKangs/HCSA-HonorsX-Website/blob/documentation/Documentation/Member_Page/Mongo_DB.png)

If you are comfortable using MongoDB and editing information on the Member page, then follow the guide that will be described under the MongoDB section that is part of the Contribute to the Member Page. 

However, using MongoDB can be confusing to people, so if you don't know how then send a Github Issue on this repository.
In the issue, you need to describe what you want to change in detail like how it is shown below. 
![Guide of How to submit a GitHub Issue](https://github.com/MrKangs/HCSA-HonorsX-Website/blob/documentation/Documentation/Member_Page/Issue.png) 
Note that the image must be given as a link, which you need to upload to the internet that can be accessed over the internet. 

## Contribute to the Member Page
***
To contribute, I would recommend you have a good understanding of website development. If you are interested yet don't have the skills, then I would recommend taking CS290 Web Dev class from Oregon State University. The professor will teach the basics of how to develop a website. There will be some code that I will not mention as we go on because we are focusing only on code that is related to Home Page, not the whole thing. If you have questions about some part that was not mentioned on any part of the Wiki, please send a GitHub Issue for clarification. 

### Code for Server-Side
***
Inside MongoClient.connect(), you will find the code below. This is the only part is used for the server-side code. 
```
// Can be found in server.js file
const db = client.db('HCSA_HonorsX');
const homeCollection = db.collection('homeData');
const eventCollection = db.collection('eventData');
const communityServiceCollection = db.collection('communityServiceData');
  app.get('/', function(req, res, next) {
    homeCollection.find().toArray()
    .then(results => {
      eventCollection.find().toArray()
      .then(result => {
        communityServiceCollection.find().toArray()
        .then(resultss => {
          res.render("homePage", {
            welcome_message: results[0].Welcome_Message,
            Intro: results[0].intro,
            goal_message: results[0].Goal_Message,
            Goal1: results[0].goal1,
            Goal2: results[0].goal2,
            Goal3: results[0].goal3,
            upcoming_event_message: results[0].Upcoming_Event_Message,
            Image1: results[0].image1,
            Image2: results[0].image2,
            Image3: results[0].image3,
            Image4: results[0].image4,
            sourceEvent: result[0].source,
            nameEvent: result[0].name,
            detailsEvent: result[0].details,
            descriptionEvent: result[0].description,
            goingEvent: result[0].going,
            faqtsEvent: "true",
            sourceCom: resultss[0].source,
            nameCom: resultss[0].name,
            detailsCom: resultss[0].details,
            descriptionCom: resultss[0].description,
            goingCom: resultss[0].going,
            faqtsCom: "true"
          });
        })

      console.log("Serving the Home Page");
      res.status(200);
    });    
  })});
```
Once we call the address that has no ending after "/", it will look into the homeCollection first. In the homeCollection, it will be on object that will be printed stuff such as welcome message and other stuff that is related to the main home page where it says results[0].
Then we that results(from homeCollection) in our hand, we will look into the eventCollection that will be called as result. This will add an event to the upcoming event and community service part. Anything that is related to result will be part of eventCollection.
Last, we look into the communityServiceCollection where it says resultss(I had to name something that is related to results but not same as result or results). This is the same as how eventCollection works except it is for the community service. 

- result is for the eventCollection
- resultss is for the communityServiceCollection
- results is for the homeCollection

Since we are calling as array for all of them, it will be called as result[] or results[] or resultss[]. Since we just want the first one for both event and community service and there is only one object in the homeData, all of them will follow the idea of [0]. 

If there is any way to make it look simple, please try and modify the code in a better way. It looks not as great as it is.


### Code for Handlebar or Client Side
***
There are several code files that will be presented here. Please take look at it or go to the files in the code. At the same time, it would make a better understanding if you look at server-side code with the following code together. 
```
{{!Home Page View Template}}
{{!homePage.handlebars}}

<main class = "home">
<div id = "welcome">
  <h1>{{welcome_message}}</h1>
</div>

<img class = "full-image" src = {{Image1}} >

<div id = "intro">
  <p>{{Intro}}
  </p>
</div>

<img id = "left-side-image" src = {{Image2}}>
<img id = "right-side-image" src = {{Image3}}>

<div id = "goals"><h2>{{goal_message}}</h2>
  <ol id = "goals-list">
    <li class = "goals-number">
        {{Goal1}}
    </li>
    <li class = "goals-number">
        {{Goal2}}
    </li>
    <li class = "goals-number">
        {{Goal3}}
    </li>
  </ol>
</div>

<img class = "full-image" src = {{Image4}}>

<section id = "peek">
  <h2 id= "sub-title">{{upcoming_event_message}}</h2>
    <div class ="all-events">
      {{> event}}
    </div>
    <div class = "all-community-services">
      {{> communityService}}
    </div>
</section>


</main>

```
If you recall from the server-side code, you see a familiar name that is inside the ```{{}}```, which means a replacement for handlebars. What goes inside,```{{}}```, will be printed to the handlebars that will be a complete HTML file yet lighter. 
You might see  ``` {{> event}}``` or ```{{> communityService}} ```. This will fill the last two code files in this section. 

```
{{!Main Layout Template}}
{{!main.handlebars}}

<!DOCTYPE html>
<html>
  <head>
    <link rel="icon" type="image/png" sizes="16x16" href="https://i.imgur.com/VXVhxFj.png">
    <link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.13.0/css/all.css" crossorigin="anonymous">
    <title>HCSA/HonorsX</title>
    <link href="https://fonts.googleapis.com/css2?family=Fira+Sans:wght@100;200;300;400;500;600;700;800;900&display=swap" rel="stylesheet">
    <link rel= "stylesheet" href = "/style.css" media="screen">
    <script src="/search_event.js" defer></script>
    <script src="/search_community_service.js" defer></script>
    <script src = "{{script}}"></script>
    <script src="https://cdn.jsdelivr.net/npm/handlebars@latest/dist/handlebars.runtime.js"></script>
    <script src="/rsvpTemplate.js" charset="utf-8" defer></script>
  </head>

  <body>

    <header>
      <a href = "/">
      <div class = "site-title">
        <img id = "head-logo" src ="https://i.imgur.com/APclw7L.png" alt= "Logo">
        <h1 id = "title-name">HCSA/HonorsX</h1>
        </div>
        </a>
      <nav class="navbar">
        <ul class="navlist">
          <li class="navitem navlink">
            <a href="/">Home</a>
          </li>
          <li class="navitem navlink">
            <a href="/events">Events</a>
          </li>
          <li class="navitem navlink">
            <a href="/community-service">Community Service</a>
          </li>
          <li class="navitem navlink">
            <a href="/members">Members</a>
          </li>

        </ul>
      </nav>
    </header>
    {{{body}}}
  </body>

</html>

```
The code above is the main page where the navigator bar and the homepage title is presented. We will go over in-depth in Error and Others Page. This code is for a reference.
```
{{!communityService.handlebars}}
<section class = "community-service-holder">
  <div id = "community-service-picture">
    <img src={{sourceCom}} />
  </div>
  <div id = "community-service-name" class="community-service-name-search">
    {{nameCom}}
  </div>
  <div id = "community-service-details">
    {{detailsCom}}
  </div>
  <div id = "community-service-description">
    {{descriptionCom}}
  </div>
  {{#unless faqtsCom}}
    <div class="going">Look whos going!</div>
  <div class="overall">
  <div class="rsvp-holder">
  <div id="community-service-rsvp" class = "community-service-rsvp-list{{@index}}">
    {{#each going}}
      {{> rsvp}}
    {{/each}}
  </div>
    </div>
    <div class="buttoninside">
    {{> button}}
    </div>
  {{/unless}}
  </div>
</section>
```
```
{{! event.handlebars}}
<section class = "event-holder">
  <div id = "event-picture">
    <img src={{sourceEvent}} />
  </div>
  <div id = "event-name" class="event-name-search">
    {{nameEvent}}
  </div>
  <div id = "event-details">
    {{detailsEvent}}
  </div>
  <div id = "event-description">
    {{descriptionEvent}}
  </div>
  {{#unless faqtsEvent}}
    <div class="going">Look whos going!</div>
  <div class="overall">
  <div class="rsvp-holder">
  <div id="event-rsvp" class = "event-rsvp-list{{@index}}">
    {{#each going}}
      {{> rsvp}}
    {{/each}}
  </div>
    </div>
    <div class="buttoninside">
    {{> button}}
    </div>
  {{/unless}}
  </div>
</section>

```
The last two codes are more focused on either the event page or community service page. However, the home page uses these codes, it will be a good reference for the server-side code. 


### Code for Style
***
For better understanding, it will be great to look at main.handlebars and homePage.handlebars as looking at this code below.

```
/* style.css*/
/* General Setup */

header{
    background-color: rgba(189, 180, 180, 0.76);
    color: black;

}

body{
    background-color: white;
    color: black;
    font-family: 'Fira Sans', sans-serif;
    margin: 0;
    font-size: large;

}

a{
    text-decoration: none;
    color: #d73f09;

}

a:hover{
    text-decoration: underline;

}

h3{
    color: #fcf6f6;

}

/* Nav Bar Set up */

.site-title{
    background-color: #d73f09;
    color: white;
    padding: 20px 30px;
    margin: 0px;
    display: flex;
    flex-wrap: wrap;

}

#head-logo{
    height: 50px;
    width: 100px;
    padding-right: 5px;
    padding-top: 5px;
}

#title-name{
    margin: 0;
    padding-top: 10px;
}

.navbar{
    background-color: #d73f09;
    font-size: 20px;
    line-height: 22px;

}

.navlist{
    margin: 0;
    padding: 10px 30px;
    border-bottom: 2px solid black;
    border-top: 2px solid black;

}

.navitem{
    display: inline-block;

}

.navlink a{
    padding: 8px 10px;
    display: inline-block;
    color: white;

}

.navlink a:hover{
    text-decoration: none;
}

/* Introduction Page Focus Setup */

.home{
    display: flex;
    justify-content: center;
    flex-wrap: wrap;

}

#welcome{
    color: #d73f09;
    font-size: xx-large;
    padding: 50px 10px;
    min-width: 805px;
}

.full-image{

    height: 10%;
    width: 90%;
    padding: 10px 50px;
    text-align: center;
    justify-content: center;

}

#intro{
    justify-content: center;
    text-align: center;
    padding: 5px 50px;
    font-size: x-large;
}

#left-side-image{
    height: 40%;
    width: 40%;
    padding: 20px 50px;
    padding-right: 30px;
    text-align: left;
    justify-content: left;

}

#right-side-image{
    height: 40%;
    width: 40%;
    padding: 20px 50px;
    padding-left: 30px;
    text-align: right;
    justify-content: right;

}

#goals{
    padding: 10px 300px
}

#goals h2{
    padding-bottom: 10px;
    text-align: center;
    margin: 0;

}

#goals-list{
    float:center;
    font-size: xx-large;

}

.goals-number{
    padding: 10px 20px;
    float: center;
    width: 750px;
    font-size: x-large;
}

#peek{
    display: flex;
    justify-content: center;
    text-align: center;
    flex-wrap: wrap;
}

#sub-title{
    width: 600px;
    font-size: xx-large;
}

```
The best way is to play around with it by entering something new inside each field and look the new look of the website. There are similar names from main.handlerbars and homePage.handlebars.   

### MongoDB
***
There will more detail about this part, but for now, just know that it is working. 