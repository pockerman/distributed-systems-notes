# Lesson: Latency and How to Measure It

## Overview

In the previous chapter, we discussed what latency is and is not and why we care.
Latency is the time delay between a cause and its observed effect, which is context-­
specific. For example, if you browse a web page, you’re generally interested in the
request–response latency between the client and the server. For lower-level system
components, you might be interested in the latency between a packet arriving from
the network, the time it takes for the userspace application to process it, and so
on. We also discussed how latency compares to bandwidth and throughput and the
tradeoffs between latency and energy-efficiency.
In this chapter, we’ll focus on how to model and measure latency, which are essen-
tial when you’re building for low latency. First, we’ll look at two important principles

related to latency: Little’s law and Amdahl’s law. They are theoretical concepts that pro-
vide practical insights into systems design and performance. Little’s law, guiding our
system design, reveals the relationship between latency, throughput, and concurrency.
On the other hand, Amdahl’s law explores the balance between latency and parallel-
ism, showing the potential acceleration we can achieve by reducing latency or increas-
ing parallel processing.
We’ll then delve into typical sources of latency, ranging from physics to operating sys-
tem and runtime overheads, and their impact on your application’s latency. We’ll also
investigate how latency compounds and how you can measure latency correctly. Finally,
we’ll put this knowledge into action, and you’ll get to roll up your sleeves and imple-
ment a simple tool that measures network latency and visualizes it effectively to give you
a clear understanding of network latency in the experiment.

Laws of latency
When you’re building for low latency, the first question you need to ask is “What
kind of latency can I reasonably expect?” Measuring latency and attempting opti-
mizations without understanding the theoretical bounds quickly becomes a wasted
effort. Two fundamental theoretical frameworks provide essential guidance: Little’s
law, which describes the relationship between concurrency, latency, and throughput,
and Amdahl’s law, which quantifies the theoretical speedup possible through paral-
lelization. These principles serve as essential tools for establishing realistic latency
expectations for your system. Of course, as with any theoretical model, they have their
limitations and are fundamentally best used for your understanding. You should always
measure latency to validate your assumptions.

Little’s law
We use Little’s law to describe the connection between latency, throughput, and con-
currency. Little’s law is actually a theorem within mathematical queuing theory that
determines the average number of items within a system, but when I talk about Little’s
law, I’m referring to its application to computing systems.
You can express Little’s law using this straightforward equation:
In the equation, C signifies the system’s concurrency, T represents the throughput, and
L denotes the average latency. If we translate this mathematical expression into simple
language, it essentially says, “Concurrency is the product of throughput and latency.”
We discussed latency and throughput in the first chapter of this book, but what is
concurrency? Concurrency is context-specific to your application, but typically it refers
to the number of events or operations that can occur at the same time. For example, if
you have a system with a throughput of 1,000 requests/second and an average latency
of 50 milliseconds (0.05 seconds), the number of events or operations that can occur
at the same time is, as per Little’s law, 1,000 requests/second × 0.05 seconds, which is
a concurrency of 50 requests. That is, at any given point in time, your system has 50
requests queued up for processing.
As we’re primarily interested in latency in this book, we can also rephrase the equa-
tion in terms of latency:
Plotting latency as a function of throughput and concurrency, as shown in figure
2.1‚ helps illustrate the relationship. As you can see, latency increases as concurrency
increases, which is intuitive: the more work you have to do (concurrency), the longer
it takes to complete it (average latency). As concurrency increases, you must reduce
latency to improve throughput (and vice versa) or manage the queue length. For
example, if your system can process 1,000 requests/second, the average latency is 200
milliseconds with a concurrency of 200. If you can manage queue length to limit con-
currency to 100 requests/second, the average latency will be half that, or 100 millisec-
onds. Of course, if you can improve throughput from 1,000 to 2,000 requests/­second,
the average latency is also halved to 100 milliseconds. Although average latency is not
the whole story, as we will discuss soon, using Little’s law like this will help you size
out what kind of latency you can expect, given your throughput and concurrency
constraints.

A concrete way to visualize Little’s law is through processing work in queues. Figure
2.2 shows an example of a task queue with a single processor executing the work. Work
arrives at the rate of two tasks per time unit, and the processor executes one task per
time unit. In the first time step, the queue has two tasks, with the processor running
the first task. In the second time step, the queue has two new tasks, totaling three tasks,
and the processor executes the second task that arrived in the first time step, and so
on. In the fourth time step, no new items arrive in the system; otherwise, the queue
would keep growing indefinitely. From the point of view of Little’s law, latency is fixed
at one time step, and throughout is one task per time step, resulting in a concurrency
of one. The queue grows without bounds because work is arriving faster than system
concurrency.

