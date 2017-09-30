The following three files are needed to execute one experiment:

1. Setting (*.xsett) - A setting file defining all basic parameters for the simulation except for the ones of the control mechanisms. E.g., the simulation horizon or the way inventory and orders are generated.
2. Control configuration (*.xconf) - A file specifying all parameters for the controlling mechanisms and also which ones are used.
3. Instance (*.xinst) - The actual instance and all physical characteristics of it, like the robots, the stations and the waypoint system.

__OR__

3. Layout (*.xlayo) - A layout description of an instance that is used to generate a physical instance. This layout description includes settings like the number of robots or how many vertical and horizontal aisles will be generated.