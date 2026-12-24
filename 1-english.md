Writing code is only one part of *software engineering*. To understand what else it involves, let’s start with examples that may be easier to picture: bridges and engines.

## From Bridges and Engines to Software

In *civil engineering*, a bridge drawing does more than show what the bridge looks like. It helps explain how the bridge is designed to meet requirements and handle different conditions. For example, a bridge must support the weight of vehicles and withstand wind. Engineers also need to consider materials, location, safety, and cost.

![Technical drawing of the Powerscourt Bridge: deck plan and north elevation](https://thumb.wikimedia.org/wikipedia/commons/thumb/1/1c/Deck_Plan%3B_North_Elevation_-_Powerscourt_Bridge%2C_Spanning_Chateauguay_River%2C_First_Concession_Road,_Elgin-Hichinbrooke,_Huntingdon_County,_Quebec,_Canada%2C_Chateaugay%2C_HAER_NY-332_%28sheet_2_of_7%29.png/1280px-thumbnail.png)

*Technical drawing of the Powerscourt Bridge (deck plan and north elevation), prepared by Thomas M. Behrens and Naomi Hernandez for the Historic American Engineering Record (2003). Public domain; [image source](https://commons.wikimedia.org/wiki/File:Deck_Plan;_North_Elevation_-_Powerscourt_Bridge,_Spanning_Chateauguay_River,_First_Concession_Road,_Elgin-Hichinbrooke,_Huntingdon_County,_Quebec,_Canada,_Chateaugay,_HAER_NY-332_(sheet_2_of_7).png).*

Now let’s turn to *mechanical engineering*. In a motorcycle engine, burning an air-fuel mixture produces expanding gases that push the piston. The crankshaft converts the piston’s up-and-down motion into rotation, which is then transmitted to the wheel through the transmission.

As a general illustration, this animation shows how a four-stroke internal combustion engine works. It is not a design for a specific motorcycle engine.

![Animation of a four-stroke internal combustion engine](https://upload.wikimedia.org/wikipedia/commons/3/35/4-Stroke-Engine-with-airflows_numbers.gif)

*Source: UtzOnBike; derivative work by Cuddlyable3 and Jahobr. [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:4-Stroke-Engine-with-airflows_numbers.gif), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).*

Engineering designs are eventually built and tested: a bridge design becomes a bridge, and an engine design becomes a working engine.

We’ve looked at *civil engineering* and *mechanical engineering*. What about *software engineering*?

For an example of a *ride-hailing* system design, take a look at this conceptual [Uber/Lyft/Ola diagram](https://github.com/codekarle/system-design/blob/master/system-design-prep-material/architecture-diagrams/Uber%20System%20Design.png). It is fairly dense, so it may be easier to read at full size. It does not represent the official internal architecture of any of those companies. Source: CodeKarle; the repository is licensed under the [MIT License](https://github.com/codekarle/system-design/blob/master/LICENSE).

Just as civil engineering produces bridges and mechanical engineering produces engines, software engineering produces software and the systems that make it work. Users may interact with it through an Android or iOS app, while other parts run on servers and communicate with services and data stores.

## Engineering Is Also About Decisions

So, what is engineering? It is more than designing: it also means understanding requirements, building a solution, testing it, and then operating and maintaining it. Each part has a role, and decisions need to account for requirements and constraints such as cost, safety, performance, and reliability.

For example, civil engineers need to make sure a bridge can withstand its expected loads and the conditions at its location. In software, we need to think about how a system can keep serving users as demand grows. A *load balancer* can distribute traffic across multiple servers, while *autoscaling* can add or remove instances based on demand. Neither is a fix for every problem, though: database capacity, service dependencies, and potential failures also need to be considered and tested.

Requirements and constraints lead to technical decisions. When should we use an HTTP API built around REST, and when would a persistent connection such as WebSocket be a better fit? Which database or programming language is appropriate? Do we need a *message broker*, a *rate limiter*, or Redis? Does a service need *autoscaling* and a *load balancer*? The answers depend on the problem and the trade-offs involved.

### A Technical Decision: Sending Driver Locations

Imagine an app that needs to send a driver’s location periodically while the driver is online, while the server needs to quickly send ride offers or status updates.

One option is for the app to send periodic HTTP requests (*polling*) to update the driver’s location and check for new offers. This approach is relatively simple and works when updates do not need to be very frequent. But polling too often increases the number of requests, and a server notification may be delayed until the next request.

Another option is to use WebSocket to keep a connection open between the app and the server. The app can send location updates over that connection, and the server can send ride offers without waiting for another request. This can be a better fit when communication needs to be frequent and fast. REST can still be used for other actions, such as signing in or requesting a ride.

WebSocket also comes with trade-offs: the server has to manage many long-lived connections and handle clients disconnecting and reconnecting. It is not always the better choice. If real-time updates are not important, polling may be simpler. If fast, two-way communication is needed, the benefits of WebSocket may justify the added complexity.

Software engineering is not just about making software that works. It is about designing, building, testing, and maintaining systems that meet their requirements and remain reliable as conditions change. Technology choices are part of that process—not the end goal.
