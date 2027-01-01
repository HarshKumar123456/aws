# Concepts

Ye jo cheejein hai in general apan log use karenge apne implementation ke andar to ye sab jo hain vo kisi particular Service tak limited nahin hain samjhe

- ## Multiplexing
    Dekho Ismein hota kya hai ki jab ham multiple signals ko ek single signal mein combine karte hain over the shared medium. Aur ye do tarah ki hoti hai Analog aur Digital Multiplexing aur ismein kya hota hai ki apna jo communication channel hota hai use several number of logical channels mein tod liya jata hai aur phir har ek ko allot kar diya jata ki bhai lo le jao apna ek message signal yaa data stream jo bhi trasfer kar rahen hon. Aur jo device multiplexing karta hai use kahve se MUX aur jo kare iska reverse yaani ki demultiplexing use kahve se DEMUX jo ki demultiplexing karta hai yaani ki ek signal mein se multiple signals ko banane ka kaam jo bhi rahta hai vo sab samjhe
  
- ## Connection Multiplexing
    Dekho ismein kya hota hai ki multiple cheejon ko jo hai apne ko alag alag nahin bhejna padta hai single connection se hi kaam ho jata hai jisse latency bachti hai aur resource utilization badhiya hota hai 
    
    ```
    # Yo Stack Overflow ka answer hai

    Put simply, multiplexing allows your Browser to fire off multiple requests at once on the same connection and receive the requests back in any order.

    And now for the much more complicated answer...

    When you load a web page, it downloads the HTML page, it sees it needs some CSS, some JavaScript, a load of images... etc.

    Under HTTP/1.1 you can only download one of those at a time on your HTTP/1.1 connection. So your browser downloads the HTML, then it asks for the CSS file. When that's returned it asks for the JavaScript file. When that's returned it asks for the first image file... etc. HTTP/1.1 is basically synchronous - once you send a request you're stuck until you get a response. This means most of the time the browser is not doing very much, as it has fired off a request, is waiting for a response, then fires off another request, then is waiting for a response... etc. Of course complex sites with lots of JavaScript do require the Browser to do lots of processing, but that depends on the JavaScript being downloaded so, at least for the beginning, the delays inherit to HTTP/1.1 do cause problems. Typically the server isn't doing very much either (at least per request - of course they add up for busy sites), because it should respond almost instantly for static resources (like CSS, JavaScript, images, fonts... etc.) and hopefully not too much longer even for dynamic requests (that require a database call or the like).

    So one of the main issues on the web today is the network latency in sending the requests between browser and server. It may only be tens or perhaps hundreds of millisecond, which might not seem much, but they add up and are often the slowest part of web browsing - especially as websites get more complex and require extra resources (as they are getting) and Internet access is increasingly via mobile (with slower latency than broadband).

    As an example let's say there are 10 resources that your web page needs to load after the HTML is loaded itself (which is a very small site by today's standards as 100+ resources is common, but we'll keep it simple and go with this example). And let's say each request takes 100ms to travel across the Internet to web server and back and the processing time at either end is negligible (let's say 0 for this example for simplicity sake). As you have to send each resource and wait for a response one at a time, this will take 10 * 100ms = 1,000ms or 1 second to download the whole site.

    To get around this, browsers usually open multiple connections to the web server (typically 6). This means a browser can fire off multiple requests at the same time, which is much better, but at the cost of the complexity of having to set-up and manage multiple connections (which impacts both browser and server). Let's continue the previous example and also say there are 4 connections and, for simplicity, let's say all requests are equal. In this case you can split the requests across all four connections, so two will have 3 resources to get, and two will have 2 resources to get totally the ten resources (3 + 3 + 2 + 2 = 10). In that case the worst case is 3 round times or 300ms = 0.3 seconds - a good improvement, but this simple example does not include the cost of setting up those multiple connections, nor the resource implications of managing them (which I've not gone into here as this answer is long enough already but setting up separate TCP connections does take time and other resources - to do the TCP connection, HTTPS handshake and then get up to full speed due to TCP slow start).

    HTTP/2 allows you to send off multiple requests on the same connection - so you don't need to open multiple connections as per above. So your browser can say "Gimme this CSS file. Gimme that JavaScript file. Gimme image1.jpg. Gimme image2.jpg... Etc." to fully utilise the one single connection. This has the obvious performance benefit of not delaying sending of those requests waiting for a free connection. All these requests make their way through the Internet to the server in (almost) parallel. The server responds to each one, and then they start to make their way back. In fact it's even more powerful than that as the web server can respond to them in any order it feels like and send back files in different order, or even break each file requested into pieces and intermingle the files together. This has the secondary benefit of one heavy request not blocking all the other subsequent requests "(known as the head of line blocking issue)". The web browser then is tasked with putting all the pieces back together. In best case (assuming no bandwidth limits - see below), if all 10 requests are fired off pretty much at once in parallel, and are answered by the server immediately, this means you basically have one round trip or 100ms or 0.1 seconds, to download all 10 resources. And this has none of the downsides that multiple connections had for HTTP/1.1! This is also much more scalable as resources on each website grow (currently browsers open up to 6 parallel connections under HTTP/1.1 but should that grow as sites get more complex?).

    This diagram shows the differences, and there is an animated version too.

    Note: HTTP/1.1 does have the concept of pipelining which also allows multiple requests to be sent off at once. However they still had to be returned in order they were requested, in their entirety, so nowhere near as good as HTTP/2, even if conceptually it's similar. Not to mention the fact this is so poorly supported by both browsers and servers that it is rarely used.

    One thing highlighted in below comments is how bandwidth impacts us here. Of course your Internet connection is limited by how much you can download and HTTP/2 does not address that. So if those 10 resources discussed in above examples are all massive print-quality images, then they will still be slow to download. However, for most web browser, bandwidth is less of a problem than latency. So if those ten resources are small items (particularly text resources like CSS and JavaScript which can be gzipped to be tiny), as is very common on websites, then bandwidth is not really an issue - it's the sheer volume of resources that is often the problem and HTTP/2 looks to address that. This is also why concatenation is used in HTTP/1.1 as another workaround, so for example all CSS is often joined together into one file: the amount of CSS downloaded is the same but by doing it as one resource there are huge performance benefits (though less so with HTTP/2 and in fact some say concatenation should be an anti-pattern under HTTP/2 - though there are arguments against doing away with it completely too).

    To put it as a real world example: assume you have to order 10 items from a shop for home delivery:

    HTTP/1.1 with one connection means you have to order them one at a time and you cannot order the next item until the last arrives. You can understand it would take weeks to get through everything.

    HTTP/1.1 with multiple connections means you can have a (limited) number of independent orders on the go at the same time.

    HTTP/1.1 with pipelining means you can ask for all 10 items one after the other without waiting, but then they all arrive in the specific order you asked for them. And if one item is out of stock then you have to wait for that before you get the items you ordered after that - even if those later items are actually in stock! This is a bit better but is still subject to delays, and let's say most shops don't support this way of ordering anyway.

    HTTP/2 means you can order your items in any particular order - without any delays (similar to above). The shop will dispatch them as they are ready, so they may arrive in a different order than you asked for them, and they may even split items so some parts of that order arrive first (so better than above). Ultimately this should mean you 1) get everything quicker overall and 2) can start working on each item as it arrives ("oh that's not as nice as I thought it would be, so I might want to order something else as well or instead").

    Of course you're still limited by the size of your postman's van (the bandwidth) so they might have to leave some packages back at the sorting office until the next day if they are full up for that day, but that's rarely a problem compared to the delay in actually sending the order across and back. Most of web browsing involves sending small letters back and forth, rather than bulky packages.

    ```
        
    Connection multiplexing is a networking technique that shares one underlying connection—or a small pool of connections—across multiple independent data streams, requests, or client sessions at the same time. Instead of opening a brand-new connection for every single exchange, endpoints reuse what is already open to cut handshake overhead, latency, and server memory pressure.


    #### How It Shows Up Across Layers

    - Transport layer (TCP/UDP sockets): Operating systems tag traffic with protocol, IP addresses, and port numbers (sockets) so multiple apps or sessions can share a network interface, and incoming packets get demultiplexed back to the right process. See the Transport Layer Multiplexing Guide for the OSI breakdown or the Connection Multiplexing Examples Guide for socket addressing.
    - HTTP/2 and newer web protocols: A single connection carries interleaved requests and responses in parallel, avoiding HTTP/1.1's connection caps and reducing DNS/TLS/TCP setup rounds (though it doesn't magically raise raw link bandwidth).
    - Load balancers and proxies: Front-end client connections are decoupled from back-end server connections so proxies can reuse warm TCP sockets and spread traffic more evenly.
    - Databases: Proxies such as ProxySQL map tens of thousands of app/serverless connections onto far fewer backend database connections, avoiding thread-per-connection or forked-process memory blowups.
    - Secure tunnels: A single encrypted tunnel can carry multiple multiplexed streams (such as HTTP and SSH) instead of spinning up separate local proxies.

    #### Main Trade-Offs

    - Pros: Lower connection churn, fewer handshakes, faster warm-request turnaround, and much lower backend memory/connection-limit usage.
    - Cons: Added proxy or framing complexity, potential head-of-line blocking if a shared stream stalls at the transport layer, and trickier debugging or session/state affinity (such as sticky sessions or transactions tied to a specific connection).





# Load Balancer

Dekho iski jaroorat hamein kyon padti hai jab hamein apne application ko multiple instances se serve karna ho tab iska use hota hai. Ham log kya kar sakte hain ki traffic ko distribute kar sakte hain apne traffic ko un sabhi multiple instances ke pool par to isse kya hoga ki aapki height thodi badh jayegi sorry i mean to say ki isse kya hoga ki aapka application jo hai vo mast apna different different instances se serve hota rahega aur ek instance par load nahin padega poora magar is tarah ka application usually stateless ho to thoda sahi rahta hai nahin to phir is tarah ke application ko deploy karne ke apne alag scenes hain samjhe.


Usually kya hota hai ismein ki dekho apna LB jo rahega uske paas bahut saare Target Groups rahenge aur unki apni alag alag IPs rahengi ab LB kya karega ki jab bhi LB par request aayegi to LB un IPs ko bhejega jo uske andar Target Groups dalkar rakhe huye hain un sabki IPs ko bhejega mast ab jo hai apna Client decide karega ki kaunsi wali IP par use apni request bhejni hai agar to vo healthy registered target hua to LB us target ki private IP ka use karte huye traffic to us tak le jayega samjhe 


Aur Jaise jaise over the time apna Traffic to our application change hota hai ELB jo hai scale karta hai apne LB ko aur update karta hai DNS entry ko aur ismein TTL of 60 seconds hota hai aur isse hamein changing traffic ke liye IP Addresses ko remap karne mein madad milti hai kyonki hamne DNS entry update kardi hai samjhe 




# Load Balancer ke types
  - Classic LB
  - Application LB
  - Gateway LB
  - Network LB 




# Classic LB

Ye Sabse purana type hai LB ka aur ye dono layers yaani ki application layer aur transport layer par kaam karta hai samjhe.


## Create Instances

Ab dekho sabse pahle to hamein instances banane padenge jinpar load ko distribute karna hai to uske liye hamne kya kiya hai ki simply ek basic nginx server chalakar simple ek HTML file ko serve kiya hai iske kayi usecases aur bhi implement kare ja sakte hain but to keep things simple yo hai:

```
sudo apt install nginx -y

sudo touch /var/www/html/index.html
sudo chmod 777 /var/www/html/index.html

echo "Namaste Duniya From: " `hostname` > /var/www/html/index.html

curl localhost
```



## Create LB

Dekho Load Balancer Jab Banane Jaoge to kya hoga ki poochha jayega ki bhai Internet Facing banana hai yaa Internal aur donon ke use cases alag alag hain.

Internet-facing
  - Serves internet-facing traffic.
  - Has public IP addresses.
  - DNS name resolves to public IPs.
  - Requires a public subnet.


Internal
  - Serves internal traffic.
  - Has private IP addresses.
  - DNS name resolves to private IPs.



#### Listener in LB

