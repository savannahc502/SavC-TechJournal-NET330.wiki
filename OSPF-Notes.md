# OSPF: Open Shortest Path First

Readings: 
* [IBM Article](https://www.ibm.com/docs/en/i/7.4?topic=routing-open-shortest-path-first)
* The TCP/IP Guide Chapter 39 - Open Shortest Path First (OSPF)

Open Shortest Path First (OSPF) is a link-state routing protocol that was developed as a solution to the limitations of RIP. With OSPF, routers and systems in the same enterprise maintain a topology of the network. "Each router or system in the area generates its link-state database from the link-state advertisements (LSAs) that it receives from all the other routers or systems in the same area and the LSAs that itself generates" ([IBM Article](https://www.ibm.com/docs/en/i/7.4?topic=routing-open-shortest-path-first)). The information from the LSAs allow each router/system to calculate the shortest path to send a packet, which is great for large networks with a lot of traffic. 

OSPF messages that let each router tell the others what it currently knows about the state of the system are known as link-state advertisements. OSPF-enabled routers that are connected only to other routers or networks within a single area are called Internal Routers -- there are other types of OSPF-enabled routers too. 

There are four types of OSPF messages: 
* Database Description
* Link State Request
* Link State Update
* Link State Acknowledgement 

In order to prevent security risks such as man-in-the-middle, "the OSPF standard specifies that all OSPF messages are authenticated for security" (The TCP/IP Guide Chapter 39). 