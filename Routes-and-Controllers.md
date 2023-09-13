# API Routes
In technical terms, an API route is a specific endpoint or URL (Uniform Resource Locator) within an application's API (Application Programming Interface) that corresponds to a particular function or resource. These routes are defined to expose specific functionalities or data to external clients or other parts of the application.

## API routes typically consist of the following elements:

1. **HTTP Method:** It specifies the action to be performed on the resource, such as GET (retrieve data), POST (create data), PUT (update data), or DELETE (remove data).

1. **Path:** The URL path that uniquely identifies the route, such as "/users" or "/products/123".

1. **Parameters:** Optional data that can be included in the route, typically as query parameters (e.g., "?param=value") or route parameters (e.g., "/users/{userId}").

1. **Authentication:** Rules and mechanisms that determine who can access the route, often involving authentication tokens or API keys.

API routes serve as entry points for making requests to an API, and they define the contract between the client and the server regarding how data should be exchanged. These routes are an essential part of building and interacting with web services and applications.

***

# Controllers
API controllers are a fundamental component of web applications and APIs, especially in the context of the Model-View-Controller (MVC) architectural pattern. They play a crucial role in handling incoming requests, processing them, and returning appropriate responses. API controllers are a crucial part of designing and building web APIs because they define the entry points and behavior of your API. Below are the primary responsibilities of a controller.

1. **Request Handling:** API controllers are responsible for receiving incoming HTTP requests from clients (such as web browsers, mobile apps, or other services). These requests typically include information like the desired action (e.g., retrieving data, updating data) and any data parameters or payloads.
1. **Routing:** Controllers route incoming requests to the appropriate code that can handle them. They act as traffic managers, determining which part of the application should respond to a specific request based on the URL, HTTP method, and other factors.
1. **Business Logic:** Once a controller has identified the correct route for a request, it delegates the actual work or business logic to other parts of the application, such as models and services. Controllers orchestrate the flow of data and operations between different components of the application.
1. **Response Generation:** After processing the request and obtaining the necessary data, controllers are responsible for constructing and sending back an HTTP response to the client. This response often includes data (in JSON, XML, or other formats) and an appropriate HTTP status code (e.g., 200 for success, 404 for not found).
1. **Authentication and Authorization:** Controllers often handle authentication and authorization checks to ensure that the client making the request has the necessary permissions to perform the requested action.
1. **Validation & Error Handling:**  Controllers may perform validation and sanitization of incoming data to ensure it meets the required criteria and is safe to use within the application. In the event of errors or exceptions, controllers handle error responses and may log details for debugging purposes.

***

# Request Parameters and Responses
Both request and Response parameters can be of Primitive(Number, String or Boolean) and Complex data types(Object, Array or JSON).

## HTTP Response code
1. **Informational Responses (1xx)**: These codes indicate that the server has received the request and is continuing to process it. They are usually informational and rarely seen in practice.
1. **Successful Responses (2xx)**: These codes indicate that the request was successfully received, understood, and accepted by the server.
 * 200 OK: The request was successful, and the server has returned the requested data.
 * 201 Created: The request has led to the creation of a new resource on the server.
 * 204 No Content: The request was successful, but there is no data to return in the response body.
1. **Redirection Responses (3xx)**: These codes indicate that the client must take additional action to complete the request. They often involve redirection to a different URL. example (301 Moved Permanently, 302 Found (or Temporary Redirect), 303 See Other)
1. **Client Error Responses (4xx)**: These codes indicate that there was an error on the client side, such as a malformed request or unauthorized access
Example (400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found)
1. **Server Error Responses (5xx)**: These codes indicate that the server encountered an error or is otherwise incapable of performing the request.
Example (500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable)