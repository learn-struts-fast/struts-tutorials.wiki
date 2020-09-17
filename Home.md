Add this to the top of your RpsAction:

`@ExceptionMapping(exception="java.lang.NullPointerException", result = "error")`

## Welcome to Day IV!!!

Let's start today with a little review quiz.
* [Thursday Struts Quiz](https://github.com/learn-struts-fast/struts-tutorials/wiki/Thursday's-Quiz!)

Take 15 minutes to go through the quiz. That's like 70 seconds a question. So no thinking!

We will take up the quiz at about 9:45? 9:50?

## Today Agenda

Here's what we're up to today:

* Quiz
* i18n demo
* resource bundle lectures
* **THE CD APPLICATION LAB!!!**

## i18n and ApplicationResources demo

Today's main topic is i18n. 

To take an annotation based approach to Struts, these two init params must be added to the web.xml file. 

[Example web.xml with i18n and devMode params](https://github.com/learn-struts-fast/struts-tutorials/blob/master/struts-form-handling/src/main/webapp/WEB-INF/web.xml)

```
<init-param>
   <param-name>struts.custom.i18n.resources</param-name>
   <param-value>ApplicationResources</param-value>
</init-param>  
        
<init-param>
   <param-name>struts.devMode</param-name>
   <param-value>true</param-value>
</init-param>
```

I'd like you to add the following files to the root of the **resources** folder of the Roshambo app:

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

