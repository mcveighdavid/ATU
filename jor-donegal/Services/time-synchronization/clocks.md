# Clocks

Several technologies are available as local clocks with specific characteristics in cost, complexity, precision and drift. Quartz crystal oscillators (XO) are inexpensive, but the operating frequency is affected by temperature and aging of the crystal. To compensate for temperature, Oven Controlled Crystal Oscillators (OCXO) are designed to be stable and precise by controlling the temperature of the crystal. The crystal is housed in a temperature-controlled oven, keeping the crystal at a constant temperature, preventing temperature variations from affecting its frequency stability. OCXOs offer high accuracy, low phase noise (stability in the frequency domain) and a low aging rate. Slightly cheaper but with lower stability, Temperature Controlled Crystal Oscillators (TCXO) are also utilized.&#x20;

Chip Scale Atomic Clocks (CSAC) have become affordable and practical. Although they exhibit greater phase noise, they have better long-term stability compared to OCXO. Rubidium and Caesium may both be used in CSACs, with Caesium being more typical. The primary difference between the two clocks lies in the resonance frequency used to measure time, Rubidium at c. 6.8 GHz and Caesium at c. 9.2 GHz. The difference in frequency and underlying physics can result in differences in the stability and precision. Rubidium oscillators are more stable than quartz but have a limited lifetime of typically 5-7 years.

GNSS systems are commonly used as a basis for synchronising remote clocks. Traceability is an important concept in metrology, in this instance that the clock measurement can be related to a specific reference such as UTC, through an unbroken chain of comparisons with specific uncertainties. The only true time reference is that at a jurisdiction’s metrology institute, and with time transfer to any subsidiary system, frequent adjustments are necessary. A GNSS time service has traceability to UTC, but there are subsidiary UTC standards depending on the satellite constellation used.

Read the original papers for more detail on clocks.

This content extracted from:&#x20;

O'Raw, J., Laverty, D. and McFadden, D., 2023, August. Precision Time Protocol (PTP) Using LinuxPTP on Single Board Computers. In _2023 58th International Universities Power Engineering Conference (UPEC)_ (pp. 1-5). IEEE.

D. M. Laverty, J. O’Raw, D. McFadden, S. McClelland and H. Kirkham, "Wide Area Time Distribution System using Microwave IP Networks and LinuxPTP," 2024 IEEE Power & Energy Society General Meeting (PESGM), Seattle, WA, USA, 2024, pp. 1-5, doi: 10.1109/PESGM51994.2024.10688551.&#x20;
