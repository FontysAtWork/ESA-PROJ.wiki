## Alternative planners
We've looked at different local planners and what algorithms they use for navigation.
As of now we've researched several planners but haven't had the time to test their performance.
 
### DWA local planner
the [dwa planner](http://wiki.ros.org/dwa_local_planner) is a package that specifically implements a dwa algorithm.

### teb_local_planner
When researching these by looking at their documentation, already working projects and
other people’s experiences we quickly realized that the [teb_local_planner](wiki.ros.org/teb_local_planner) would not work for
us because the current version only works with non-holonomic type robots and we use a
robotbase with omni wheels(holonomic).

### eband_local_planner
We tried to implement the [eband_local_planner](wiki.ros.org/eband_local_planner) since this planner tries to minimise
computational requirements which is important considering that we run all of our software on
a laptop connected to the wheel platform. however the current implementation is mostly
tested for non-holonomic drives, while it has support for holonomic type drives this
functionality was developed very early on, hasn’t been tested since and isn’t being actively
developed. This is why we decided against using this planner, this project needs to be able
to stay up-to- date and we’d like to be able to periodically update all the software so that we
can take advantage of new developments which won’t be possible when software isn’t
actively being developed.
