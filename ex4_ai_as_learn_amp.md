#       Goal: Practice the "right way" to use AI for learning on a technical topic (wireless routing protocols) — attempt first, then use AI to probe and deepen.
##      Phase 1: Build Foundation (you first)
####     self-explanation
-   Wireless routing protocols can be seen as the set of rules or guidelines put in place to govern how data is transmitted in wireless networks. These rules regulate the communication between two devices that interacting with each other wirelessly. They are also seen as algorithms that enable devices in a wireless network to discover each other, creates routes, maintain routes as devices move and recover routes when links break. So instead of manually configuring paths, the network self-organizes.
####     simple scenario design (5–10 devices) with your justification.    
-   Let's consider the scenario of a smart restaurant and in this restaurant, multiple devices (staff tablets, customer smartphones, kitchen printers, IoT sensors) must communicate over a wireless network for order management, inventory, and customer interaction. In this scenario, there is a multi-device coordination with eal-time updates where some devices may move (waiters, customers) creating a small-scale MANET within the restaurant.
*** break down of the devices with possibility to be present in the restaurant at a given moment. ***
DEVICE      ROLE
D1	        Waiter’s tablet (taking orders)
D2	        Waiter’s smartphone (mobile notifications)
D3	        Kitchen printer (receives orders)
D4	        Manager tablet (oversees operations)
D5	        Customer smartphone (order tracking / app)
D6	        Smart thermostat (temperature control)
D7	        Kitchen display screen (shows orders)
D8	        Inventory sensor (tracks stock in real time)
#####   Wireless Protocol Choice
-   proactive protocol.
#####   Justification
-   In this scenario, there must be a comminication between the devieces in order for operations to go as smooth as possible. And since the number of devices that would be in the restaurant at a moment is small, they must be using the proactive wireless protocol.
##      Phase 2: Strategic AI Use
###     Edge cases
-   Mobile devices moving out of range
-   Device failure or disconnection
-   Network congestion
-   High device density or interference
###     Validation
####    Instead of using a proactive wireless protocol, the hybrid wireless protocol would be used in order to handle all the edge cases as further described:
-   Handling Mobile devices moving out of range by discovering a new route on demand.
-   Network detecting failure and re-routing via backup devices in case of evice failure or disconnection
-   Protocol prioritizing low-latency devices (proactive paths for kitchen/manager) in the situation of network congestion.
-   Medium access control in Wi-Fi layer + hybrid routing reduces unnecessary broadcasts in the case of high device density or interference.
##      Phase 3: Real Application
###     Design a small smart-city network (1,000 IoT sensors, 50 traffic lights, 10 emergency vehicles). Decide protocols, justify choices, list failure points, then refine with AI feedback.
####    Dedigning a smart-city network (1,000 IoT sensors, 50 traffic lights, 10 emergency vehicles)
-   This means to connect 1,000 sensors, 50 traffic lights, and 10 emergency vehicles in a city so they can all communicate wirelessly and send data to a central city control system. All these are needed in a smart city to ensure that all activities proceed normal and making sure that citizens are comfortable.
####    Deciding protocols
-   The wireless protocol to be used here is the hybrid wireless protocol.
####    Justification
-   Given that this is a city and it encompases a whole lot of devices alltogether, the hybrid wireless protocols would be best to enure that both far ranged and close ranged devices operate as they should and transfer data correctly and smoothly.
####        Refined with AI
-   In a small smart-city network of 1,000 IoT sensors, 50 traffic lights, 10 emergency vehicles, most devices are fixed, gateways centralize communication, and mobile vehicles already use cellular. Hybrid routing adds unnecessary complexity, extra bandwidth usage, and battery drain. A simpler approach (mesh for sensors, Wi-Fi for traffic lights, cellular for vehicles) is sufficient, scalable, and energy-efficient.
#####   Steps on how this smart-city network works:
-   Step 1: Data Generation — IoT Sensors: 1,000 IoT sensors are placed all over the city, each sensor collects data at regular intervals. eg, a street sensor detects CO₂ levels of 120 ppm.
-   Step 2: Local Communication — Sensor Clusters: Sensors are grouped into clusters of aproximately 50 devices each. Devices communicate with nearby sensors using a mesh network and if one sensor can’t reach the gateway directly, it forwards its data via neighboring sensors (multi-hop).
-   Step 3: Data Aggregation — Gateways: Each gateway connects to multiple sensor clusters (maybe 50–100 sensors). They collect all data from their cluster, perform local aggregation or filtering (e.g., average pollution in that neighborhood), and forward it to the city server.
-   Step 4: Traffic Light Coordination: Traffic lights are connected to the nearest gateway using Wi-Fi. The city server receives sensor data and traffic light status and sends commands back. Example: If sensors detect heavy congestion at an intersection, server tells traffic lights to extend green time for the congested road.
-   Step 5: Emergency Vehicle Integration: Emergency vehicles (ambulances, fire trucks) move across the city. Vehicles use cellular or V2X communication to send real-time location to the city server. Server calculates optimal routes and can update traffic lights to give green corridors.
-   Step 6: Centralized Processing — City Server: The city server receives data from all gateways, traffic lights, and emergency vehicles and performs the following: Data analysis (e.g., detect pollution hotspots, congestion), decision-making (e.g., reroute traffic, alert emergency services), event triggering (e.g., send alerts to apps or update displays).
-   Step 7: Feedback and Actuation: Commands from server are sent back to gateways and then forwarded to: Traffic lights to change light timings, emergency vehicles to optimize routing, sensors to maybe change reporting frequency for critical areas.
##       Reflection:
###     % human judgment vs. AI contribution
-   From human judgment, it is difficult to tell and define exactly why and how everything in the city operates to ensure order but with the explanation and detail drawing by AI, everything is now clear.
###     Could you defend decisions without AI?
-    Yes, I can defend and make decisions without the help of AI.
###     What will you still remember in 6 months?
-   In this time, I would still remember that the existence of AI is just to help amplify my learning and not to replace my thinking and that the ethical use of it is the only way still be valued even in the dominance of AI.
##      Did AI make you sharper, or think for you?
-   It is very clear to me that AI have made me only sharper and have not helped to think and with this observation, i can conclude that I am using it the right way.