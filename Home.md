I should try the Wiki; they say it is the first thing people look at; hmm... well, I have never looked at a GitHub Wiki, so I need to secure my qualification (of being a person) quickly.

The MacGyver board is a test setup. I had no previous experience with the AVRs that get programmed over the UPDI interface. It started as an m4809 board, but rumors of the DA's were already at hand. At the time I was mostly trying to understand how an m328pb as manager (multidrop bootload, and other tasks) could interact with an application while the DA rumors turned into reality. I then switched over to a DA part, fixed some errors, and ordered a few boards. There are always errors in the first layout, but I have to step away for a while to see them, or build the board and discover them the painful way.

A manager-application configuration is now the long term goal for this board. The [Gravimetric] board is the idea I am going for.

[Gravimetric]: https://github.com/epccs/Gravimetric/

The MacGyver board will eventually use an AVR128DB32 as the manager and an AVR128DA28 as the application. The manager will be programmed with the IOFF buffer interface like first verified on ^1 (^0 never built), while the multidrop application chips will be programed by commands through the management network. The management network is a half-duplex (out of band) serial that ties all the managers together so they can share there state.

For example, point to point bootload mode, well actually, it will be a point to point UPDI mode, I guess since there is no bootloader. Also, host to multi-point, host to a point, debugger to a point. It should be quite flexible if the manager firmware can be crafted. 

I would look at the [Gravimetric_sch] board for the big overview, but this board [MacGyver_sch] for the UPDI interface details. 

[Gravimetric_sch]: https://github.com/epccs/Gravimetric/blob/master/Hardware/Documents/17341%2CSchematic.pdf
[MacGyver_sch]: https://github.com/epccs/MacGyver/blob/master/Hardware/Documents/19260%2CSchematic.pdf