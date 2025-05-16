In order for the user application to be able to define Application Requirements (aka functional requirements), that allow the user defining its preference in terms of orchestration of the resources where the function will be offloaded.

In an example User application they are set in the following way:
[example code](https://github.com/SovereignEdgeEU-COGNIT/device-runtime-py/blob/main/examples/minimal_offload_sync.py#L47)

Which should match with the data model defined for that data structure: [data model](https://github.com/SovereignEdgeEU-COGNIT/device-runtime-py/blob/main/cognit/models/_cognit_frontend_client.py#L6)

Being the meaning of each field:

**FLAVOUR**:<br />
String describing the flavour of the Runtime. This needs to be preset in the COGNIT instance the user is willing to use, defines the VM where the function will be offloaded, in terms of computing resources and software dependencies.<br />
**MAX_LATENCY**: _[Optional, Integer data type]_ <br />
Maximum latency in milliseconds, if this is set the latency measurement will start in the background between the Device and the COGNIT's Edge Clusters.<br />
**MAX_FUNCTION_EXECUTION_TIME**: _[Optional, Float data type]_ <br />
Max execution time allowed for the function.<br />
**MIN_ENERGY_RENEWABLE_USAGE**: _[Optional, Integer data type]_ <br /> 
Minimum energy renewable percentage to be used when executing the function.<br />
**GEOLOCATION**: _[Optional, becomes mandatory if MAX_LATENCY is set]_ <br />
This allows letting COGNIT know the initial geolocation of the device.<br />


## Other considerations (TODO)
- Add the possibility to set Hard and Soft policies for AppRequirements.
- Consider Priority of AppRequirements as an Option for the User.