## Welcome to Day IV!!!

Let's start today with a little review quiz. The link is at the side.
* [Thursday Struts Quiz](https://github.com/learn-struts-fast/struts-tutorials/wiki/Thursday's-Quiz!)

## Today Agenda

Here's what we're up to today:

* Quiz
* i18n demo
* resource bundle lectures
* **THE CD APPLICATION LAB!!!**

## i18n and ApplicationResources demo

Today's main topic is i18n. I'd like you to add the following files to the root of the **resources** folder of the Roshambo app:

* [ApplicationResources.properties](https://github.com/learn-struts-fast/struts-tutorials/blob/master/struts-form-handling/src/main/resources/ApplicationResources.properties)
* [ApplicationResources_fr.properties](https://github.com/learn-struts-fast/struts-tutorials/blob/master/struts-form-handling/src/main/resources/ApplicationResources_fr.properties)

In the com.mcnz.struts package, **under the resources folder**,  add the following two files:

* [package.properties](https://github.com/learn-struts-fast/struts-tutorials/blob/master/struts-form-handling/src/main/resources/com/mcnz/struts/package.properties)
* RpsAction.properties

In the RpsAction.properties add the line:

`action.greeting=Thank you for coming to the Rock Paper Scissors Page.`

Then, in the rps.jsp page put a variety of tags to invoke each action:

```
<s:textfield key="action.greeting" />
<s:text name="action.greeting" /><br/>

<s:text name="package.greeting" /><br/>
<s:text name="global.greeting" /><br/><br/>
```
**Change the language**

You can change the language to French with the following link. Add this code to the bottom of the page:
```
<s:url action="display"  var="displayFrenchPageLink">
  <s:param name="request_locale">fr</s:param>
</s:url>
```

## Error Pages

Would it be too much to ask to add this error page to our application?

* [error.jsp](https://github.com/learn-struts-fast/struts-tutorials/blob/master/struts-form-handling/src/main/webapp/error.jsp)


## It's lab time!

It's now lab time. Three labs are on the docket:

* Lab 4: Passing the model to the view
* Lab 5: Select fields
* Lab 6: Selecting CDs

If you are really courageous, tackle Lab 7 as well. We cover i18n in more detail tomorrow, but with knowledge of custom tags you can complete it.

Let me know if you have any questions. We'll kick things off tomorrow at 9:30 am!


## Welcome to day 3!

Today is all about view components. And I'd like to really push you this morning.

Take a look at this page:

https://github.com/cameronmcnz/struts-tutorials/blob/master/roshambo/src/main/webapp/rps.jsp

How confusing is it? Can you make sense of it? Do you see how it can act as the view of a rock-paper-scissors game?

Let's try and implement the logic to support it.

Here's a start to the Action class I'd like to create today. Look at the validator and the @Results annotations. Can you make sense of it?

https://github.com/cameronmcnz/struts-tutorials/blob/master/roshambo/src/main/java/com/mcnz/struts/RpsAction.java

## Labs and lectures

Let's start off with this. Then we'll take up some of the finer points of Lab 3 and do some discussion and lectures on creating view components


## It's lab time!

We are towards the self-study end of day two. 

There are two labs for you to tackle 

* The Simple Struts App (Lab 3)
* The model and view Struts App (Lab 4)

Let me know if you have any questions. I'm monitoring the chat window and I've configured a speaker so I should be able to hear any questions that come through your microphone if you're not muted. You can always text me too, especially if you decide to tackle the labs in the evening:

289 314 5715
mail@mcnz.com

Have fun! See you at 9:30am tomorrow!

## Welcome to Day II!!!

Welcome back to day two. We'll kick things off at 9:30, as always.

### Today's Agenda

I'd like to hit the ground running today. I'd like to start off by creating a new Struts application with **Maven **and **Annotations**.

Please watch this video, because this is exactly what we're going to do. The video is fast. We will take our time creating the app together. But watch the video to see where we are going:

## Struts Hello World with Annotations Tutorial
[![Struts Hello World Annotations](http://img.youtube.com/vi/ZNJOnBM4GNw/0.jpg)](https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/Apache-Struts-25-example-with-no-Struts-config-xml-file "Struts Hello World App with Annotations")

Note that for this exercise the following components are required:

* The [Maven POM](https://github.com/learn-struts-fast/struts-tutorials/blob/master/struts-example/pom.xml) - This is all configuration
* The [web.xml](https://github.com/learn-struts-fast/struts-tutorials/blob/master/struts-example/src/main/webapp/WEB-INF/web.xml) file to configure struts
* The [index.jsp](https://github.com/learn-struts-fast/struts-tutorials/blob/master/struts-example/src/main/webapp/index.jsp) to get input
* The [Action class](https://github.com/learn-struts-fast/struts-tutorials/blob/master/struts-example/src/main/java/com/mcnz/struts/HelloAction.java) to process the request
* The [results.jsp](https://github.com/learn-struts-fast/struts-tutorials/blob/master/struts-example/src/main/webapp/results.jsp) to act as the view


```
struts-app
|
| pom.xml
|
\ - src \ - main \ - webapp 
                       + index.jsp
                       + results.jsp
                   
\ - src \ - main \ - webapp \ - WEB-INF
                                  + web.xml

\ - src \ - main \ - java \ - com \ - mcnz \ - struts
                                                 + HelloAction.java
```

               


## Ongoing Agenda

From there, our day will look something like this:

* Struts 2 Architecture
* Struts 2 Components Overview
* Creating an application
* Configuring the web.xml
* Implementing Actions
* Basic view components
* Custom tags and struts tags

The day will end with the following labs:

* The Simple Struts App
* The model and view Struts App








## Tutorial fix

Comment out these lines in the JspCalendar

//import javax.inject.Named;

//@Named("clock")

Add this to the the date.jsp file. The code goes below the `</head>` and `<body>` tags.


`<%`

`trivera.jee.web.jsp.tutorial.JspCalendar clock = new trivera.jee.web.jsp.tutorial.JspCalendar();`
`request.setAttribute("clock", clock);`

`%>`


Then re-run the app and it should work.


## It's Lab Time for Day 1!

All the lecture and demo is done for the day. Now it's time for you to concentrate on the two labs in the book:

1. Review of Servlets and JSPs on Page 20 of the Lab Guide
2. MVC and Struts on Page 27 of the Lab Guide

We will recap and review when we kick off class tomorrow morning at 9:30

## Required Viewing

Before class tomorrow I would like you to take a look at the following tutorial:

https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/Apache-Struts-25-example-with-no-Struts-config-xml-file

I would like to do that example with out some time tomorrow. The video goes over all the steps, although I do go quickly, so feel free to pause the video to absorb what is being coded.


## Welcome to the Struts course!

Class officially starts at 9:30

Go to this page in your own browser. I'll be uploading examples and providing notes and guidance through this GitHub wiki:

https://github.com/learn-struts-fast/struts-tutorials/wiki/

First things first. Make sure you can log into your virtual machine.

Here is what the computer setup looks like for those logging into the virtual machines through the web:

http://toronto.webagesolutions.com/

MACHINE NAME :: Student Name

* PC-400897-101 :: Chi 
* PC-400897-102 :: Anne 
* PC-400897-103 :: Charles 
* PC-400897-104 :: Xiujuan
* PC-400897-105 :: Manvir 
* PC-400897-106 :: Fadi 

The credentials are:

Username: LABS\wasadmin
Password: wasadmin

## My Phone Number
If there are problems throughout the course with connectivity or my audio goes off or something like that, please text me:

Cameron
289 314 5715

[![Struts Eclipse Tomcat](http://img.youtube.com/vi/ZxkkFpT3AxE/0.jpg)](http://www.youtube.com/watch?v=ZxkkFpT3AxE "Struts 2.5 with Eclipse and Tomcat")

