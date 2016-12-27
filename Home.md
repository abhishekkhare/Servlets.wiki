Welcome to the Servlets wiki!

[Life Cycle](https://www.tutorialspoint.com/servlets/servlets-life-cycle.htm)

[Filters](https://www.tutorialspoint.com/servlets/servlets-writing-filters.htm)

**requestDispatcher - forward() method**

When we use forward method, request is transfer to other resource within the same server for further processing.
In case of forward, web container handle all process internally and client or browser is not involved.
When forward is called on requestdispatcher object we pass request and response objects so our old request object is present on new resource which is going to process our request.
Visually we are not able to see the forwarded address, it is transparent.
Using forward () method is faster than send redirect.
When we redirect using forward and we want to use same data in new resource we can use request.setAttribute () as we have request object available.

RequestDispatcher interface is used to forward the request to another resource that can be HTML, JSP or another servlet in the same context. We can also use this to include the content of another resource to the response. This interface is used for servlet communication within the same context.

There are two methods defined in this interface:

void forward(ServletRequest request, ServletResponse response) – forwards the request from a servlet to another resource (servlet, JSP file, or HTML file) on the server.
void include(ServletRequest request, ServletResponse response) – includes the content of a resource (servlet, JSP page, HTML file) in the response.
We can get RequestDispatcher in a servlet using ServletContext getRequestDispatcher(String path) method. The path must begin with a / and is interpreted as relative to the current context root.

**SendRedirect**

In case of sendRedirect, request is transfer to another resource to different domain or different server for further processing.
When you use sendRedirect, container transfers the request to client or browser so URL given inside the sendRedirect method is visible as a new request to the client.
In case of sendRedirect call, old request and response objects are lost because it’s treated as new request by the browser.
In address bar, we are able to see the new redirected address. It’s not transparent.
sendRedirect is slower because one extra round trip is required, because completely new request is created and old request object is lost. Two browser request required.
But in sendRedirect, if we want to use we have to store the data in session or pass along with the URL.
Which one is good?

Its depends upon the scenario that which method is more useful.

If you want control is transfer to new server or context and it is treated as completely new task then we go for Send Redirect. Generally, forward should be used if the operation can be safely repeated upon a browser reload of the web page will not affect the result.