Ab LB mein ek Listener bhi hota hai jo basically apne ko configure karna hota hai ki agar hamare LB ke paas kisi port par koi request aati hai to use instance ke kaun se port par map karna hai aur ismein protocols bhi select karni hoti hai jaise ki LB ke paas protocol HTTP par port 80 par requests aayen to unhe instances ke port 80 par HTTP protocol par bhejna hai samjhe.


#### Health Checks in LB

Ham log Health Checks bhi lagate hain ki kis route par health check karna kitni baar karna hai jab pahla request fail ho jaye to aur phir jab healthy ho jaye to kitni baar cross verify karna hai aur kitna time wait karna hai health check ka response aane ke liye aur kya response hona chahiye vagairah cheejein configure karin ja sakti hain samjhe.


#### Instance modifications in LB 

Ham log instances ho add or ya phir remove bhi kar sakte hain LB mein taaki LB unpar requests ko bheje samjhe.


#### Security Groups in LB 

LB ke andar khud ka bhi security group hota hai jo traffic ke aane jane ko control kar sakta hai like ki kin particular IPs se hamein traffic ko aane dena hai aur kinse nahin aane dena hai aur existing security group ka jo rule hai jo reference kiya ja raha hai yaani ki basically use kiya ja raha hai usmein ham log changes nahin kar sakte hain hamein warning aayegi ki "You may not specify an IPv4 CIDR for an existing referenced group id rule" par delete karna chahe agar aise rule ko to kar sakte hain chahe vo inbound rule ho yaa outbound rule samjhe.

Ye Security Groups ko ham log aisa bhi configure kar sakte hain ki sirf LB hi access kar paye hamare application direct IP Address se na ho paye to isse kya hota hai ki thodi si added security feel hoti hai samjhe.


#### Delete LB

Dekho jab ham log LB ko delete karte hain to instances par koi imapact nahin padta aur padna chahiye bhi nahin kyonki vo donon seperate resources hain isliye magar kya hota hai ki jab LB delete hoga to load distribution kaam nahin karega samjhe










# Application LB

Application Load Balancer distributes incoming HTTP and HTTPS traffic across multiple targets such as Amazon EC2 instances, microservices, and containers, based on request attributes. When the load balancer receives a connection request, it evaluates the listener rules in priority order to determine which rule to apply, and if applicable, it selects a target from the target group for the rule action.


Ye jo LB hai vo Application layer par kaam karta hai aur isko saari cheejein pata rahti hain jaise ki client ki IP, host header kya hai, http header kya hai, kaunsa path use kiya gaya hai, kaunse query parameters hain, kaunsa device hai mobile yaa laptop is tarah ki cheejein pata rahne se kya hota hai ki we can route different different requests to different different applications yaa EC2 hain unke port yaa phir alag alag EC2 par bhi like ki mobile se request aaye to alag API aur laptop se aaye to alag API is tarah yaa phir samjho ki Admin activities ke liye alag app aur Baaki activities ke liye alag yaa phir staging aur production ke liye alag alag samjhe 

Aur agar ham log koi actions bhi lena chahein to vo bhi le sakte hain 

Ham log ALB ke Listener rules mein jakar jo bhi change karna chahein to kar sakte hain ki kis tarah ke parameters par kya karna hai vagairah vagairah aur na hi sirf itna balki ham log kya kar sakte hain ki fixed response bhejna ho to vo bhi kar sakte hain aur agar kisi URL par redirect karna ho to vo bhi kar sakte hain samjhe

Ye Jo Bhaisahab hain ye traffic ko route karne ke liye by default to priority based routing karta hai target groups ko aur Target Groups ke andar us particular target group mein jo bhi algorithm configure kari gayi hogi us basis par route karega aur usually ye jo algorithm hoti hai vo round robin algorithm hoti hai samjhe


