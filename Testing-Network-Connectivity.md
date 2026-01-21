The first deliverable for the assignment was to ping the address of the default gateway and inspect the to and from MAC address on the request packet. 
<img width="919" height="308" alt="image" src="https://github.com/user-attachments/assets/315350bf-6dd7-4bfa-8302-11b0302dfbb7" />
This is the reply packet.

What is the IP address of your default gateway?
192.168.152.2
<img width="901" height="306" alt="image" src="https://github.com/user-attachments/assets/dc645f75-62d7-4c10-a7b7-fe78a96723cf" />
For the second part the objective was to inspect ping traffic to and from this domain www.timeslive.co.za. The circled IP is the IP of the domain in this case.
<img width="907" height="364" alt="image" src="https://github.com/user-attachments/assets/8b095036-0e90-45e5-98cc-d498b3dd3099" />
We can get the source and destination MAC address by inspecting the Ethernet headers in the packet.
<img width="912" height="57" alt="image" src="https://github.com/user-attachments/assets/07b333c4-a6f9-4554-bce5-9190baeb5b0e" />\
\>Compare the source/destination MAC address with the MAC addresses captured above.  Are they the same or different? Discuss why they are the same or different.
We can get the source and destination MAC addresses from the reply packet here.
<img width="903" height="322" alt="image" src="https://github.com/user-attachments/assets/2ca31bf2-0074-4a25-b8da-3676039bd23c" />

They are different because they are different hosts.