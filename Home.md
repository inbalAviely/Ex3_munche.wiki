# **Ex3**
## **clases**
### DiGraph
this class has two properties.
the first is a liabery called nodes. that it keys are the id of the nodes, and it values are of type Node.
the second one is MC tjet counts the number of changes.
### GraphAlgo
this class has one property, called graph from type DiGraph.
### Node
this class has 3 properties.
the first one is ID.
the second one is pos.
the last one is a libery called edges that represent all the edges coming out of the curr node.
### edges
this class has 3 properties.
the first one is src.
the second one is dest.
the last one is w that represent the weight of the edge.
## algorithms
### shortest path
the algorithm create a priority queue and enter the src node to the queue.
then he goes over every node in the queue.
for each node he check all its neighbors.
for each neighbor it calculate the distance of the curr node and the distance bitween them.
and check if the neighbor dosent have a distance or if the distance is bigger then the cur distance.
if it dose it replace the distance of the neighbor with cur distance and replace the path of neighbor with the path of the cur node plus the cur node.
it add the neighbor to the priority queue.
the algorithm end when the priority queue is empty.
the algorithm return the distance and path of the dest node.

**results**

![shortest path](https://github.com/inbalAviely/Ex3_munche/blob/main/SP.jpg)
### center
the algorithm go over every node in the graph.
for each node it go over al the other nodes in the graph and calculate the shortest path to each of them.
and save the farthest node from the current node.
the algorithm return the node that has the closest farthest node.

**results**

![center](https://github.com/inbalAviely/Ex3_munche/blob/main/center.jpg)
### TSP

the algorithm goes to the first node on the list.
it goes over all its neighbors and find the closest one.
it goes to the closest node that we didn't visit their edges and add their edge to the path and to a list of  the edges that we already visited there.
and does the same thing there.
if we visited all the edges of the node we delete the node from the path and move back one node in the path.
the algorithm stop in one of two ways if it goes over all the edges or if it found a path.
this is a greedy algorithm

**results**

![TSP](https://github.com/inbalAviely/Ex3_munche/blob/main/TSP.jpg)

The computer we used to run the code:
Device name	DESKTOP-BRLR4HA
Processor	Intel(R) Core(TM) i7-1065G7 CPU @ 1.30GHz   1.50 GHz
Installed RAM	16.0 GB (15.7 GB usable)
Device ID	D52B8573-9E57-4442-9805-02A0E9661403
Product ID	00325-96689-46592-AAOEM
System type	64-bit operating system, x64-based processor
Pen and touch	Pen and touch support with 10 touch points
