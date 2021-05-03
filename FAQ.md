# FAQ

Q: Does the simulator for supervision system (RSMPGS2) support multiple connections?

A: RSMPG2 sends "broadcast" of MessageAck to all connected sites. RSMPGS2 is multi threaded and will allow multiple clients but the code is otherwise not adapted to handle this. We still rather see that RSMPGS2 allows for multiple connections in case the initial connection has stalled. The effect of this is that MessageAck is sent to all connected clients.