Figure 2.3 shows the same scenario, but this
time with two processors executing the tasks.
Two tasks arrive in the system in all the time
steps, and the processors execute both. As
in figure 2.2, latency is one time step, but
throughput is doubled to two tasks per time
step, resulting in a concurrency of two. As
this is the same as the rate of tasks arriving
in the system, the queue length remains con-
stant. You would also get the same result if you
reduced latency to half a time step, meaning
that one processor could execute two tasks per
time step.
As you can see, Little’s law is an excellent
tool for modeling the relationship between

latency, throughput, and concurrency. Still, as with most models, there are cases where it
is inaccurate. One primary assumption behind Little’s law is that the mean throughput
and latency are independent over time. However, latency tends to increase in real-world
systems as concurrency increases because of various factors such as context switching,
lock serialization, and algorithmic complexity. The variability in latency can result in an
underestimation of concurrency when applying Little’s law in real-world scenarios. In
other words, remember that Little’s law, although a powerful tool, is a simplistic model
of a system, and it can break down in real-world scenarios.
2.1.2
Amdahl’s law
When building for low latency, single-threaded performance is sometimes a limiting
factor. To address the issue, you need parallel programming techniques under your
belt. As discussed in chapter 1, the single-threaded performance of CPUs has remained
relatively stagnant over the past decade and beyond because of the breakdown of Den-
nard scaling. However, we still get more computing capacity through multiple CPU
cores, which can execute work in parallel.
But how much can you speed up your application with parallelization? Amdahl’s law
is a framework for answering that question—it shows you the theoretical speedup when
parallelizing the execution of a fixed-size problem. The law is defined as follows:

fixed-size problem. The law is defined as follows:
In the equation, P is the part of your algorithm that can run in parallel, and N is the
number of execution units, such as CPUs, that can execute in parallel.
Figure 2.4 shows examples of theoretical speedup potential. If 50% of your applica-
tion logic is parallelizable, the maximum speedup is 2x. The speedups level off quickly
because you get benefits up to 8 cores, but beyond that, you’re wasting compute power.
If 95% of your application logic is parallelizable, you can achieve speedups of up to 200
cores before diminishing returns set in.
As an example, consider a backend endpoint that processes customer orders with
the following steps:
1Request parsing and validation: 5 ms
2Database lookup (query database for shipping address and pricing): 15 ms
3Order calculation and insertion: 30 ms
Total time to execute sequentially: 50 ms.
Step 2 has a dependency on step 1 because we need to parse and validate the request
before querying the database. Similarly, step 3 is dependent on step 2 because we can-
not perform order calculations before we know the price. However, we can parallelize
the database lookups in step 2 by running different queries in parallel or simply increas-
ing the number of CPUs allocated to the database engine for query execution.

We herefore, have P = 0.3, meaning that 30% of the total runtime is parallelizable (15 ms
out of 50 ms).
Plugging this into Amdahl’s law, we can see that with 2 CPU cores, we achieve a mod-
est speedup of 1.2. As we continue to increase the CPU count, we reach a speedup of
1.35 at 8 CPUs and then hit the ceiling of 1.4 at 16 CPUs, after which adding more CPUs
does not yield further speedup. That’s because the serial execution time of steps 1 and
2, which include parsing, validation, and order calculation, dominates the runtime.
Furthermore, it’s not immediately apparent whether the benefits of 8 CPUs are worth
it, as you need to double the number of CPUs for very modest gains.
A key takeaway from Amdahl’s law is that increasing parallelism does not automat-
ically reduce latency, and even when it does, the benefits have diminishing returns.
However, in cases where your application logic is highly parallelizable, there’s a clear
latency advantage to breaking up the work and executing it in parallel.

