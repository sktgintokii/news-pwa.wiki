## What is Progressive Web App (PWA) ?

Progressive Web Apps (PWAs) are web applications that load like regular web pages or websites but can offer the user functionality such as 

* working offline
* push notifications
* device hardware access

traditionally available only to native mobile applications.

## Why build a Progressive Web App?
### Distribution of the app
According to Google, in 2016,
1. Number of visitors among the top 1000 mobile vs web = 4M vs 11.4M
2. Average minutes spent per visitor for mobile vs web = 188.6 min vs 9.3 min

It means
1. Stronger engagement for mobile users
2. More reachable for web users

### What are the differences between web and mobile?
Web apps are
1. less reliable in terms of performance
2. without push notification

Mobile apps are
1. launchable in the application dock
2. with more engaging features, such as push notification

## Goals for PWA
1. **Reliable**

    A PWA should load instantly after it is launched, regardless of the network state.

2. **Fast**

    It should load the content within 3 seconds. [Users tend to abandoned an app if it takes more than 3 seconds](https://developers.google.com/web/fundamentals/performance/why-performance-matters/).

3. **Engaging**

    It should installable and live in user's home screen, without the need of an app store.
    It offers full screen user experience as like a native mobile app.

## How to achieve the goals?
1. **Service Worker**

    Service worker is a [web API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API) which acts as a proxy server between the web apps, browser and the network.

    It is able to create cache, intercept network requests and extend navigation events.
 
2. **Manifest**

    The [web app manifest](https://developer.mozilla.org/en-US/docs/Web/Manifest) is a simple JSON file that tells the browser about your web application and how it should behave when 'installed' on the users mobile device or desktop.

    ```js
    // Example manifest.json
    {
      "short_name": "Maps",
      "name": "Google Maps",
      "icons": [
        {
          "src": "/images/icons-192.png",
          "type": "image/png",
          "sizes": "192x192"
        },
        {
          "src": "/images/icons-512.png",
          "type": "image/png",
          "sizes": "512x512"
        }
      ],
      "start_url": "/maps/?source=pwa",
      "background_color": "#3367D6",
      "display": "standalone",
      "scope": "/maps/",
      "theme_color": "#3367D6"
    }
    ```
