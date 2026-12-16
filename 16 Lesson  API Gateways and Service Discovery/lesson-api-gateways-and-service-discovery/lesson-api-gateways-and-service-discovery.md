# Lesson: API Gateways and Service Discovery

## Overview 

In this lesson, we discuss API gateways and service discovery. In a nutshell, the gateway manages where requests go, while service discovery helps determine which service instances are available [1]

## API Gateways and Service Discovery

### API gateways

An API gateway is an entry point between clients and a group of services. It acts as a reverse proxy: it receives a client request and routes it to the appropriate service, so the client does not need to know each service’s internal address [1]. 

A gateway can also handle shared concerns such as authentication, TLS termination, rate limiting, and logging. Some gateways combine responses from several services into one response, reducing the number of requests a client must make. These features depend on the gateway and its configuration [1]. 

A gateway adds another network hop and can become a bottleneck or a single point of failure. Running multiple gateway instances and scaling them to handle demand can reduce these risks. The gateway should not replace security checks that individual services still need to enforce [2]. 

#### API gateway example

The following example illustrates how an API gateway may be implemented:
It forwards `GET` requests to an orders or products service based on the request path. 

```python
from flask import Flask, Response, request
import requests

app = Flask(__name__)

# Fixed addresses for the backend services
services = {
    "orders": "http://localhost:5001",
    "products": "http://localhost:5002",
}

@app.get("/<service>")
def gateway(service):
    if service not in services:
        return {"error": "Unknown service"}, 404

    try:
        response = requests.get(
            f"{services[service]}/{service}",
            params=request.args,
            timeout=2,
            allow_redirects=False,
        )
        return Response(
            response.content,
            status=response.status_code,
            content_type=response.headers.get("Content-Type"),
        )
    except requests.RequestException:
        return {"error": "Service unavailable"}, 502

if __name__ == "__main__":
    app.run(port=5000)
```

The example above is obviously an oversimplification, but is shows the main job of a gateway i.e. to forward the request to the right service.

### Service discovery

Service discovery allows a client or another service to find a service without relying on a fixed instance address. This matters because instances can be added, removed, restarted, or moved. A service registry maintains information about available instances, such as their addresses and health status. Instances and their health checks can be registered with the registry, and callers can query it to find an instance [3]. 

Discovery can happen through an API or through DNS. Health checks help exclude unhealthy instances, but a discovered instance can still fail before or during a request, so callers must handle failures. For example, Consul supports both DNS and API queries, and its standard DNS discovery excludes unhealthy services [4]. 

#### Service discovery example

The following example uses Consul to find an instance of the orders service. It assumes a Consul agent is running at `localhost:8500` and that one or more orders instances, each with a health check, are already registered. Each instance should provide a `GET /orders` endpoint.

The client queries Consul for instances whose checks are passing, selects one, and sends it a request. Consul’s health API returns the service address and port for each instance. 

```python
import random
import requests

CONSUL_URL = "http://localhost:8500"

try:
    # Find orders instances whose health checks are passing
    response = requests.get(
        f"{CONSUL_URL}/v1/health/service/orders",
        params={"passing": "true"},
        timeout=2,
    )
    response.raise_for_status()
    instances = response.json()

    if not instances:
        print("No healthy orders instances found")
    else:
        instance = random.choice(instances)

        # Use the node address if no service address was registered
        address = instance["Service"]["Address"] or instance["Node"]["Address"]
        port = instance["Service"]["Port"]

        response = requests.get(
            f"http://{address}:{port}/orders",
            timeout=2,
        )
        print("Status:", response.status_code)
        print("Response:", response.text)

except requests.RequestException as error:
    print("Discovery or service request failed:", error)
```

The client knows the service name, but does not need a fixed address for an orders instance. The example selects an instance at random; a real system might use a different load-balancing strategy. A passing health check does not guarantee that the instance will still be available when the request reaches it, so the client also handles request failures.


### How they work together

For example, a client sends a request for an order to the API gateway. The gateway selects the order service using its routing rules, then uses service discovery, or a platform component that performs discovery, to find an available instance. The gateway forwards the request and returns the response to the client. The gateway manages where requests go, while service discovery helps determine which service instances are available [1]. 

#### API gateway and service discovery example

The following example combines the gateway and service discovery examples. The gateway accepts requests for orders or products, queries Consul for a healthy instance of the requested service, and forwards the request to that instance.

It assumes a Consul agent is running at `localhost:8500` and that the backend service instances and their health checks are already registered. Each backend should provide a `GET` endpoint matching its service name.

```python
import random

from flask import Flask, Response, request
import requests

app = Flask(__name__)

CONSUL_URL = "http://localhost:8500"
ALLOWED_SERVICES = {"orders", "products"}


@app.get("/<service>")
def gateway(service):
    if service not in ALLOWED_SERVICES:
        return {"error": "Unknown service"}, 404

    try:
        # Find service instances whose health checks are passing
        discovery_response = requests.get(
            f"{CONSUL_URL}/v1/health/service/{service}",
            params={"passing": "true"},
            timeout=2,
        )
        discovery_response.raise_for_status()
        instances = discovery_response.json()

        if not instances:
            return {"error": "No healthy service instances found"}, 503

        instance = random.choice(instances)
        address = instance["Service"]["Address"] or instance["Node"]["Address"]
        port = instance["Service"]["Port"]

        # Forward the request to the selected instance
        response = requests.get(
            f"http://{address}:{port}/{service}",
            params=request.args,
            timeout=2,
            allow_redirects=False,
        )
        return Response(
            response.content,
            status=response.status_code,
            content_type=response.headers.get("Content-Type"),
        )

    except requests.RequestException:
        return {"error": "Discovery or service request failed"}, 502


if __name__ == "__main__":
    app.run(port=5000)
```

For example, a request to `http://localhost:5000/orders` causes the gateway to look up healthy `orders` instances in Consul. The gateway selects one instance at random, forwards the request, and returns its response. This example handles discovery and request failures, but does not retry a failed request against another instance.

## Summary

An API gateway provides an entry point for clients and routes requests to the appropriate service. Service discovery helps the gateway or another caller find available service instances without relying on fixed addresses. Together, they allow requests to reach instances as services are added, removed, or moved. Health checks help identify available instances, but gateways and callers must still handle failures.

## References

1. [API gateways - Azure Architecture Center | Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/microservices/gateway?utm_source=openai)
2. [The API gateway pattern versus the direct client-to-microservice communication - .NET | Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/architect-microservice-container-applications/direct-client-to-microservice-communication-versus-the-api-gateway-pattern?utm_source=openai)
3. [Register services overview | Consul | HashiCorp Developer](https://developer.hashicorp.com/consul/docs/register?utm_source=openai)
4. [Consul DNS overview | Consul | HashiCorp Developer](https://developer.hashicorp.com/consul/docs/discover/dns?utm_source=openai)
5. [Troubleshoot Consul datacenter operations | Consul | HashiCorp Developer](https://developer.hashicorp.com/consul/docs/troubleshoot?utm_source=openai)