Ab dekho ham log kuchh activities ko perform kar lete hain like Path Based routing type cheejein perform kar sakte hain to pahle type ke instance ko ham log Home Route Instances bana lete hain aur Doosre type ke Instances ko ham log Test Route Instances bana lete hain aur route ```/``` par Home Route Instances par apni requests jayengi aur ```/test``` par Test Route Instances par apni requests jayengi samjhe

Ye jo steps hain inse kya hoga ki simply apna jo EC2 hai vo port 80 par index page serve karne lagega aur uske neeche wali se kya hoga ki /test par serve karne lagega. 

```
sudo apt install nginx -y

sudo touch /var/www/html/index.html
sudo chmod 777 /var/www/html/index.html

echo "Namaste Duniya From: " `hostname` > /var/www/html/index.html

curl localhost
```




```
sudo apt install nginx -y

sudo mkdir -p /var/www/html/test
sudo touch /var/www/html/test/index.html
sudo chmod 777 /var/www/html/test/index.html

echo "Namaste Duniya From(test): " `hostname` > /var/www/html/test/index.html

curl localhost

```


Ab ye jo instances hain unhe hamein do alag alag Target Group mein daalna padega samjhe taaki seperation ho sake aur phir ham log ALB ke listener rules mein ye daal sakte hain ki kis route par kahan yaani ki kin kin target groups yaani ki multiple target groups par jayengi apni requests samjhe 



#### LB's IP logs into EC2 instances but we want Source IPs yaa phir Client IPs  

Kyonki ham log LB ki help se instances par request kar rahe the isiliye LB ki IP aayegi agar instances' ke andar ki log configurations ko hamne set kiya is tarah se ki jis source se request aa rahi hai uski IP ko log kare par isliye jo bhi web server hai vo hamein LB ki IP batata hai ki request isse aa rahi hai

Agar to hamein client ki hi IP chahiye apne wale server ki logs ke andar to ham log aisa kar sakte hain by the help of LB ki extract ki huyin properties ke madhyam se kyonki agar ham default configurations of nginx par chalenge to hamein IP of LB milegi kyonki nginx ke liye to vo request asal mein LB se hi aayi hai to vo uski hi IP yaani ki LB ki IP show karega samjhe

```

log_format <log block ka naam> 'new log -> $remote_addr - $remote_user [$time_local] "$request" '
                '$status $body_bytes_sent "$http_referer" '
                '"$http_user_agent" "$http_x_forwarded_for"';
access_log /var/log/nginx/access.log <log block ka naam>;


```


Dekho upar wale log format mein kya hota hai ki bhai ham log isko nginx ki configurations mein daal rahein hai yaani ki iska AWS ki Services se koi relation nahin hai but relation hai kyonki AWS ki service LB hai usko use karke ham log EC2 par request maar rahe hain to LB ki IP as Source IP feel hogi but LB actual Source ki IP ko jo hai vo apne andar ki request ki details mein rakhta hai to vahan se ham log usko extract kar rahe hain aur ham log aisa kisi bhi web server ke liye karenge to kar sakte hain but kisi bhi web server par feel hoga yahi ki Source IP jo hai vo LB ki IP hai but LB ke andar Source ki IP hogi samjhe

Ab upar mein ham log format block ka naam badal sakte hain bhai samjhe jaise for example hamne naam rakha hai ```main``` samjhe 

```

log_format main 'new log -> $remote_addr - $remote_user [$time_local] "$request" '
                '$status $body_bytes_sent "$http_referer" '
                '"$http_user_agent" "$http_x_forwarded_for"';
access_log /var/log/nginx/access.log main;


```




#### Jab Application ki requirements Statefulness hon to stickiness use kar sakte hain

Dekho jaise hamne apna ALB lagaya hai to usmein kya ho raha hai ki bhai apne paas alag alag EC2 bane huye hain aur unpar hamlog apna traffic bhejte ja rahe hain ab agar to hamare jo bhi EC2 hain vo bas processing aur business logic ko handle kar raha hai aur State ko nahin to phir to thik hai aur agar to vo State ko bhi hold kar raha hai to phir ham logon ko chahiye padega ki ki agar apne user ki request kisi ek server par gayi to phir aage ki requests usi server par jaye taaki State persistance ka fayda diya ja sake like ki maanlo ki ham log State mein user ka Authorization vagairah maintain kar rahein hon to phir us user ki requests baar baar jo hai vo jaani chahiye usi server par taaki user ko har baar login na karna pade yaa phir aur kisi tarah ki state maintain like Game state yaa phir user preference ke cookies yaa phir session maintain karne jaisi cheejein bhi kar sakte hain yaa phir koi bhi particular usecase jahan par apna application stateful ho samjhe

