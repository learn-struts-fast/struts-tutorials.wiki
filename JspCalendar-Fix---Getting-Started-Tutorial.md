## Tutorial fix
Comment out these lines in the JspCalendar

//import javax.inject.Named;

//@Named("clock")

Add this to the the date.jsp file. The code goes below the </head> and <body> tags.

<%

trivera.jee.web.jsp.tutorial.JspCalendar clock = new trivera.jee.web.jsp.tutorial.JspCalendar(); request.setAttribute("clock", clock);

%>

Then re-run the app and it should work.