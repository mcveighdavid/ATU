# Time

Time is important to us and ever since Einstein, just one more complicated thing! We are not going into Relativity in these notes but to handle timing and GPS time sources properly, we really should (!). The SI unit for time is the second and if you have ever tried to teach children how a clock works, you will have realised that our system of tracking time doesn’t make a lot of sense. The Egyptians/Babylonians/Greeks have much to answer for.&#x20;

Originally, the second was defined as 1/86400 of a mean solar day as determined by the rotation of the Earth around its axis and around the Sun. However, compared to modern technology and time requirements, the rotation of the Earth does not provide a uniform time standard. Generally, the earth’s rotation will slow due to tidal interaction, primarily with the moon. The solar day becomes approx. 1.7ms longer every century due mainly to tidal friction.&#x20;

A major earthquake can cause variations in the length of a day and long and medium-term variations exist without a definite causative model. The earth's rotation speed increased in 1999, the mean solar day became 1ms shorter (?). The 2004 Indian Ocean earthquake decreased the solar day by 2.68us. At time of writing (2018) new research is linking some of these time variations with the largest of earthquakes.&#x20;

In 1956 the second was redefined in terms of the annual orbital revolution of the Earth around the Sun. However, same problem, a solar year varies over time due to gravitational interactions and a range of other causes. Look up Milankovitch Cycles if you have a few free hours and a post graduate qualification in Applied Maths.&#x20;

In 1967 the second was redefined in terms of the oscillations of an atom of caesium-133, which were measurable by an atomic clock. The price of this hardware has reduced in recent years, I have had access to a component level clock at \<USD3k. I know I said I wouldn’t do Relativity, but these clocks are now so accurate that the effect of General Relativity in a gravity well is significant…. the altitude of the clock must be accounted for!&#x20;

International Atomic Time (TAI) is an atomic coordinate time standard that is computed by taking weighted averages of > 450 atomic clocks in > 80 laboratories, coordinated by the International Bureau of Weights and Measures (Bureau International des Poids et Mesures, BIPM). Coordinated Universal Time (UTC) is based on TIA offset by an integer number of seconds; as of 1st January 2017, TAI was 37 seconds ahead of UTC. It represents the time of day at the prime meridian, Greenwich, UK.

Coordinated Universal Time (UTC) is based on TIA. As of 1st January 2017, TAI was exactly 37 seconds ahead of UTC. Things are complicated by daylight saving. In Ireland, we spend several months each year (From 0100 on the last Sunday in March until the last Sunday in October) on BST/IST which is GMT+1. Since 1996 all the EU has used the same dates for summer time, however in the USA, they have changed the dates in recent years.&#x20;

UT1 is Mean Solar Time and whenever UTC ≠ UT1 by >.6 second we get a leap second inserted to bring clocks back in line with reality, either on June 30th or December 31st of that year. Leap seconds were added in 2005, 2008, 2012, 2015 and 2016.&#x20;

Time is complicated!&#x20;

All these issues cause problems for computers and protocols and there are implications for financial, safety, legal and technical areas. The protocols we use must be able to flag an imminent leap second and there are war stories each time a leap second is required, where software or an OS handles it incorrectly.
