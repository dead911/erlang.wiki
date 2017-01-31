# delta replica
The project is to solve the performance issues in one of our systems.
In our system, we implemented n + 1 redundancy based on ets.
We have workers running on one erlang node(origin enode) and workers send their run-time info to another erlang node(replica enode) from time to time. When the system becomes large, especially with more and more features delivered to our system, the run-time info inevitable grows too large that becomes the bottleneck of our system.

