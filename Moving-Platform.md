# 1.Description

The modules sole responsibility is to be a platform that is able to move different modules from point 'A' to point 'B'. This module could be aerial, ground-based or a nautical vehicle. For ease of testing and chance of realization of the product the CEO has chosen that the 'Moving Platform' module has to be a ground based vehicle for now. In the next few weeks team 4 will be testing several different ground based vehicles that are available from the 'Turing-lab'.

# 2.Interface description
### input:
Signal to motor to reach a certain amount of wheel rotation.

### output:
Signal from motor that gives a rotational value (depends on chosen motor).

# 3.Research

## 3.1 Comparison of different platforms

**Preface research Moving Platform**

In the chapter *Aerial Platforms* team 4 will research the different options for aerial drones. We will have an indepth look at the ‘fixed wing drones’, the ‘blimp drones’ and the quad copters. We will take a look at the pros and cons of each individual type of drones, and less at the material based construction, since this looking at the material is more of an economic look, while our team wants to establish an objective look at the capabilities of the drone types.

In the chapter *Ground Platforms*, team 4 will present a fair comparison between land vehicle drones with threads and with wheels. We have decided to exclude individual moving legs or bipedal humanoid droids for a multitude of reasons, one being the lack of actual expertise to realistically develop such a bot. Hence, comparing threads versus wheels offers the possibility to go deeper into the research and not being distracted by a nonsensical time waster such as walking droids.

The chapter *Marine Platforms* will give a look at the possibilities of robots on water, both super and sub nautic vehicles have been researched. Amphibious vehicles have not been researched, as the team made the decision that it wanted to properly differentiate between all of the elements, and not have (for now) a cross-over drone. 

In *Comparison matrix* a matrix will be presented that sums up the previous chapters in an easy to understand matrix.

### 3.1.1 Aerial platforms

#### 3.1.1.1 Analysis of a Fixed Wing Drone.


The fixed wing drone is the fastest of all drones. A consumer fixed wing drone can reach speeds of 80 km/h, and has an average air time of 45 minutes. This gives the fixed wing drone the potential of reaching targets 60 km away, though it won’t have the fuel to return to the location it came from. By adjusting the material of which the fixed wing drone is made, it could achieve greater air time, and thus have a bigger action radius. A thin skin of solar panels, combined with broad wings could give this type of craft a considerable boost in longevity, though at an increased cost.

This drone type is best use to keep a watchful eye in the air, and that could reach wanted locations over a specific zone within a moments notice. Some expensive drone types have the ability to land and lift of by itself, and with the correct programming it could circulate around a specified gps location, giving the user a continues overview of any location.

Another great benefit of the fixed wing drone, is the fact that there are a lot of different building kits available, giving the user the freedom of adding his or her own modifications to the plane, suiting the users needs. This comes with the risk of over supplying the drone with modifications, causing it to become a jack of all trades, but master of none.

Our advice is, after taking the pros and cons list into consideration, to have a fixed wing drone be used for aerial overview and nothing else, this in combination with a hot swappable battery give this type of drone the power of an eagles perspective on any type of large scaled disaster site.


**Pros Fixed wing drone:**

- High action radius
- Fast
- Continuous air time
- Overview of site
- Modular potential

**Cons Fixed wing drone:**

- More difficult to fly than other aerial drones
- Higher risk in use 
- Never stationary in air
- Limited space for modules
- Modules need to be lightweight

The last thing to consider when deciding on what type of drone to choose is the price. The total price of a single drone comes down to what kind of material the drone should be built from, and the quality of modules the drone holds. This can vary wildly and it comes down to what you want to drone to do. A single fixed wing drone can come as cheap as EU 150,- up to EU 30,000.

#### 3.1.1.2 Analysis of a zeppelin/blimp drone
**Introduction**

Airships, blimps, balloons and/or zeppelins have been used since the late 1800’s as an inventive way to travel and transport goods. The zeppelin was constructed because people wanted a more controllable type of balloon because they can stay afloat for a really long time.

