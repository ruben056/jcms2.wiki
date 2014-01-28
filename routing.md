# public area
Uses the `org.tuckey.web.filters.urlrewrite.UrlRewriteFilter` to allow urls with logical directory structure in the public part of the website. The id of the page is extraced and the call is routed to the getPageById controller.


# admin area 
This uses the spring web annotions. As I don't currently have any configuration telling spring to scan for controllers I assume this is the default ... TODO research this.
Basically you create a servlet and use the `@WebServlet` annotation to configure the mapping and the name of the servlet.