Latency distribution
You will often hear people talk about latency as a single number. For example, they
might hear people say that the round-trip latency of a network packet is 10 milliseconds
Licensed to Alex Giavaras <a.giavaras@gmail.com>20
Chapter 2 Modeling and measuring latency
or that HTTP response time is 50 milliseconds. In reality, they are talking about aver-
age latency, which is not the whole story. In fact, if you go back to the equations of
Little’s law, you will see that average latency is just the inverse of throughput. In reality,
latency is a distribution, which turns out to be really important.
Most of the time, our systems have latency variability, meaning that latency differs
depending on the state of the system and the workload. For example, as discussed in
section 2.1.1, latency can also increase due to algorithmic complexity, queuing, and
other factors as throughput increases. If we report only the average latency, we hide the
variability with a number that doesn’t reflect how the system behaves. Minimum and
maximum latency also mislead you on how the system behaves because they represent
the two extremes of the latency distribution: best case and worst case.
That’s why, when building for low latency, you must seek to understand the latency
distribution, particularly the tail latency. Typically, we talk about latency percentiles
when describing a latency-sensitive system: the 95th, 99th, or 99.9th percentile latency,
representing the latency that 95%, 99%, or 99.9% of requests have. We sometimes also
report the 100th percentile, which is the maximum latency. We call these high percen-
tiles tail latency because the percentiles are at the tail of the latency distribution. If you
have measured latency, you’ve almost certainly observed the tail latency but dismissed it
as an outlier or benchmark noise. But users experience these outliers much more often than you’d intuitively think.
Dean and Barroso describe in their seminal “The Tail at Scale” paper (2013) that
tail latency can dominate service latency when services use partitioning and parallel
execution to attempt to reduce the service latency experienced by users. While most of
our applications are at a different scale than the paper’s authors faced at Google, the
same principle applies to smaller systems. You can reduce latency by executing subtasks
of your service work in parallel, but that means your service latency will be bound by the
slowest-running subtask.
How dominant is tail latency? Let’s explore an example from Dean and Barroso’s
paper where you have a service that sends subrequests to multiple servers in parallel
and has to wait for all of them to respond to complete the service request. Typically,
each subrequest takes only ten milliseconds to respond, but there is an occasional delay,
resulting in a tail latency of one second. In a situation where only 1 out of every 100
requests experiences this delay, and with a fanout count of 100, approximately 63% of
users will encounter service latency exceeding 1 second, as shown in figure 2.5. Interest-
ingly, even when such delays are much rarer, with only 1 out of 10,000 requests affected,
with a fanout count of 2,000, approximately 18% of users will still experience this tail
latency.

When we’re processing a request and need to communicate with N
other components, we call N the fanout count. It represents how much we can
fan out work to other components. From a latency perspective, if we have to
wait for all those components to finish before we can complete the request
processing, the fanout count impacts tail latency.

The key thing to remember is that users are much more likely to experience the tail
latency of your component than you might intuitively think. Tail latency exists because
of variability in your components, which we’ll discuss next.
2.3
Common sources of latency
Once you peek under the covers, it sometimes feels incredible how many different
sources there are for latency variability. When I’ve debugged latency issues, I’ve been
surprised at how often seemingly innocent-looking code can, under the hood, have
a significant impact on tail latency. There are a wide variety of known sources, rang-
ing from global and local networking, resource sharing, background and maintenance
tasks, queuing, power limits and saving optimizations, interrupt processing, non-­
uniform memory access (NUMA) effects, garbage collection, and more. In this sec-
tion, I’ll cover the most common sources of latency across the whole stack so that you’ll
know what to look out for.

Physics
The lowest-level source of latency is the speed of light, which determines the maximum
speed at which information can travel. When building a distributed system, physics can
really get in the way of optimizing for latency! Specifically, you have to consider the
geographical distance between the different components of your system. Application
logic can run on a serverless platform, close to your user. But databases are still usually
provisioned in a database somewhere in a cloud data center, which means any business
logic that needs to fetch data is latency-bound by the time required for information
to travel from the serverless platform to the database and back. For example, suppose
you provision a database in the AWS region us-east-1 located in North Virginia (which
many services default to). In that case, only users on the US East Coast will experience
low latency. For the rest of the world, the time it takes for information to travel to the
data center and back sets a bound for the user-experienced latency.
2.3.2
CPU and hardware
The CPU and hardware components can be significant sources of latency variance,
impacting tail latency, because of all the optimizations they employ to make our sys-
tems typically run faster. The latency variability caused by the CPU and hardware can
be particularly challenging when building for low latency because the software has no
direct control over them. Instead, as a programmer, you need to be aware of these
things as you write and tune your code. There are many sources of latency, but the
main ones to focus on are CPU cache hierarchy, CPU speculative execution, and CPU
frequency scaling and hardware power saving.

