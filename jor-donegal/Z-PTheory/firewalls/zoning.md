# Zoning

One thing is very noticeable by its absence. The major firewall vendors seem reluctant to provide idealised topologies and reference designs. Standards are equally vague, the ISO 27000 series does not give us much to work with, despite six separate sub- standards on network security. The instrument Society of America (ISA) produced some reference designs with ISA 99 which was later adopted and became ISO 62443. This is one of those unusual standards which provides useful and implementable guidelines!

One of the major concepts is _zoning_.&#x20;

Imagine an oil-fired power plant. The warehousing area contains oil tanks, gas tanks, instrumentation, and some engineering workstations, along with complex automation equipment. The data flows are almost all internal to the warehousing area and have very little overlap with the other areas.&#x20;

The generator hall is similarly a stand-alone environment and cleanly divides into the oil burning section and the generator section with very little overlap.&#x20;

There will be a power substation with its own automation equipment and monitoring and again very little overlap.&#x20;

And finally, there is the office and administration area. Once again very little overlap.&#x20;

The ISA’s approach was to take each of these areas treat it as atomic in nature. Separate each zone completely with a perimeter firewall. Allow only well-defined data flows through these firewalls based on business requirements. Now a cyber incident in the office space does not cascade outside that zone, no matter how severe. This is a very simple concept but does not seem to be followed in enterprise networking. Do some background reading and understand how the Target breach occurred, this was the biggest breach of credit card data to ever occur when this happened c. 2013-14.
