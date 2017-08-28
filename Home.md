Welcome to the docker-arcgis-enterprise wiki!

I need to create a roadmap here and let people know what's going on!

## #Goal #1: Make ESRI parts work. This means everything else at this point can be a big hack.
Until I can get the ESRI components to run inside Docker and to have the components talk to
each other, there is no point in polishing the hood ornament.

## Big problem #1: Components are not restartable!
Each time I start a component, it has to be re-initialized. I persist files using Docker volumes, 
but the components are hell-bent on fighting with me on this. Currently I have to DELETE all the files
to make things work! Otherwise components whine about finding the files and refuse to start, let alone
use them.

## Big problem #2: Names
Components want to talk to each other using hostnames, and I don't have a good way to get around this right now.
So at the moment I have to have each component named in its command line (for example, portal is called "portal.arcgis.net" and I have to run my own DNS server that can deliver IP addresses based on the names.

That's 3 big problems, I think that's enough for now.





