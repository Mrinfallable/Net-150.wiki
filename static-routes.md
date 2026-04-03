    1. Select PC0 and answer the following: Answer
        ◦ What is the PC's IP address and Default Gateway?
192.168.30.1
        ◦ Can you ping the Default Gateway?
Yes.
        ◦ Can you ping PC1?
Yes.
        ◦ Can you ping any other PC's (2-5)?
No
    2. Why do you think the pings to other networks fail? Answer
There are no routes
Create Static Routes: "Routes" tell routers how to reach other networks.  They don't need to include a lot of information - just the network address, subnet mask, and which of its interfaces to send out of.
    1. On R1, go into "config" mode
        ◦ Reminder: Go to CLI, type "enable" and then "config terminal"
        ◦ Then enter:
        ◦ R1(config)#ip route 192.168.30.0 255.255.255.0 10.10.20.2

 R1(config)#ip route 192.168.10.0 255.255.255.0 10.10.10.2
        ◦ This provides routes to Network 3 and Network 1 respectively
    2. On R2, go into "config" mode and enter

        ◦ R2(config)#ip route 192.168.10.0 255.255.255.0 10.10.20.1

 R2(config)#ip route 10.10.10.0 255.255.255.0 10.10.20.1

 R2(config)#ip route 192.168.20.0 255.255.255.0 10.10.20.1
    3. On R3, based on what you have configured for R1 and R2, what do you think the configuration should be for R3?
        ◦ Answer: What are the ip route commands for R3?
ip route 192.168.30.0 255.255.255.0 10.10.10.1
ip route 10.10.20.2 255.255.255.0 10.10.10.1
ip route 192.168.20.0 255.255.255.0 10.10.10.1
    4. Configure R3 with proper routing commands
    5. Ping the different PC's, are they able to communicate? Show screenshot of successful pings
<img width="712" height="112" alt="anything" src="https://github.com/user-attachments/assets/3fb59500-4b1c-488f-a66f-f64656000244" />


    6. Go to R1 and type "exit" to leave config mode.  The run the following command
        ◦ show ip route
        ◦ Answer: Explain what the command output is showing
It’s showing the networks that are accessible given a specific gateway address.
    7. Repeat Step 6 for R3 and Answer same question
Same idea.
    8. Imagine a larger internetnetwork with 25 different network segments (subnets). What would the challenge be with using "static routes"? Answer
Getting all the networks on each PC would be inefficient.