CPU cache hierarchy
CPUs utilize a multilevel cache hierarchy to speed up data access by avoiding accessing
the DRAM, which takes up to 100 nanoseconds. Each level in the CPU cache hierarchy
has different characteristics. The L1 cache is the fastest and smallest, up to 200 KiB in
size with the latest generation processors, with access latency of 1–2 nanoseconds. The
last level cache (LLC) is the slowest but largest, up to tens of MiB capacity and access
latency of 10 nanoseconds or more. If the application’s working set does not fit in the
L1 cache, then code execution experiences latency variance from cache misses, which
happen when the CPU has to fetch data from a slower cache level or DRAM. Memory
access can take 1 nanosecond, 10 nanoseconds, or 100 nanoseconds, depending on
the system’s state, which impacts the tail latency. Cache misses can also happen for
instructions, which can cause significant delays because the CPU has to wait for the
instruction fetch to complete before it can proceed executing code.
Speculative execution
CPUs execute instructions and speculatively fetch memory even before they’re needed
to improve performance by keeping the CPU cores busy. Modern processors don’t wait
for one instruction to complete before starting the next. Instead, they predict what
work will be needed and begin executing it in advance. However, speculation errors
occur when the CPU guesses incorrectly, resulting in delays and wasted work, which
increases latency.
A typical example is CPU branch prediction in conditional statements. When the
processor encounters an if–else branch, it doesn’t wait to evaluate the condition.
Instead, the CPU predicts which path will be taken based on the execution history and
begins executing that code speculatively. If the prediction is correct, the results will be
ready immediately, providing a significant speedup. However, if the branch prediction
fails and the application takes the other path, the CPU must discard all the speculative
work and restart with the correct branch. This penalty can be worse than if the CPU had
waited because now it has wasted cycles on incorrect speculation and still needs to exe-
cute the actual required code.

CPU frequency scaling and hardware power saving
Energy efficiency is increasingly important in computing, so CPUs and hardware
employ various techniques to conserve energy. However, these power-saving mecha-
nisms can have a significant impact on tail latency. CPU frequency scaling is a mechanism
where CPUs run faster or slower depending on power requirements configured by
the operating system. For example, if the operating system detects that a laptop has
a low battery, it can scale down the CPU frequency to reduce power usage. Of course,
this means your application will also have higher latency than usual. Similarly, operat-
ing systems can configure the CPU clock frequency to run at a higher temperature in
scenarios with high CPU utilization. In other words, as you increase the load on your
application, observed latency is lower for short periods because the CPU runs faster.
2.3.3
Virtualization
Virtualization has become increasingly pervasive as applications use cloud computing.
With virtualization, you partition physical hardware into virtual machines. You can use
either hypervisors that utilize hardware-based virtualization (such as KVM) or contain-
ers that employ OS-based virtualization (such as Docker) to partition the hardware.
However, in both cases, sharing resources can be a significant source of latency spikes
because applications running on one virtual machine can impact the performance of
applications running on another unrelated virtual machine. When running under vir-
tualization, the following types of overhead can impact latency:
¡ Hypervisor overhead —The hypervisor is the systems software responsible for man-
aging access to physical hardware resources among multiple virtual machines
(VMs), where you can run your operating system and applications isolated from
other VMs. The hypervisor consists of a virtual machine monitor (VMM) and a
device model, and both have overheads from multiplexing the physical hardware
between multiple tenants, which can impact tail latency compared to running on
bare metal.

Resource contention—Contention can occur when multiple VMs share the same
physical resources, such as CPU, memory, and I/O. This competition over
limited resources can lead to potential delays and slow down individual VMs,
resulting in increased latency. For example, if several VMs try to access the CPU
simultaneously, some may experience delays while waiting their turn. Resource
contention is tough in cloud environments because your application cannot con-
trol how the cloud provider allocates resources. For example, a noisy neighbor
can cause latency variance, which you can observe in your application.
¡ Network and I/O latency—Virtual network switches facilitate communication
between VMs, but they can also introduce latency from CPU virtualization over-
head, queues needed for virtualization, and shared resources. Virtualized net-
work and storage devices can lead to I/O latency, as the virtualization layer must
translate I/O operations from VMs into physical operations. This translation
process adds overhead that can slow down data access and storage operations.

