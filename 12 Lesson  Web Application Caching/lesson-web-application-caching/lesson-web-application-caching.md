# Lesson: Web Application Caching

## Overview


## Web Application Caching

Sometimes the code in our stateless service is still expensive despite being stateless. For example database queries that do a lot of work or excessive rendering. A caching layer can be very beneficial in such scenarios. 
The simplest form of caching for web applications is caching a web proxy. The caching proxy is simply an HTTP server that maintains user requests in memory state. If two user request the same web page, only one request will go to your backend as the other will be serviced out of memory in the cache.


### Deploying the cache

Perhaps the simplest way to deploy the web cache is alongside each instance of your web server using for example the sidecar pattern see ( [[distributed-systems/lesson-sidecar-pattern/lesson-sidecar-pattern.md#Lesson: Sidecar Pattern]]). This is the simplest approach to implement but it comes with the fact that we will have to scale the cache at the same time as the web servers. Often this is not what we want to do. In general for our cache we want as few replicas as possible with lots of resources for each replica. For example instead of having 10 replicas with 1GB of RAM each, it is better to have two replicas with 5GB of RAM each. Why is this the case? Because every page will be stored in every replica. With 10 replicas  you will store every page 10 times reducing the overall set of pages that we can keep i9n memory in the cache. This will reduce the cache hit rate.

---
> **Remark:** Although we want a few large caches, we may want lots of small replicas of the web server. May web framewors such as NodJS can really only utilise a sin gle core  even on the same machine. Thus is makes more sense to configure your caching layer as a second stateless replicated serving tier above the web-serving tier.
---

Although caching can improve the performance of an application, it can cause problems when we need to have session tracking. If we use default IP address addinityand load balancing, all requests will be sent from the IP address of the cache not the end user of our service. If we have deployed a few large caches the IP-based affinity may mean that some replicas of the web layer see no traffic. In this case we need to use something like a cookie of HTTP header for session tracking.


## Summary

## References