**Types**

We can point out the following types of airships that will be useful for our project:

- Zeppelin: an airship with a skeleton for keeping its shape
- Blimp: an airship that maintains it shape by over-pressurizing the gas inside the balloon
- Balloon: an airship that is generally controlled by heating air inside the airbag.
 
Making a zeppelin will be costlier than a blimp because of the construction of the skeleton that has to be made from aluminium or another light metal or alloy. A blimp can easily be home made as shown in this article:

https://www.instructables.com/id/Arduino-Radio-Controlled-Hydrogen-Blimp/
 
It is evident that a blimp will be more cost effective to produce, even more than a drone since it mostly consists of an inflated bag filled with a lighter-than-air gas.

**Lifting gasses**

We must determine what the best lifting gas will be for our airship if we want to implement an airship.
 
Molecular hydrogen is the lightest gas of them all but has some properties we do not want to deal with, mainly it being a highly flammable gas. On the other hand it has the best lifting capabilities. Since we have to test our airship and it has to save lives using a flammable gas is not an option.
 
Helium is the second lightest gas and has the big improvement over hydrogen that it is not flammable. The problem with both helium and hydrogen is that the molecules are really small and can diffuse through a lot of materials. Helium has this effect slightly less than hydrogen. This effect makes it so that eventually the airbag will deflate.
 
Helium seems to be the sanest option in terms of both lifting capabilities and flammability

**Conclusion**

A blimp filled with helium seems to be a very good option to hang a platform underneath.
Analysis of a Quadcopter-drone

#### 3.1.1.3 Analysis of a Quadcopter-Drone

The last aerial type drone we researched is the classic and all familiar ‘quadcopter drone’. It is the most readily available drone on the consumer market and is proven through and through to be a reliable type of drone. It would be an easy decision to just go with this type of drone, if chosen for an aerial drone, especially since there is a quadcopter collecting dust in the ‘Turing-lab’. However, research will show that even a quadcopter comes with its own type of negatives.

For the most part, the quadcopter is a strong and agile drone. The fastest quadcopter drone on record flies at a whopping 300 km/h, but only for a short time, nonetheless the speed potential is there if it is ever needed. This type of drone has the ability to stay stationary in the air, which could be extremely useful for information gathering purposes. Depending on the modules that the drone has to carry and therefore has to power, the quadcopter has a severely limited airtime. The best airtime for a quadcopter is around 23 minutes.

One major flaw however is the fact that for balance purposes most modules need to be hung at the bottom of the drone. This is because otherwise the quadcopter has the tendency to be tip over. Other than that, the quadcopter drone is a real versatile aerial drone, it comes in many different sizes and materials and has a decent amount of carrying capacity.

**Pros quadcopter drone:**
- Flexible
- Easily deployable
- Decent range
- High speed
- Stationary in air
- Good modular potential
- Strong swarm potential

**Cons quadcopter drone:**
- Somewhat fragile
- Limited airtime
- Low amount of modulair carrying capacity 

### 3.1.2 Ground platform

#### 3.1.2.1 Introduction

For the ground platform we are comparing treads vs wheels.

**Wheels** |   |   | **Threads** |
--- | --- | --- | ---
Pros | cons | pros | cons
low production costs | has difficulties driving over obstacles | power efficiency | less maneuverability
speed | has difficulties driving over snow | traction | difficult to repair
maneuverability | downtime | moving on rough terrain | lower speed
lightweight | short life | aesthetics | 
simplicity |   | less ground impact | 
materials |   | weight growth potential | 


#### 3.1.2.2 Costs
There is a big *initial* price difference between wheels and continuous tracks,
but keep in mind that we are not just looking at the initial price. We need to take a few more things in mind. The first thing that probably came to your mind is the **maintenance** costs.
Whilst new wheels are much cheaper than tracks, the big downside of them is that wheels need to be replaced more often. Wheels have about 600 hours of operational use, while tracks have up to 1’600 hours of operational use. The second point we need to think about is **downtime**. Wheels run a much bigger risk of breaking in the form that they could run flat and need replacing.

