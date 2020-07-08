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

If you want to add a new member, then click Add Data, then Insert Document. Then copy the following below, fill the area where it is in [], and paste it on the pop-up. Once you are done, then click Insert.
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
const peopleCollection = db.collection('peopleData');
// This statment will manage the Member Page
  app.get('/members', function(req, res, next){
    peopleCollection.find().toArray()
    .then(results => {
      res.render('peoplePage', {
        PEOPLE: results
      });
      console.log("Serving the Members Page");
      res.status(200);
    });
  });
  
```
While other pages look complicated, this one is very simple. It will look into the peopleData that will be called peopleCollection that will be in the format of Array(and that will be called as results). Once it is found, then it will send those values to the client-side code of the following values. After that, it will render the page. 


### Code for Handlebar or Client Side
***
There are several code files that will be presented here. Please take look at it or go to the files in the code. At the same time, it would make a better understanding if you look at server-side code with the following code together. 
```
{{!People Page View Template}}
{{!peoplePage.handlebars}}

<main class="people-container">
{{#each PEOPLE}}
  {{> description}}
{{/each}}
</main>

```
If you looked at the server-side code, you will see the word, PEOPLE. Since PEOPLE is an array, it will take each array value and send it to the next file name as description.handlebars. 
```
{{!People Description Partial Template}}
{{!description.handlebars}}

<section class = "member-holder">
  <div id = "member-name">
    {{name}}
  </div>
  <div id = "member-image">
    <img src="{{source}}" />
  </div>
  <div id = "member-bio">
    {{description}}
  </div>
  <div id = "contact">
    <a href = "{{link1}}">Email</a>
  </div>
  <div id = "contact">
    <a href="{{link2}}">LinkedIn Profile</a>
  </div>
  <div id = "contact">
    <a href="{{link3}}">Social Media Account</a>
  </div>
</section>
```
As you see from the MongoDB names, it matches to each field that came from PEOPLE. 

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

### Code for Style
***
For better understanding, it will be great to look at main.handlebars, peoplePage.handlebars, and description.handlebars as looking at this code below.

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

/* Member Page Focus Setup */
.people-container{
    display: flex;
    justify-content: space-evenly;
    flex-wrap: wrap;

}

.member-holder{
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    border: 5px solid black;
    margin: 2px;
    max-width: 1000px;
    min-width: 800px;
    min-height: 200px;
    margin-top: 25px;
    margin-bottom: 25px;
    background-color: rgb(240,240,240);

}

#member-image img{
    padding-top: 10px;
    padding-left: 250px;
    padding-right: 250px;
    padding-bottom: 20px;
    width: auto;
    height: 350px;
    object-fit: cover;

}

#member-name{
    color:black;
    justify-content: flex-end;
    font-weight: bold;
    font-size: x-large;
    padding-right: 300px;
    padding-left: 300px;
    height: 30px;
    padding-top: 5px;

}

#member-bio{
    padding-right: 100px;
    padding-left: 100px;
    text-align: center;

}

#contact{
    padding: 10px;

}

```
The best way is to play around with it by entering something new inside each field and look the new look of the website. There are similar names from main.handlerbars, peoplePage.handlebars, and description.handlebars.   

### MongoDB
***
There will more detail about this part, but for now, just know that it is working. 