# Custom Built Computers
The RNA-seq work completed in this repository were completed on a home built computer. While I used several guidelines to construct the Linux computer, I had several hiccups that I think could have been avoided with a better guide. As such, I have put together a simply guide to building a computer specifically for bioinformatics.

## The CPU
The processor, or central processing unit (CPU), is the brains of the computer and initially the most important part from my point-of-view. More importantly, starting with this component really sets the stage for the whole computer. What does that even mean? If you've read a few aligner commands, you'll see they often use optional thread parameters. This means you can parallel process a set of commands, which is key for timely completion. For example, BWA alignment often uses a thread number of 30, and TopHat2 often uses a thread number of 16 (-p 16, --threads 16). Imagine running those same commands with one or four threads. Honestly, that's just time I don't have to throw away. As such, I recommend a small built computer with a minimal of 8-cores, which significantly limits your options for CPU choices.

### AMD vs Intel
If you're just getting into this side of the computer sphere, you might not have even heard of AMD processors. That's simply because Intel has a large part of the market for processors including server processors. That's both good and bad for checkbooks. AMD is just as good, cheaper, but with limited options; however, there are several 8-core (even DDR4 compatible) CPUs to choice from.

### Key Parameters
+ Operating Frequency: Clock rate determines the speed of the processor ([More info](https://en.wikipedia.org/wiki/Clock_rate))
+ L2/L3 Cache: CPU memory that can be used by microprocessors faster than RAM memory ([More info](https://en.wikipedia.org/wiki/Cache_memory))
+ Thermal Design Power: How hot is this chip going to get, ([More info](https://en.wikipedia.org/wiki/Thermal_design_power))

## DDR3 RAM

## The Tower

## Power

## Graphics

## Storage

## Software