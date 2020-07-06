## Table of Contents

- [Overview](#Overview)
- [Maintain the Home Page](#Maintain-the-Home-Page)
- [Contribute to the Home Page](#Contribute-to-the-Home-Page)
   - [Code for Server Side](#Code-for-Server-Side)
   - [Code for Handlebar/Client Side](#Code-for-Handlebar-or-Client-Side)
   - [Code for Style](#Code-for-Style)

## Overview
This is the main page that will be presented when someone goes into the HCSA/HonorsX Website as you see below.
![Home Page](https://github.com/MrKangs/HonorsX_WebSite/blob/documentation/Documentation/Home_Page/Home_Page_1.png)
On the website, you will get four images that are related to HCSA/HonorsX with its purpose, goals, and mission statements.
![Purpose](https://github.com/MrKangs/HonorsX_WebSite/blob/documentation/Documentation/Home_Page/Home_Page_2.png)
![Goal and Mission](https://github.com/MrKangs/HonorsX_WebSite/blob/documentation/Documentation/Home_Page/Home_Page_3.png)
At the end of the website, you will get a preview of both upcoming community service and an event. 
![Upcoming stuff](https://github.com/MrKangs/HonorsX_WebSite/blob/documentation/Documentation/Home_Page/Home_Page_4.png)

## Maintain the Home Page
***
While other pages require more stuff to maintain the page up to date, this page requires barely or none. Here is the list of what to maintain. 
1. Change Images up to date.
2. Change the Goals & Mission, and purpose statement if there were any changes during the meeting.

Both of them can be maintained by accessing to MongoDB in the homeData Collection. 
If you want to change the image, you need to reupdate the image link. The order of the image will be followed from top to bottom as 1 to 4. 
If you want to change the Goals & Mission or purpose message, then change goal1, goal2, or goal3 for the goal & mission statement and intro for purpose message.
![MongoDB fHome Page](https://github.com/MrKangs/HonorsX_WebSite/blob/documentation/Documentation/Home_Page/Home_Page_MongoDB.PNG)

If you are comfortable using MongoDB and editing information on the Home page, then follow the guide that will be described under the MongoDB section that is part of the Contribute to the Home Page. 

However, using MongoDB can be confusing to people, so if you don't know how then send a Github Issue on this repository.
In the issue, you need to describe what you want to change in detail like how it is shown below. 
![Guide of How to submit a GitHub Issue](https://github.com/MrKangs/HonorsX_WebSite/blob/documentation/Documentation/Home_Page/Home_Page_edit.PNG) 
Note that the image must be given as a link, which you need to upload to the internet that can be accessed over the internet. 

## Contribute to the Home Page
***
To contribute, I would recommend you have good understanding of website development. If you are interested yet don't have the skills, then I would recommend taking CS290 Web Dev class from Oregon State University. The professor will teach the basics of how to develop a website. There will be some code that I will not mention as we go on because we are focusing only on code that are related to Home Page, not the whole thing. If you have questions about some part that was not mentioned on any part of the Wiki, please send a GitHub Issue for clarification. 

### Code for Server Side
***
Inside MongoClient.connect(), you will find the code below. This is the only part is used for the server-side code. 
```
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
As you see, there is a lot of parts that looks almost the same.
result is for the eventCollection, resultss is for the communityServiceCollection, and results is for the homeCollection.


### Code for Handlebar or Client Side
### Code for Style
### MongoDB

```
code
```