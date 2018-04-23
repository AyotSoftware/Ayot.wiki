My home (a converted barn) has electric heating, which is either too hot or too cold, so I very much wanted to add some proper controls. I found the Sonoff widgets and reflashed them with [Sonoff-Tasmota](https://github.com/arendst/Sonoff-Tasmota) so that they were no longer on dependent on the Internet.

Then I needed a controller. I envisaged something in which you can connected high level devices together eg a temperature sensor and radiator controllers to a heating controller, and the devices to a data logger and the UI.  The UI would feature useful high level controls such as multi-state indicator lamps, and you can build up more complex controls from simpler ones.  There would be multiple pages in the controller UI, leading to multiple devices, system setup, graphs etc.

There are systems out there that do this, but they are not straightforward for a typical householder to configure and the emphasis is on control rather than display.

I produced a first, incredibly basic, quick and dirty, solution (it was cold!) and it worked.

I then started thinking about a wallboard for the office, and came to the conclusion that it needed a very similar UI to the embedded controller, except that rather than linking devices etc it was a series of Apps that could contain other apps, etc.  Think of a server monitor app that contains a disk health monitor, disk space monitor, etc. And I thought the two systems could be combined.

And so we come to Ayot.  It starts with the UI, and then the backend is designed to support that.  The UI should be responsive, should run on phones (portrait & landscape) and embedded controllers such as an RPi with a touch screen, and desktop PCs. Admittedly some things - like graphs - will always work better landscape than portrait. There are strong similarities with my [Foxglove](https://github.com/AyotSoftware/Foxglove) project, and that will be used to provide data driven components rather than system controller components.