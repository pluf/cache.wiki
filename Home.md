The nature of rich web applications means that they're dynamic. No matter how efficient your application, each request will always contain more overhead than serving a static file. Usually, that's fine. But when you need your requests to be lightning fast, you need HTTP caching.

## Caching on the Shoulders of Giants

With HTTP Caching, you cache the full output of a response and bypass your application entirely on subsequent requests. Of course, caching entire responses isn't always possible for highly dynamic sites, or is it? With Edge Side Includes (ESI), you can use the power of HTTP caching on only fragments of your site.

The Pluf cache system is different because it relies on the simplicity and power of the HTTP cache as defined in RFC 7234 - Caching. Instead of reinventing a caching methodology, Pluf embraces the standard that defines basic communication on the Web. Once you understand the fundamental HTTP validation and expiration caching models, you'll be ready to master the Symfony cache system.

Since caching with HTTP isn't unique to Pluf, many articles already exist on the topic. If you're new to HTTP caching, Ryan Tomayko's article [Things Caches Do](http://2ndscale.com/writings/things-caches-do) is highly recommended . Another in-depth resource is Mark Nottingham's [Cache Tutorial](http://www.mnot.net/cache_docs/).


[RFC7234](https://tools.ietf.org/html/rfc7234)