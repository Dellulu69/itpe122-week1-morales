# Part A — Trace a URL

## A1. DNS Lookup

Website: www.dorsu.edu.ph

Command used:

`nslookup www.dorsu.edu.ph`

Output:

```
Server:  Unknown
Address:  192.168.126.144

Non-authoritative answer:
Name:    www.dorsu.edu.ph
Addresses:  2606:4700:3036::ac43:acbf
            2606:4700:3036::6815:1e68
            104.21.30.104
            172.67.172.191
            


```



## A2. The Journey of a URL
1.
Protocol: https
domain name: www.dorsu.edu.ph
path: /
2.
Domain name is like your friend's name and with IP i could contact them, and dns finds the IP address for domain name
3.
DNS finds the IP address of the website. The "s" in https is secure.
4.
Method: GET — asks the server to retrieve something.

Path: / — asks for the homepage.
5.
Status code: Tells whether the request succeeded or encountered a problem.
- 200 = OK, successful.
- 301 = Redirected to another address.
- 404 = Page not found.

Headers: Provide information about the response, such as its content type.

HTML: Contains the webpage's structure and content.
6.
Rendering is the process of turning the website's code into the webpage you can see.

## A3. URL Trace Diagram

![URL Trace Diagram](images/trace-diagram.png)


## A4. Questions
1.
    The client is my laptop because it runs the web browser and requests the website. The server is the computer that hosts the website and sends its files and information back to my browser.

2.
The browser would show an error saying that the website cannot be reached or that the server's IP address could not be found. This happens because DNS failed to find the IP address connected to the domain name.

3.
- 200 – OK: The request was successful. Example: I visit the DOrSU homepage and it loads successfully.
- 301 – Moved Permanently: The requested page has permanently moved to another URL. Example: An old website address automatically redirects me to its new address.
- 404 – Not Found: The requested page does not exist or cannot be found. Example: I click a broken link to a page that has been deleted.

