### TODO - Main question and general info

## Context

As a robot operator, I want to be able to use a robot for fire extinguishing if possible so that human firefighters are not in danger.
As a firefighter, I want to be able to stay on the outside of buildings which verge on collapsing. I want to be able to send in a robot to make sure I'm safe.

### TODO - Main question


### TODO - Main Research

## Subquestions
[Fire types](#Firetypes)

[Fire detection](#Firedetection)

[Waterproofing the robot](#Waterproofing)

[Fireproofing the robot](#Fireproofing)

[Field research](#Fieldresearch)



# Firetypes
To know what kinds of fire we may need to extinguish
## Responsible Persons
> Jens (Main researcher)

## Management summary
This short part of the fire extinguisher robot is necessary for future research. The results are as follows:
### TODO - EMBED IMAGE


# Firedetection  
The idea for this robot in the swarm is that this robot will be sent to an area with relatively high-temperature measurements to employ fire detecting capabilities to ensure either:  
- Fire is present  
- No fire is present  
  
When a fire is detected the robot will be able to use fire extinguishing methods so that the area is less dangerous to humans.  
## Responsible Persons
> Jens (Main researcher)
> 

  
## Types of fire detection  
### UV  
- Uses the solar blind spectrum of 240-280 nm  
- Can be used to 'confirm' possible false positives  
- Not to be used in areas with other sources of UV light in this spectrum (arc welding, electric discharging)  
- Quick response and good sensitivity  
- Sooty smoke can impair detection capabilities  
  
### UV/IR  
- Moderate response time  
- Suited for outdoor use  
  
### Multi-spectrum Infrared (MSIR)  
- Less prone for artifacts (from non-fire sources)  
- Up to 60 m detection range  
  
### CCD Imaging  
- Visual detection combined with flame detection algorithms  
- Can be used in different spectral bands  
- Is not dependent on emissions like carbon dioxide to detect fires  
- Cannot detect flames invisible to the naked eye (hydrogen)  
- Sooty smoke can impair detection capabilities  

## TODO - Conclusion


## Sources
Le Maoult, Y., Sentenac, T., Orteu, J., & Arcens, J. (2007). Fire Detection. Process Safety and Environmental Protection, 85(3), 193–206. https://doi.org/10.1205/psep06035



# Waterproofing

Because the Fire Extinguishing robot has to handle water, it must also be secured against it. The robot should not fail in self-made environments. However, the term waterproof is vague and unclear, so first, a definition must be made as to what waterproof means for this robot. Secondly, this research will be solely focused around making sure that the electronics of the robot will operate under humid and wet circumstances. It will provide help for waterproofing the circuits, but not the robot itself.


## Definition
Due to the ambiguous nature of the term, we have to sort out what we mean with it. The International Electrotechnical Commission published the IP Code. This code provides detailed information about the limitations of the device in a more concise manner than _"Waterproof"_.


Due to the nature of the circumstances, IP should be at least level 4. The IEC 60529 standard states that Level 4 must comply with the following:
"Water splashing against the enclosure from any direction shall have no harmful effect, utilizing either: a) an oscillating fixture, or b) A spray nozzle with no shield.
Test a) is conducted for 10 minutes. Test b) is conducted (without shield) for 5 minutes minimum."


## Options
All options are a form of resin, in which the circuit board is submerged. Then, when the resin is cured, the circuit board will be completely surrounded by a protective layer.  The choice was made between resins and conformal coating, but because the added weight of the resin was not a problem and the benefit of the added mechanical protection by the resin, the conformal coating was not further researched.


- Epoxy resin. 
	Epoxy resin forms a hard and inflexible encapsulation.

	Advantages:
	- Provides better thermal conductivity than air
	- Protects the circuit against dust and moisture


	Disadvantages:
	- Slow curing time
	- High exothermic reaction




- Silicone resin
	Advantages:
	- Higher operating temperature (180C)
	- Excellent adhesion to metals and plastic

	Disadvantages:
	- More expensive
	- Very slow curing time


- Polyurethane resin
	Polyurethane resin forms an elastic and rubbery shell.

	Advantages:
	- Provides better thermal conductivity than air
	- Protects the circuit against dust and moisture
	- Excellent electrical insulation
	- Good adhesion to metals and plastic
	- Lower exothermic reaction than Epoxy resin

	Disadvantages:
	- Lower operating temperatures (130C)


# Sources
1. IEC 60529, “degrees of Protection Provided by Enclosures (IP Codes),” Ed. 2.1 (Geneva: International Electrotechnical Commission, 2011)

2. High-Performance Resin Chemistries for Electronics Protection. (z.d.). Visited on 22 March 2019,
https://www.electrolube.com/technical-articles/high-performance-potting-compound-chemistries-for-electronics-protection/

3. Conformal Coating vs. Encapsulation - Protecting Electronic Devices, Which Do I Choose? (z.d.). Visited on 22 March 2019, https://www.electrolube.com/technical-articles/conformal-coating-vs-encapsulation-protecting-electronic-devices-which-do-i-choose/





# Fireproofing
Modern circuit boards are rated at an operating temperature of 140C maximum. Any higher than that and the boards can behave unpredictably. To increase the reliability of the fire fighting robot, it is important to keep the electronics below that temperature.

# Possible solutions:

### Protecting the robot
- Intumescent coating. This kind of coating will expand when it comes in contact with high-temperature situations and act as an insulation layer. However, this coating can expand up to 50-100 times<sup>1</sup>.
- Fire retardant coating. This kind of coating is used on materials which can combust on their own. It works by releasing a fire-dampening gas when heated <sup>2</sup>. This prevents the fire from starting. Whenever a robot requires combustible components, this coating is necessary.

### Cooling the circuitry
- Air-based cooling. Small embedded circuitry make use of passive cooling with a heatsink, which relies on convection to circulate the air above it. This is not suited for more industrial machines, as they require more power. It can be upgraded by using fans to force cool air over the heatsink to dissipate more energy.
- Thermoelectric cooling. This type of active cooling works through applying a voltage to a thermocouple, allowing heat to pass from a hot side to a cold side. This type of active cooling has an increased cooling capacity of up to 64.8%, as well as reducing its energy usage by 39.3%<sup>3</sup> 


## TODO - Conclusion

## Sources
1. B Dahm, D. (1996). Reformulation of fire retardant coatings.  _Progress in Organic Coatings_,  _29_(1-4), 61–71
2. Hull, T. R., Witkowski, A., & Hollingbery, L. (2011). Fire retardant action of mineral fillers. _Polymer Degradation and Stability_, _96_(8), 1462–1469. https://doi.org/10.1016/j.polymdegradstab.2011.05.006
3. Sun, X., Zhang, L., & Liao, S. (2017). Performance of a thermoelectric cooling system integrated with a gravity-assisted heat pipe for cooling electronics. _Applied Thermal Engineering_, _116_, 433–444. https://doi.org/10.1016/j.applthermaleng.2016.12.094


## TODO - Field research