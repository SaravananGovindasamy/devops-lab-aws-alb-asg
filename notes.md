###Start

Part0 - Open the **EC2 → Load Balancers** and **EC2 → Auto Scaling Groups**

Part1 - Created 2 Security groups, one for ALB and the other for Web servers. ALB should be listening to port 80 from everywhere so in Inbound source type we give 'Anywhere-IPv4' which sets the source to 0.0.0.0/0. Now we want the Web servers to listen to port 80 but only from the ALB because we don't want direct connection of users to reach the public IP of servers. For that, we take the source only from the security group of ALB. `curl http://<server-public-ip>` should give 401 (Unatuthorized) error because only the ALB can contact the public IP of the servers.

Part2 - Created the Launch template with User Data from userdata.sh and Target Group with /healthz for health check all on the console.

Part3 - Created the ALB with Availability Zones 'subnet-05df739d2c4ca2cca us-east-1a (default) and subnet-0b4d51e4d20ed7013 us-east-1b'. 

Part4 - Created the Auto Scaling Group with minimum 2, desired 2, maximum 4, in subnets of two availability zones. Started the 2 desired instances:

![alt text](image.png)


`Termination requested at: 19:26:39
{
    "TerminatingInstances": [
        {
            "InstanceId": "i-0684693a002c50c91",
            "CurrentState": {
                "Code": 32,
                "Name": "shutting-down"
            },
            "PreviousState": {
                "Code": 16,
                "Name": "running"
            }
        }
    ]
}
AWS API response received at: 19:26:55`

`200 200 502 502 200 19:26:42
200 200 502 502 200 19:26:44
502 502 200 200 502 19:26:47
200 000 200 000 000 19:26:57
200 200 000 200 200 19:27:02
200 200 200 200 200 19:27:04`

![alt text](image-1.png)