Aur In addition to that bhai kya hoga ki apan log ye bhi configure kar sakte hain ki kitne time tak ye user ki requests jo hain vo same server par jaati rahni chahiye 1 ghanta yaa 2 ghanta yaa jitna bhi samjhe




# Cross Zone Load Balancing Concept

Dekho ismein kya hota hai ki bhai apna jo LB hota hai vo Load ko Balance karne ke kaam mein aata hai ab ye jo load hai vo jo hai balance hoga EC2 instances par samjhe aur apne EC2 Instances hain vo jo rahte hain vo ek particular availability zone mein bante hain aur ye jo availability zones rahte hain ye ek region mein alag alag hote hain like region-a-zone-a, region-a-zone-b, region-a-zone-c, region-a-zone-d aur aise hi aur bhi ho sakte hain par to agar maan lo ki hamare paas region-a mein do zones hain jaise ki region-a-zone-a mein 2 servers aur region-a-zone-b mein 8 servers aur agar to hamne Zonal Load Balancing enable karke rakhi hai load distribute hoga ki region-a-zone-a mein 50% aur region-a-zone-b mein 50% yaani ki phir region-a-zone-a ke 2 servers par 25% 25% hoga aur region-a-zone-b ke 8 servers par 6.25% 6.25% load hoga aur agar to hamne Cross Zone Load Balancing enable kardi to kya hoga ki sabhi servers ko load distribution ke liye consider kiya jayega aur sabhi servers par phir 10% 10% load hoga samjhe 

To ye jo hai by default enable rahti hai ALB mein aur NLB, GLB mein disable rahti hai but still jo hai AWS Documentation mein dekho ki kya ho rahin hai by default configurations aur ham log sirf LB ke level par hi nahin Target Group ke level par bhi configure kar sakte hain Cross Zone Load Balancing samjhe 


# Zonal Shift Concept

Zonal shift and zonal autoshift are features of Amazon Application Recovery Controller (ARC). With zonal shift, you can shift traffic away from an impaired Availability Zone with a single action. This way, you can continue operating from other healthy Availability Zones in an AWS Region.

With zonal autoshift, you authorize AWS to shift away resource traffic for an application from an Availability Zone during events, on your behalf, to help reduce time to recovery. AWS starts an autoshift when internal monitoring indicates that there is an Availability Zone impairment that could potentially impact customers. When AWS starts an autoshift, application traffic to resources that you've configured for zonal autoshift starts shifting away from the Availability Zone.

When you start a zonal shift, your load balancer stops sending new traffic for the resource to the affected Availability Zone. ARC creates the zonal shift immediately. However, it can take a short time for existing, in-progress connections in the Availability Zone to complete, depending on client behavior and connection reuse. Depending on your DNS settings and other factors, existing connections can complete in just a few minutes, or might take longer. For more information, see Limit the time that clients stay connected to your endpoints in the Amazon Application Recovery Controller (ARC) Developer Guide.

Aur agar Cross Zone Load Balancing enable ho aur Zonal Shift start ho to kya hoga ki bhai ekdam Zonal IP hata di jayegi aur ye wala zone consider nahin kiya jayega traffic ko bhejne ke liye samjhe.

















# Network Load Balancer


Kyonki hamara ALB jo hai vo sirf aur sirf HTTP aur HTTPS aur gRPC traffic ko hi route karwa pata hai kisi other target group par thus agar hamne kisi aur protocol ka use kiya jaise ki IoT applications mein MQTT, AMQP yaa koi aur protocol jo raw TCP, UDP aur other tarah ke connections samjhe

