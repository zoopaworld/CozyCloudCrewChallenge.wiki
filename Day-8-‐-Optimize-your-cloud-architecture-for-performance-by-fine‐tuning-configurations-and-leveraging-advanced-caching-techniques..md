![](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/9b19ab8f1119654f25ccd64669a3b7cb9fe9ad86/multi%20tier%20architecture%20Ebuka%20.png)     

### Solution Discussion
For our configuration here, leveraging _single EC2 instance deployment only_; we can attach our EC2 instance to an auto scaler to ensure higher availability. We can also increase or reduce the capacity of our machine by going to the instance settings menu option.    
     
![](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/d3082de4aaef0ead1f3b83121c0e9ea0fd19fcef/Day%208%20instance%20settings.png)      
![](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/d3082de4aaef0ead1f3b83121c0e9ea0fd19fcef/Day%208%20instance%20settings2.png)      

For the ElastiCache portion, I set up a simple serverless rediscache connected to an EC2 Linux instance within the project VPC. I configured the TCP connection ports of :6379 and :6380 for the EC2 and Redis security groups. I tested that the connection was successful, through connecting to the CLI and testing basic SET and GET commands.    
 
![](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/d3082de4aaef0ead1f3b83121c0e9ea0fd19fcef/Day%208%20redis%20instance.png)    
![](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/d3082de4aaef0ead1f3b83121c0e9ea0fd19fcef/Day%208%20redis%20instance%20inboundrule.png)      
  
`src/redis-cli -h cache-endpoint --tls -p 6379`     
`set a "hello"          // Set key "a" with a string value and no expiration`       
`OK`    
`get a                  // Get value for key "a"`      
`"hello"`      

![](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/d3082de4aaef0ead1f3b83121c0e9ea0fd19fcef/Day%208%20connected%20instance%20test.png)    

_**Future work**_       
Store a large data file in memory. Read and write data

**References**   
* https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/set-up.html
