# delta replica
The project is to solve the performance issues in one of our systems.
In our system, we implemented n + 1 redundancy based on ets.
We have workers running on one erlang node(origin enode) and workers send their run-time info to another erlang node(replica enode) from time to time. When the system becomes large, especially with more and more features delivered to our system, the run-time info inevitable grows too large that becomes the bottleneck of our system.
![replica_system](https://github.com/dead911/erlang/blob/master/delta_replica/replica_system.png)
![whole_replica](https://github.com/dead911/erlang/blob/master/delta_replica/replica.png)

In our replica system, each worker sends all its run-time info to replica enode at the end of one transaction. The run-time info is represented in raw erlang term, we use {replica_handler, replica_enode} ! RuntimeInfo directly to send the replica data. On average, the run-time info is about 4M bytes. i.e. `size(term_to_binary(RuntimeInfo))`
 
We did some analysis on the erlang VM, our code and traffic module, we found
* encoding/decoding erlang term cost quite much CPU when sending raw erlang term
* most part of two adjacent replia data are same 

So we introduce one new replica mechanism for our system. 
* Instead of sending the whole data, each worker only sends the delta part to the replica enode.
* Every 10 times, one whole data will be sent to replica enode in case of lost sync

![delta_replica](https://github.com/dead911/erlang/blob/master/delta_replica/delta_replica.png)

After this change, the CPU of whole system drop from 68.8% to 65.6%. CPU cycles drops from 263K to 258K.
![whole_replica](https://github.com/dead911/erlang/blob/master/delta_replica/cpu_result.png)