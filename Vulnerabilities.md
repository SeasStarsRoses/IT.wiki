1. [Spectre](#spectre)
2. [Unknown Sources](#unknown-souces)
3. [Meltdown](#meltdown)
***
1. # Spectre
According to [https://spectreattack.com/](https://spectreattack.com/):<br>
Which systems are affected by Spectre?<br>
Almost every system is affected by Spectre: Desktops, Laptops, Cloud Servers, as well as Smartphones. More specifically, all modern processors capable of keeping many instructions in flight are potentially vulnerable. In particular, we have verified Spectre on Intel, AMD, and ARM processors.<br>
<br>
The Linux Kernel 4.15 has Spectre [fixes](http://lkml.iu.edu/hypermail/linux/kernel/1801.0/04858.html) according to Linux Thorwalds.
***
# Unknown Sources
Test
***
3. # Meltdown
According to [https://spectreattack.com/](https://spectreattack.com/):<br>
Which systems are affected by Meltdown?<br>
Desktop, Laptop, and Cloud computers may be affected by Meltdown. More technically, every Intel processor which implements out-of-order execution is potentially affected, which is effectively every processor since 1995 (except Intel Itanium and Intel Atom before 2013). We successfully tested Meltdown on Intel processor generations released as early as 2011. Currently, we have only verified Meltdown on Intel processors. At the moment, it is unclear whether AMD processors are also affected by Meltdown. According to ARM, some of their processors are also affected.
