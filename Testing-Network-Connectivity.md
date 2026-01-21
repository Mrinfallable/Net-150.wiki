The first deliverable for the assignment was to ping the address of the default gateway and inspect the to and from MAC address on the request packet. 
<img width="919" height="308" alt="image" src="https://github.com/user-attachments/assets/315350bf-6dd7-4bfa-8302-11b0302dfbb7" />
This is the reply packet.
What is the IP address of your default gateway?
192.168.152.2
<img width="901" height="306" alt="image" src="https://github.com/user-attachments/assets/dc645f75-62d7-4c10-a7b7-fe78a96723cf" />
For the second part the objective was to inspect ping traffic to and from this domain www.timeslive.co.za
<img width="695" height="368" alt="image" src="https://github.com/user-attachments/assets/ceeb579a-814c-4a5d-8e5f-8d42076c7f80" />
We can get the source and destination MAC address by inspecting the Ethernet headers in the packet.
<img width="912" height="57" alt="image" src="https://github.com/user-attachments/assets/07b333c4-a6f9-4554-bce5-9190baeb5b0e" />\
\>Compare the source/destination MAC address with the MAC addresses captured above.  Are they the same or different? Discuss why they are the same or different.
They are different because they are different hosts.