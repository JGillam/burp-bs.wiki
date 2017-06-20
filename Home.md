# Burp BeanShell (BS) Extension

## Overview
Ever find that you need to modify a request beyond the built-in capabilities of Burp Suite? Burp BS is a Burp Extension that provides the [BeanShell](http://beanshell.org/) interpreter inside the Burp environment. BeanShell is a very flexible scripting language that supports both strong Java syntax as well as a loose syntax similar to JavaScript. Burp BS exposes the request object, enabling the execution of logic that is much more complex than what is naively supported within Burp.

## Thread Safety
Keep in mind that the script runs for each request and/or response in all the Burp tools (including Intruder). If you are using BS to manage logic that transcends multiple requests and/or responses (e.g. using the storage object), be sure to tune your Intruder settings to run on just one thread instead of multiple or you may get unexpected results.

## Supported Commands
Burp BS is runs within the context of the Java Virtual Machine, which means standard Java APIs are available.  Everything under the java.lang and java.util packages will be present. In addition to supporting the standard Java API, the following special objects have been made available to the Burp BS interpreter:
* request - The "request" object represents each http request.
* response - The "response" object represents each http response.
* utils - Includes some convenient utility functions for processing parts of requests and responses.
* storage - Provides a HashMap that provides state that persists between requests and responses.

Each of the functions are outlined in more detail below:

### request
__String getParam(String name)__
: Supply the name of either a URL parameter or Body (i.e. POST) parameter return its value as a String.

__setUrlParam(String name, String value)__
: Set the value of the specified parameter in the URL. This either replaces the existing value or creates a new one if one is not yet specified.

__setPostParam(String name, String value)__
: Set the value of the specified parameter in the POST body. This either replaces the existing value or creates a new one if one is not yet specified.

__String getCookie(String name)__
: Return the value of the specified cookie or an empty string if no such cookie has been set.

__setCookie(String name, String value)__
: Set the value of an existing cookie or create a new cookie entry if non exists with this name.

__removeCookie(String name, String value)__
: Set the value of an existing cookie or create a new cookie entry if none exists with this name.

__String getHeader(String name)__
: Return the value of the specified header. This is case sensitive and the name does not include the ": " characters.

__setHeader(String name, String value)__
: Set the value of an existing header or create a new one if no header by this name is specified.

__String getMethod()__
: Return the method of the request (i.e. "GET" or "POST").

__toggleMethod()__
: Switch the method of the request from "GET" to "POST" or vice-versa. This will also add or update the content length header as needed.

### response
__String getBody()__
: Returns the body of the response as a String.

__String getBodyOffset()__
: Returns the offset of the body in the response.

__String getCookie(String name)__
: Return the value of the specified cookie.

__String getHeader(String name)__
: Return the value of the specified response header.

__String getInferredMimeType()__
: Return the Mime type as inferred by the content. Uses Burp Suite's internal logic.

__String getStatedMimeType()__
: Returns the Mime type as stated in the header.

__String getMimeType()__
: Returns the stated mime type, unless it is empty in which case it returns the inferred mime type.

__int getResponseCode()__
: Returns the response code as a number.

__setHeader(String name, String value)__
: Set the value of an existing response header or create a new one if no header by this name is specified.

__setResponseCode(int code, String reason)__
: Set a new response code and reason.

### utils
__String md5(String input)__
: Calculates the md5 of the input and returns the hex String equivalent in lowercase.

__String increment(String input, int step)__
: Increment the supplied value (which must be a String) by the amount specified in "step" and return the result as a String. The "step" parameter is optional.

__String urlDecode(String input)__
: Returns the URL-decoded version of the input String.

__printOutput(String message)__
: Print a message to the Burp Extender output window.

__printError(String message)__
: Print a message to the Burp Extender error window.

### storage
Example: if there is a value that must be incremented on every request, the storage map can hold on to that value from one request to the next. Storage is accessed by using either the standard Java Map API methods or by using the BeanShell shortcuts as follows:

To set a key "x" to the value "foo" in the storage map:

    storage{"x"} = "foo";

To retrieve the value for the key "x" and assign it to y:

    y = storage{"x"};

## Caveats
The following are known issues with the current version of Burp BS extension:
1. Storage is not thread-safe. If running multiple threads (e.g. Intruder) be wary that while manipulations to the request will behave automically, the storage map may not.
2. The modified requests are not displayed anywhere inside of Burp (with the exception of the test window in Burp BS). This is by design since each tool needs its own view of the request. If you wish to see the version of each modified request, the only known workaround is to run a second instance of Burp (or any other proxy) and chain it as an upstream proxy.
3. Unfortunately error messages are not as helpful in BeanShell as they are in Java. Use the Test button to make sure you are getting the results you expect. If you aren't (especially if nothing seems to be happening) then you might need to check the syntax of your script for potential issues.