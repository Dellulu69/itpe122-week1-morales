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
1. The URL — identify the protocol, domain name and path in your chosen URL.
Protocol: https
domain name: www.dorsu.edu.ph
path: /
2. DNS lookup — how the browser turns the domain name into the IP address you found
in A1.
Domain name is like your friend's name and with IP i could contact them, and dns finds the IP address for domain name
3. Connection —  how the browser connects to the server, and what the "S" in HTTPS
adds.

After DNS finds the IP address, the browser contacts the web server using that address. Since the website uses HTTPS, TLS (Transport Layer Security) helps establish a secure connection between the browser and the server. This protects information exchanged between them.

4. HTTP request — what the browser sends: the method (e.g. GET) and the path.
Method: GET — asks the server to retrieve something.

Path: / — asks for the homepage.
5. HTTP response — what the server sends back: the status code, headers and the
HTML.
Status code: Tells whether the request succeeded or encountered a problem.
- 200 = OK, successful.
- 301 = Redirected to another address.
- 404 = Page not found.

Headers: Provide information about the response, such as its content type.

HTML: Contains the webpage's structure and content.
6. Rendering — how the browser turns HTML and CSS into pixels (DOM, CSSOM, layout,
paint), and why it makes extra requests for CSS, JavaScript and images.
Rendering is the process of turning the website's code into the webpage you can see. The browser reads the HTML to create the page structure, processes CSS to apply styles, and then displays the text, images, colors, and layout on the screen.

## A3. URL Trace Diagram

![URL Trace Diagram](images/trace-diagram.png)


## A4. Questions
1. In your trace, which computer is the client and which is the server?
    The client is my laptop because it runs the web browser and requests the website. The server is the computer that hosts the website and sends its files and information back to my browser.

2. If the DNS lookup fails, what does the user see in the browser?
The browser would show an error saying that the website cannot be reached or that the server's IP address could not be found. This happens because DNS failed to find the IP address connected to the domain name.

3. What is the difference between status codes 200, 301 and 404? Give a real-life
situation for each.
- 200 – OK: The request was successful. Example: I visit the DOrSU homepage and it loads successfully.
- 301 – Moved Permanently: The requested page has permanently moved to another URL. Example: An old website address automatically redirects me to its new address.
- 404 – Not Found: The requested page does not exist or cannot be found. Example: I click a broken link to a page that has been deleted.