#### 3.1.2.3 Speed and Efficiency
While both wheeled and threaded vehicles can reach high enough top speeds, wheeled vehicles can do so much easier. This mostly has to do with friction. Friction is a force that is applied in the opposite direction of velocity. Treads often have more surface area connected to the ground they are moving on, than wheel based vehicles do. That extra area does make them very stable, but at a cost. The catch is that if you increase the connected area between the vehicle and the surface, you also increase its friction. Meaning you will need more power to compensate for the extra countering friction. This is where efficiency comes into play. Efficiency is the ratio between power and performance. Threaded vessels need more power to get the same performance compared to similar wheeled vehicles which have significantly less area touching the ground.

The reason why threaded vehicles still exist has everything to do with function. Threaded vehicles use their treads as big “wheels”. The benefit of having such enormous “wheels” is that it is harder for them to lose connection to the ground. Imagine a small river running through a forest. When you drive over that river, a smaller diameter wheel might get stuck and won’t be able anymore to exert its force onto the ground to push itself forward, thus resulting in your vehicle getting stuck. Tracks on the other hand can cross over the gap as long as they are longer than the gap is wide.
This can be a reason to sacrifice some efficiency or speed for a more widespread coverage of terrain types.
Durability
It is important to look at the durability for both wheels and tracks,
because we want something that stay operational for a long time.

It all depends on what kind of terrain we are operating on,
if the terrain consists mostly of concrete or asphalt it is much better to use wheels since these kinds of terrain can actually damage tracks.

However, tires can be damaged by almost anything. For example a puncture is quite easily achieved if driving over rough terrain. The tracks do not have a problem with this as they are immune to such problems.
Weight
You cannot pinpoint an ideal weight for a drone per surface. However, you can compare the most important common factor, pressure. Pressure is the amount of force applied per amount of contact area. Treaded vehicles have the advantage of having much more contact area than normal wheels do. This allows them to accommodate more equipment before they exerting the same amount of pressure as wheels do. For hard surfaces like cities we recommend wheels. But for overall versatility we would choose tracks.

#### 3.1.2.4 Conclusion

After looking at all the options, our advice is to go for continuous tracks. This is because 
looking at our possible operational sites the tracks can easily handle these kinds of terrain.
They is very versatile for the types of applications we can foresee.


### 3.1.3 Marine platform

#### 3.1.3.1 Introduction
For the marine platform we have decided to research two different options. A standard boat and a submarine. The reason we have chosen for those two options is because you can either be in the water or on top of the water.

Going for a marine platform is going to be a more expensive option than the other two. This is because there are no available marine platforms in the TI lab. So if the company decides to make a boat or submarine all parts have to be bought.

Testing the different platforms is also going to be difficult and expensive. If the platform sinks or components aren’t waterproof / are in a waterproof area, they will break and new components have to be installed.

#### 3.1.3.2 Boat platform

With *boat platform* we mean a marine platform that floats on water, and can only traverse on water. So by this definition, an amphibious platform, even if it can float on water, will not be included. Because a boat platform can be much simpler than a submarine or any amphibious platforms, the boat platform will be the least complex platform when a robot needs to be able to traverse water. In this paragraph we will describe aspects that make a boat platform a good choice, and aspects that make it a bad one. So this platform can easily be compared with the other platforms described in this document.

To start, a look at the costs involved will be taken. Here, it is important to note that there are no boat platforms available in Turing lab, therefore new platforms will have to bought. The price for these platforms vary greatly, depending on the material, size and whether they are enclosed or not. Some examples:

