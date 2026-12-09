# Lesson: Web Application Caching

## Overview


## Web Application Caching

Sometimes the code in our stateless service is still expensive despite being stateless. For example database queries that do a lot of work or excessive rendering. A caching layer can be very beneficial in such scenarios. 
The simplest form of caching for web applications is caching a web proxy. The caching proxy is simply an HTTP server that maintains user requests in memory state. If two user request the same web page, only one request will go to your backend as the other will be serviced out of memory in the cache.


### Deploying the cache

Perhaps the simplest way to deploy the web cache is alongside each instance of your web server using for example the sidecar pattern