Network Load Balancer operates at the connection level (Layer 4), routing connections to targets (Amazon EC2 instances, microservices, and containers) within Amazon VPC, based on IP protocol data. Ideal for load balancing of both TCP and UDP traffic, Network Load Balancer is capable of handling millions of requests per second while maintaining ultra-low latencies. Network Load Balancer is optimized to handle sudden and volatile traffic patterns while using a single static IP address per Availability Zone. It is integrated with other popular AWS services such as Auto Scaling, Amazon EC2 Container Service (ECS), Amazon CloudFormation, and AWS Certificate Manager (ACM).

  #### How Network Load Balancers work

  1. Clients make requests to your application.

  2. The load balancer receives the request either directly or through an endpoint for private connectivity (through AWS PrivateLink).

  3. The listeners in your load balancer receive requests of matching protocol and port, and route these requests based on the default action that you specify. You can use a TLS listener to offload the work of encryption and decryption to your load balancer.

  4. Healthy targets in one or more target groups receive traffic according to the flow hash algorithm.




Ye bhaisahab jo hain vo kaam karte hain apne Transport Layer ke level par aur ye bhaisahab us particular application tak pahunchane mein kaam aate hain jispar hamare server par application chal raha hota hai samjhe aur ye route karta hai based on the flow hash algorithm ke basis par aur ismein kya hota hai ki ek sophisticated term aata hai jo bolta hai ki ```TLS Offloading (often called SSL offloading or TLS termination)``` jiska matlab kya hota hai ki TLS layer ka jo bhi heavy CPU work hota jaise ki TLS handshakes, encryption, and decryption hamare backend web servers se uthakar kisi aur se karwata hai jaise ki ek intermediary—like a load balancer, reverse proxy, ADC (Application Delivery Controller), or dedicated hardware jisse kya hota hai ki server ki processing jo hoti hai vo bach jati hai samjhe


Ab dekho SSL Termination kyon bola gaya isko kyonki apna jo NLB hai vo saari ki saari cheejein apne liye check and process kar raha hai to apne core server par apan log bina SSL ke data bhej sakte hai yaani ki plain text mein samjhe jisse ki less amount of processing mein kaam ho jata hai magar iska use case hoga ki trusted internal networks ko hi traffic bhejna ho tabhi use karo nahin to if internal traffic ne nautanki ki to data will be at risk kyonki encryption vagairah to hata diya na bhai SSL hatake samjhe haalanki ye isliye kiya jata hai ki thoda sa fast access ho sake samjhe 

Phir Sticky Sessions aur Static IP aur Integration with Amazon Route 53 jaisi cheejein to obviously deta hi hai bhai yo

















# Gateway Load Balancer


Ye Jo bhaisahab hain ye kaam karte hain Network Layer par aur ye jo hain vo kaam aate hain jab hamein virtual appliances jaise ki firewalls, intrusion detection and prevention systems aur deep packet inspection systems ko deploy, scale aur manage karna hua ho to aur ye apne andar samaye huye hai haldi aur chandan ke gun :) sorry sorry basically ye combine karta hai transparent network gateway jismein ek hi entry aur ek hi exit point hota hai saare traffic ke liye aur ye jo GLB bhaiya hain vo hamare traffic ko distrubute bhi karne ka kaam karte hain with demand samjhe. 

Choose a Gateway Load Balancer when you need to deploy and manage a fleet of third-party virtual appliances that support GENEVE. These appliances enable you to improve security, compliance, and policy controls.




  #### How Gateway Load Balancers work

  1. Clients make requests to your application.

  2. The load balancer receives the request based on the route table configurations that are set within your VPC, Internet Gateway, or Transit Gateway.

  3. The load balancer routes requests to a target group consisting of a scalable fleet of appliances (for example, firewalls, deep packet inspection systems, URL filtering systems etc.) to process traffic flows.

  4. The virtual appliance processes the traffic, and forwards it back to the load balancer, or drops the traffic based on its configuration. This type of load balancer acts as a bump-in-the-wire between the source and destination.

  5. The load balancer forwards the traffic to its destination.