**DH 7010-08 boat hull (open top):**
- Price: $9.80
- Length: 39 cm
- Opentop? Yes
- [Link to AliExpress](https://www.aliexpress.com/item/Free-shipping-wholesale-RC-Boat-Double-Horse-DH-7010-boat-hull-2-pcs-lot-7010-08/32692403775.html?spm=2114.search0104.3.21.58fa4807TeohuR&ws_ab_test=searchweb0_0,searchweb201602_7_10065_10068_10890_319_10546_317_10548_10696_10084_453_454_10083_10618_10304_10307_10820_537_536_10902_10843_10059_10884_10887_321_322_10103,searchweb201603_70,ppcSwitch_0&algo_expid=f3fdb45d-e07e-4930-a3ed-2aa208ddec3b-3&algo_pvid=f3fdb45d-e07e-4930-a3ed-2aa208ddec3b&transAbTest=ae803_4)

**DH 7010-08 boat hull (enclosed)**
- Price: $15.30
- Length: 39 cm
- Opentop? No
- [Link to AliExpress](https://www.aliexpress.com/item/Free-shipping-DH-7010-08-rc-boat-parts-Original-factory-boat-hull/32861308495.html?spm=2114.search0104.3.56.58fa4807TeohuR&ws_ab_test=searchweb0_0,searchweb201602_7_10065_10068_10890_319_10546_317_10548_10696_10084_453_454_10083_10618_10304_10307_10820_537_536_10902_10843_10059_10884_10887_321_322_10103,searchweb201603_70,ppcSwitch_0&algo_expid=f3fdb45d-e07e-4930-a3ed-2aa208ddec3b-8&algo_pvid=f3fdb45d-e07e-4930-a3ed-2aa208ddec3b&transAbTest=ae803_4)


**FT012 boat hull**
- Price: $26.99
- Length: 46cm
- Opentop? No
- [Link to AliExpress](https://www.aliexpress.com/item/FT012-1-Boat-Bottom-Main-Body-Main-Cover-FT012-2-Boat-Cover-FT012-3-Inner-Hull/32595075558.html?spm=2114.search0104.3.135.58fa4807TeohuR&ws_ab_test=searchweb0_0,searchweb201602_7_10065_10068_10890_319_10546_317_10548_10696_10084_453_454_10083_10618_10304_10307_10820_537_536_10902_10843_10059_10884_10887_321_322_10103,searchweb201603_70,ppcSwitch_0&algo_expid=f3fdb45d-e07e-4930-a3ed-2aa208ddec3b-19&algo_pvid=f3fdb45d-e07e-4930-a3ed-2aa208ddec3b&transAbTest=ae803_4)

**H750 boat hull**
- Price: $144.90
- Length: 75cm
- Opentop? No
- [Link to AliExpress](https://www.aliexpress.com/item/Fiber-Glass-H750-RC-Electric-Brushless-Boat-KIT-Model-Bare-Hull-Only-Toy-Boats/32794235806.html?spm=2114.search0104.3.2.64c64807vh1dea&ws_ab_test=searchweb0_0,searchweb201602_7_10065_10068_10890_319_10546_317_10548_10696_10084_453_454_10083_10618_10304_10307_10820_537_536_10902_10843_10059_10884_10887_321_322_10103,searchweb201603_70,ppcSwitch_0&algo_expid=66ca1281-744d-48ea-9748-99c09e169743-0&algo_pvid=66ca1281-744d-48ea-9748-99c09e169743&transAbTest=ae803_4)

Overall, a boat platform is not necessarily more expensive than ground or air platforms. But the boat platforms will have to bought, while some ground- and air platforms are already available in Turing lab.

Assuming that the platform is enclosed, boat platforms can be quite durable. Considering that the boat will only traverse on water, there are not a lot of threats to the platform. The platform may bump into an obstacle when there is a strong current, but if the platform is made from a proper material it will be able take a punch. And, still assuming it is an enclosed platform, water will not be able to affect the electronics onboard.

The energy efficiency of the average boat is lower than that of the average ground vehicle. The boat and the car both have to deal with air resistance, but the boat also has to push water out of the way. Water is rather heavy and therefore it requires a lot of energy to move. Although some hulls are designed to lift themselves out of the water when at speed, the hull will always be in the water to some extent. Closely related to the energy efficiency, the speed of a boat platform will probably be slower than a ground or air platform with the same power output, simply because the efficiency of a boat platform will be lower. Another effect of the lower efficiency is a shorter action radius; because of the lower efficiency, more power is required to travel long distances. This negatively affects battery life and therefore the action radius.

The deployability of a boat platform, and marine platforms in general, is rather low; they cannot search anything that is not reachable by water. Even if the disaster area is flooded, the boat platform will not be able to enter buildings that are not entirely flooded. Furthermore, the platform cannot effectively traverse water bodies that have a strong current.

Unfortunately we do not have any bodies of water in the vicinity that are large enough to properly test a boat platform. Additionally, if during the testing the electronic components come into contact with the water they might break and new components have to be ordered. Therefore, testing a boat platform will prove to be difficult. Additionally, because the platform needs to be waterproof and floating, the complexity of a boat platform may be larger than a ground platform. We do not, however, believe that the complexity will be too large for the current project and timeframe.

Modularity on a boat platform is rather difficult, because the boat needs to be balanced and waterproof at all time. Especially the balancing will be difficult, because the modules will have to be around the same weight. This means that more communication between the teams that make the modules is required. In addition, the carrying capacity will be limited to the maximum weight the boat can carry before either sinking or not being able to move, depending on the strength of the motor. Because of this, the carrying capacity of a boat platform is more limited than that of a ground platform.

#### 3.1.3.3 Underwater platform
With an underwater platform we mean either a submarine or a submersible remote operated vehicle(ROV). This paragraph will describe the different aspects that make an underwater platform a good choice, and the aspects that will possibly make it a bad choice. With these kind of information we can compare this platform with the other platforms.

As told in the previous chapter the problem with using platforms that will be used in water is that when tests go wrong the material will most likely break. The second issue is that there isn’t any proper testing area available for underwater platforms. The next problem we have is that there are no available underwater platforms in the Turing lab. This means everything has to be bought or 3D printed which will require quite a bit of effort.

To create an underwater platform we have to make the design ourselves as there are no available modulair platforms available. What we can do however is use an remote controlled submarine and mod it for our own use. The costs of those RC submarines costs from 15 euros to 2000,-

To create our own submarine we will need several items:
- The boat including ballast weights, watertight lid;
- A propulsion system;
- Steering system;
- A receiver system

The problem with the receiving system is that radio transmission cannot reach the platform in deep water. So the vehicle has to be either fully automatic, driven with a cable, optical or using an acoustic modem which is rather expensive and a lot of research is still happening for this kind of transmission. Another problem with an underwater platform is that the option to make it modular is rather difficult as the the platform has to be fully waterproof. 

Overall speaking making use of an underwater platform is not a good choice. It is difficult to test, it can become quite costly and difficult to either create one ourselves or to buy one. If we really do want an underwater platform more research is required but right now it is a waste of time as the cons heavily outweigh the pros.

### 3.1.4 Comparison matrix

X | Threaded | Wheeled | Blimp | Drone (fixed wing) | Quadcopter | Boat | Submarine
--- | --- | --- | --- | --- | --- | --- | ---
cost | - | + | + | + | + | - | --
durability | + | + | - | -- | + | + | +-
efficiency | ++ | - | +++ | ++ | + | -- | --
speed | - | ++ | --- | +++ | ++ | - | -
deployability | + | + | -- | +++ | +++ | - | ---
testability | +++ | +++ | ++ | ++ | ++ | --- | ---
complexity | -- | + | - | - | - | - | ---
action radius | ++ | + | +++ | +++ | ++ | - | ---
modularity | +++ | +++ | ++ | -- | + | -- | ---
carrying capacity | +++ | + | +++ | -- | + | - | --
size | + | + | --- | + | ++ | + | -


As you can see in the table above is that ground and air have a lot of positive points. Water has a lot of negative points and we advice to put the priority of water down. Ground will most likely be the most important platform as you can use it in a lot of different situations. The costs of ground is also pretty cheap because a lot of resources are available from the Turing lab. This also counts for air.