Hardware emulation—In scenarios where hardware resources are not fully virtual-
izable, emulation is necessary. This emulation can introduce significant latency,
requiring additional processing to simulate the hardware environment, which
can be less efficient than direct hardware access.
2.3.4
Operating system, drivers, and firmware
The operating system layer is the part of the software stack that applications cannot
change or avoid. The OS provides abstractions for applications to hide the hardware,
but it can introduce significant latency variance. Firmware is another part of the soft-
ware stack that you cannot avoid, as it runs below the OS; you also need to be mindful
of it when building for low latency. Let’s look at some causes of latency in the OS layer:
¡ Context switching—The operating system runs multiple processes and threads
on the same CPU core by switching between them, giving each a slice of CPU
time. This context switching involves saving the current thread’s state (registers,
memory mappings, and stack pointers) and then loading the state of the follow-
ing thread. Each context switch introduces latency overhead (in the order of
microseconds) and can cause cache misses as the new thread’s data displaces the
cached data of the previous thread. High-frequency context switching can create
unpredictable latency spikes in your application.

Interrupt handling—Hardware devices signal the CPU through interrupts when
they require attention, such as when network packets arrive, disk operations
complete, or timer events fire. When an interrupt occurs, the CPU immediately
stops executing your application code, saves its state, and jumps to an interrupt
handler routine. This process, known as interrupt latency, can take several micro-
seconds and happens at unpredictable times. High interrupt rates from busy net-
work interfaces or storage devices can cause latency spikes. Although operating
systems employ techniques such as interrupt affinity and interrupt coalescing to
mitigate interrupt overhead, many latency-sensitive applications opt for polling
instead of interrupts to minimize their impact.
¡ Device drivers—The device drivers are the software that controls hardware and
translates the OS interface into hardware-specific operations. However, device
drivers themselves can introduce latency spikes due to queuing, batching, and
occasionally hardware bugs. For example, when your application sends a network
request, the OS doesn’t immediately dispatch it to the network card. Instead,
the network driver may queue the packet to batch multiple requests together,
improving throughput at the cost of individual request latency. Similarly, stor-
age drivers may reorder disk operations to minimize seek times, which can cause
unpredictable delays for individual I/O operations. For latency-sensitive applica-
tions, it’s often worth testing with the hardware configuration you plan to use in a
production environment to identify these issues.
¡ Firmware—The CPU and many hardware devices, such as network cards and stor-
age, run dedicated software called the firmware, independent of the OS. The CPU
firmware can interrupt your CPU to perform its tasks, which can cause latency
variance. Similarly, storage device firmware can slow down I/O requests because
of garbage collection (GC). When building ultra–low-latency applications, ensure
that you understand the implications of the f﻿irmware in the hardware you use.
2.3.5
Managed runtime
Many popular programming languages, such as JavaScript and Python, are not com-
piled to native code but, instead, run on a managed runtime. The managed runtime
makes running code safer and provides automatic memory management. However,
some parts of the runtimes themselves can cause latency spikes in your application:
¡ Just-in-time (JIT) compilation—Managed runtimes don’t execute the program
directly. Instead, they often interpret the application code and compile it into
native code on demand (just-in-time) for optimized execution. This JIT com-
pilation step occurs transparently as the application executes, but it can cause
latency spikes because compilation takes time and happens when the runtime
decides it’s worthwhile. Your application may run at a constant speed for minutes
but then suddenly experience a pause as the JIT compiler starts to optimize a
code path. While the application likely runs faster after the compilation step, the
JIT compilation step itself can cause an unacceptable latency spike. To address
this issue, some runtimes offer ahead-of-time (AOT) compilation, allowing you
to precompile your application code before execution.

Garbage collection (GC)—Managed runtimes make the life of the programmer sim-
pler with automatic memory allocation. However, the GC step, which attempts
to free unused memory, can cause latency spikes for some duration of the GC
procedure. Today, there are a variety of GC algorithms, some designed for low
latency needs. When building for low latency, ensure you understand how the
GC algorithm works, avoid allocating memory in the fast paths, and verify you
have tuned its parameters correctly to maintain acceptable latency.
2.3.6
Application
The biggest potential for improvement most often lies in your application. However,
the specific techniques you should use really depend on what your application does,
what requirements it has for availability, fault tolerance, consistency, and so on, and
what kind of latency target you have. Most of the topics and techniques we’ll discuss in
this book look at how to optimize the latency of your application given the different
tradeoffs involved.

