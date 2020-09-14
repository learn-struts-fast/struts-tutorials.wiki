
## Tutorial fix

Comment out these lines in the JspCalendar

//import javax.inject.Named;

//@Named("clock")

Add this to the the date.jsp file. The code goes below the </head> and </body> tags.


</head>

`<%`

`trivera.jee.web.jsp.tutorial.JspCalendar clock = new trivera.jee.web.jsp.tutorial.JspCalendar();`
`request.setAttribute("clock", clock);`

`%>`

<body>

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

