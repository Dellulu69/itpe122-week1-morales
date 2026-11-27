# Part B — Browser DevTools

## B1. Elements

- **Website inspected:** https://www.dorsu.edu.ph/
- **Element inspected:** Main heading "Start your DOrSU journey"
- **HTML tag:** `h2`
- **Attribute:** `id="start-title"`
- **Parent element:** `div`

I changed the heading text to my full name, Raymondell Morales, using the Firefox Inspector. After reloading the page, the original heading returned because the change was temporary and only affected my browser's Developer Tools. It did not change the actual website stored on the server.

## B2. Styles

- **Color:** `rgb(68, 68, 68)`
- **Font family:** `'Source Serif 4', Georgia, serif`
- **Font size:** `32px`
- **Crossed-out CSS property:** `color: var(--navy);`

The CSS property was crossed out because another CSS rule with higher priority overrides it. I also changed the background color to light blue using the Firefox Inspector. This change was temporary and only visible in my browser.


## B3. Network

### Main HTML Request

- **Request URL:** https://dorsu.edu.ph/
- **Request Method:** GET
- **Status Code:** 200
- **HTTP Version:** HTTP/3
- **Content-Type:** text/html; charset=UTF-8
- **Server:** cloudflare

### Normal Connection

- **Total requests:** 1
- **Resource size:** 172.45 kB
- **Transferred:** 38.24 kB
- **Finish:** 2.53 seconds
- **DOMContentLoaded:** 935 ms
- **Load:** 2.56 seconds

### Slow 4G Connection

- **Resource size:** 172.45 kB
- **Transferred:** 37.40 kB
- **Finish:** 3.68 seconds
- **DOMContentLoaded:** 1.71 seconds
- **Load:** 4.70 seconds

## B4. Reflection

A website makes multiple requests because it needs different files, such as HTML, CSS, JavaScript, images, and fonts. Slow 4G makes the website take longer to load because the internet connection is slower. This can affect users in Davao Oriental who have weak or unstable internet signals because they may experience longer waiting times when opening websites.