Compounding latency
As important as it is to know the sources of latency, it’s also crucial to understand that
delays can add up because latency compounds. Even slight delays in different system
parts can build up to ruin your latency. That’s why building a low-latency application
Licensed to Alex Giavaras <a.giavaras@gmail.com>Compounding latency
27
requires holistic thinking. We need to know the different latency components and how
they compound in order to achieve low latency:
¡ Propagation latency is the time it takes for a bit to travel from one place to another.
We can calculate propagation delay by dividing the distance D by the speed of
transmission S:
For example, as we saw with Grace Hopper’s nanosecond illustration in chapter
1, if we travel 30 centimeters (11.8 inches) at the speed of light, the propagation
delay is a nanosecond.

When you have two machines connected by an Ethernet cable, the propaga-
tion delay represents the time it takes for a packet to travel across the physical
wire. However, in most situations, network communication involves multiple
hops across various networks. The propagation delay becomes the cumulative
result of packet delays across these diverse network paths. Yet, more than the
propagation delay is needed to provide the complete picture of how long our
packet will spend in the network because each hop involves a router, which intro-
duces its internal routing latency.
¡ Transmission latency is the time it takes for the whole packet to travel between two
links, including error detection and retransmission. We can calculate the trans-
mission delay by dividing the length of the packet L by the transmission rate R:
¡ Processing latency is the time it takes to process a request actively. For example,
when processing HTTP requests, processing latency is the sum of the parts
needed to produce an HTTP response for a given HTTP request. The processing
involves HTTP protocol parsing, a routing decision to determine the semantics
of the request, parsing the payload, performing some business logic, retrieving
data from a database, and so on.

Queuing latency is the time a request spends in a queue waiting. In the previous
point, I mentioned that fetching data from a database is a component of the
HTTP request processing delay. However, that’s only partially accurate because
fetching data from a database also requires waiting for the data to arrive. You
could burn CPU time in a busy-poll loop to wait until the database returns results,
but most applications sleep and yield the CPU to other work for better through-
put and energy efficiency. The OS scheduler adds the application’s process to its
internal queue to make an application sleep. But when the data arrives, the OS
doesn’t always switch back to running the application because it might be execut-
ing another process. As a result, our system experiences queuing latency because
Licensed to Alex Giavaras <a.giavaras@gmail.com>28
Chapter 2 Modeling and measuring latency
of the OS scheduling delay. There are also internal queues in the different com-
ponents you use in your application, which you’ll need to take into consideration
when optimizing for low latency.
So far, we’ve talked about the different latency components, but we still need to under-
stand how the components can compound:
¡ Serial compounding is how latency compounds when the different components
execute in sequence. For example, in HTTP processing, you must first perform
HTTP protocol parsing to determine the request method and path before you
can route the request to the correct request handler. You can reduce serially com-
pounding latency by speeding up the individual components, parallelizing exe-
cution, or sometimes both. For example, to make HTTP parsing faster, you need
to speed up parsing because request handling depends on the results. However,
one way to make HTTP parsing faster is to use the CPU’s SIMD (single instruc-
tion, multiple data) instructions to parallelize the actual HTTP parsing.
¡ Parallel compounding is how latency compounds when the different components
execute in parallel. If you have a computation that partitions into multiple inde-
pendent tasks, you can reduce latency by executing those tasks in parallel. For
example, the MapReduce paradigm is a great example of this optimization strat-
egy. MapReduce requires the developer to define its application logic for pro-
cessing large datasets in the map and reduce phases. The map phase parallelizes
because its output only depends on the partition of the input dataset given. The
reduce phase collects the mapped intermediate values and produces the final
result. However, because of parallel compounding, the latency of a MapReduce
job depends on the slowest executing task. And as we discussed in section 2.2,
the more you parallelize, or fan out, the more likely you are to experience tail
latency. So keep in mind that whenever you are reducing latency by paralleliz-
ing execution, you need to pay extra attention to the latency variability in your
Quorum compounding is a variant of parallel compounding. The different compo-
nents execute in parallel, but we only need to wait for the majority of the compo-
nents to complete. For example, distributed consensus algorithms such as Raft,
Paxos, and Viewstamped Replication, a topic we will discuss in chapter 4, provide
strong consistency by replicating a state machine to multiple nodes. However,
to achieve consensus, these algorithms only require a majority of the nodes to
agree. For a cluster of N nodes, a quorum is (N/2)  +  1 nodes out of N. For exam-
ple, with a cluster of 3 nodes, its quorum is 2; with 5 nodes, it’s 3, and so on.
Quorum compounding is similar to parallel compounding but can be optimized
more efficiently by exploiting the fact that you don’t need a response from all
nodes.
Now that we understand how latency compounds, it’s finally time to move into measur-
ing latency.