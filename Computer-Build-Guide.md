# Custom Built Computers
The RNA-seq work completed in this repository was completed on a home built computer. While I used several guidelines to construct the Linux computer, I had several hiccups that I think could have been avoided with a better guide. As such, I have put together a simple guide to building a computer specifically for bioinformatics.

## The CPU
The processor, or central processing unit (CPU), is the brains of the computer and initially the most important part from my point-of-view. It tells you what type of motherboard you'll need, type of power output you'll need, what kind of DDR you can use, etc. More importantly, starting with this component really sets the stage for the whole computer and helps limit the type of motherboard you can use. 

Additionally, it has some specific consequences for bioinformatic applications. If you've read a few aligner commands, you'll see they often use optional thread parameters. This means you can parallel process a set of commands, which is key for timely completion. For example, BWA alignment often uses a thread number of 30, and TopHat2 often uses a thread number of 16 (-p 16, --threads 16). Imagine running those same commands with one or four threads. Honestly, that's just time I don't have to throw away. As such, I recommend a small built computer with a minimal of 8-cores, which significantly limits your options for CPU choices.

### AMD vs Intel
If you're just walked into the computer tech, you might not have even heard of AMD processors. That's simply because Intel owns a majority of the marketshare for processors including server processors. AMD is just as good, cheaper, but with limited options; however, there are several 8-core (even DDR4 compatible) CPUs to choice from. If you have a little extra money, then go ahead and purchase an Intel, but I recommend purchasing an AMD.

### Key Parameters
+ Operating Frequency: Clock rate determines the speed of the processor ([More info](https://en.wikipedia.org/wiki/Clock_rate))
+ L2/L3 Cache: It is the on-board chip memory that can be used to do processes faster ([More info](https://en.wikipedia.org/wiki/Cache_memory))
+ Thermal Design Power: How much energy does this chip use and how hot is it going to get, ([More info](https://en.wikipedia.org/wiki/Thermal_design_power))

How hot it will get determines the type of cooling system you'll need, or how many additional fans you'll need to install. How much energy consumed determines the minimal power supply you'll need (see **Power** for more details).

## The Motherboard
Now that you have a CPU, the motherboard is the next step. It's the second most important piece, which determines RAM, power, and the case. If you purchased an AMD CPU, then you will need to get a AMD motherboard as well. It is also important to use the socket type from the CPU in your search for motherboards, otherwise you're CPU chip might not fit. Furthermore, this is the time to start thinking about what additional cards and ports you're going to want, because you'll need to have space for them on the motherboard. 

### Key Parameters
+ RAM
    + Slots: The number of slots determines the maximum amount of RAM you're computer can have. As bioinformatics is big data analysis, you'll need lots and lots of RAM, so always go with 4 slots.
    + Support: This is the maximum amount of RAM the motherboard can handle. For bioinformatics, you will need a minimal of 32G assuming you are not trying *de novo* alignment, which needs significantly more RAM. I use 32G, because this is the minimal requirement for programs like STAR, a key aligner for circRNA detection pipelines.
    + Compatibility: Compatibility with DDR RAM, (see **RAM** below)
+ SATA ports: The motherboard also determines the number of SATA ports, which dictates how many drives (hard drives, solid state drives, optical drives, etc.) you can have in your computer. And don't get just any type of SATA port. Get 6.0Gb/s because any other transfer speed is archaic. 
+ PCIe
    + Slots: These are places here you will put a graphics card, wireless, etc. It's the safety net if your motherboard doesn't have all of the ports you need (i.e. HDMI, USB, LAN). So don't let the types of ports attached to the motherboard get in the way of your purchase.
    + Types: You'll see 3.0, 2.0, and 1.1 PCI express slots. Just make sure that the slot type matches your actual PCIe purchase. ([More info](https://www.trentonsystems.com/industry-applications/pci-express-interface))

For a bioinformatics, I recommend minimal of 6, 6.0Gb/s SATA ports, 32G with upward expansion to 64G RAM, 2 to 3 PCIe slots. Don't worry about form factor at this point. That effects the type of case and if you're following this wiki, you haven't bought it yet.

## The Tower
The case is the next purchase I would suggest getting. By now, you'll know if you'll want a liquid cooling system, or if fans will do. Furthermore, now that you have a motherboard, you know how big of a case you'll need (microATX vs ATX). In general, you can't go wrong with a mid-tower. You can fit either a microATX or ATX, it has several drive slots, and plenty of room for additional fans. If you're thinking about liquid cooling, you might want to go full-tower for the additional space, but it might not be necessary for some of the newer all-in-one systems. For a good comparison liquid and air cooling, check out this blog [post](http://blog.nzxt.com/2016/09/liquid-cooling-vs-air-cooling-a-cpu/). Overall, the case is where you can really personalize you PC.

## Power

## DDR RAM

## Graphics

## Storage

## Software