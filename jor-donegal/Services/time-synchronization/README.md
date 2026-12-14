# Time Synchronization

One of the most fundamental requirements for servers and services, communications equipment and host devices is for time synchronisation. There are a range of reasons for this priority.&#x20;

* Logging is useless without an accurate time stamp. The time stamp is essential for correlation of distributed communication events, forensic analysis, and potential evidentiary use in criminal proceedings. “….all debugging, security, audit, and authentication is founded on the basis of event correlation (knowing exactly what happened in what order, and on which side), and that depends on good time synchronization. “ (from ntp.org).&#x20;
* Many authentication protocols will not work without proper date and time configured; do some background reading on Kerberos, the authentication protocol behind Microsoft Active Directory and many other security systems.&#x20;
* In the financial world, typical guidelines for accuracy include a 50ms limit for [FINRA](https://www.finra.org/sites/default/files/notice_doc_file_ref/Notice_Regulatory_14-47.pdf) in the US. Under EU trading regulations [ESMA](https://www.esma.europa.eu/sites/default/files/library/2016-1452_guidelines_mifid_ii_transaction_reporting.pdf) (MiFID II) may require accuracy down to 100uS.&#x20;
* In the world of forensics, there is still little case law to define the required accuracy for logs.&#x20;

Despite all of this, the quality of clocks is very poor in standard computers equipment. Motherboards are synchronised using a quartz stabilized oscillator which has the technology and all the sophistication and accuracy of a domestic wall clock!

Applications may require time measurement with specific characteristics.&#x20;

* Precision: how close measurements of the same value are to each other, a measurement of random error, quantified by finding the standard deviation of a data set.&#x20;
* Accuracy: how close measurements are to the standard or true value, a measurement of systematic error, quantified by finding the average of a data set.&#x20;
* Uncertainty: refers to the level of doubt or error associated with a measurement when compared to its true value. The true value is usually unknown, and so it is not possible to directly compare a measurement to it. However, statistical methods may be used to estimate the range of values that the true value is likely to fall within, based on our measurement and the associated uncertainties.
