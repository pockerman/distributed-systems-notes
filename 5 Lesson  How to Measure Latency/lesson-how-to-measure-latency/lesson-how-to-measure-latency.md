# Lesson: How to Measure Latency

Measuring latency
The key to measuring latency is clearly defining what to measure based on what you
need to optimize for and controlling the environment accordingly. For example, if a
fast user experience with a responsive UI is critical for your application, you should
measure latency as the user experiences it, not just the latency of some part of the sys-
tem. Or if you are building an API that other systems call, you should measure latency
from the standpoint of other systems making the API call.
However, controlling the environment is tricky and can depend on your system’s
architecture. Suppose your application uses a client-server architecture. In that case,
the network latency between the client and the server can significantly impact user-­
experienced latency—this can be particularly challenging to control if communication
is happening over the public internet because you are now subject to geographic and
network latency, which we will discuss more in chapter 3. To measure the request pro-
cessing latency, you need to control the client’s placement and what other applications
are running on the client while you measure.
But even if you know what to measure and can control the environment, you must
also pay attention to how you measure latency. The observer effect refers to the phenome-
non where the act of measuring a system alters its behavior, thereby affecting the accu-
racy of the measurement. In latency measurement, this is particularly a problem when
a load generator or measurement tool runs on the same machine as the system under
test. This colocation consumes shared resources such as CPU, memory, and I/O band-
width, introducing additional contention and overhead that can impact the latency
results. Furthermore, the system itself may adapt to the load, meaning that observing
the system with different configurations can lead to wildly different results. It is, there-
fore, critical to isolate the measurement infrastructure from the system under test and
to pay attention to the configuration when you are measuring for reproducible results.
Coordinated omission is a problem where the tool you use to measure latency acciden-
tally coordinates with the system under measurement, resulting in outliers not being
recorded, making the latency distribution look better than it is. Coordinated omission
happens much more often than you might think. If you are unaware of the phenome-
non, you might measure latency using the following straightforward method:
Record the start timestamp S.
Send a request, and wait for a response.
Record the end timestamp E.
Report request latency as the duration between start and end, E  –  S.
The problem with this approach is that the benchmark tool coordinates with the sys-
tem because it waits for the system to respond before sending out another request.
When the system becomes slow to process requests during benchmarking, the tool
sends fewer requests to the system because of the waiting and, therefore, observes
fewer requests experiencing latency variability than in the real world. For example,
suppose the system is temporarily slower because of a garbage collection pause. With
Licensed to Alex Giavaras <a.giavaras@gmail.com>30
Chapter 2 Modeling and measuring latency
coordinated omission, we may measure only one request experiencing slowness,
whereas in the real world, it would impact many requests.
To solve coordinate omission, you can benchmark latency by sending requests at
fixed intervals
Record the start timestamp S.
Send a request.
Wait for a fixed interval, and then start a new request.
Handle responses asynchronously, recording the end timestamps E.
Report request latency as the duration between start and end, E  –  S.
For example, if you send a request every ten milliseconds and don’t wait for the
response before sending another one, you are now realistically sampling the latency
distribution. There are also other ways to compensate for coordinated omissions. For
example, a popular open source library called HdrHistogram allows you to capture a
high dynamic range histogram. With the library, you can correct for coordinated omis-
sion if you know the expected interval between two latency samples.
If you want to know more about coordinated omission and latency measurement pit-
falls, I highly recommend you to check out a presentation titled “How NOT to Measure
Latency” by Gil Tene from 2013: www.infoq.com/presentations/latency-pitfalls/.
2.6
Putting it together: Measuring network latency
Now that we understand how to measure latency, let’s put our knowledge into practice.
To keep things simple, we’ll concentrate on measuring network round-trip latency. You
may have previously used the ping command to check the round-trip latency between
two machines. This command operates by utilizing the Internet Control Message
Protocol (ICMP), which sends an echo request to an IP address and then waits for a
response. We’ll use the ping3 Python library to perform this task ourselves.
Listing 2.1 shows the complete Python program to measure the latency distribution.
The program calls the ping() function in a loop and stores the latency value in an array.
We don’t have coordinated omission because we send the ping request at fixed 1-second
intervals. However, if network latency is higher than 1 second, we do exclude those
outliers. We don’t write to a file until measurement is complete to avoid disturbing our
measurement by making the OS perform I/O by writing to disk.