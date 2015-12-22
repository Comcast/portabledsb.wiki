ZigBee Adapter Design Notes

# Goals
1. Support for ZigBee Home Automation 1.2. The capability to support additional ZigBee profiles without updating source code. Introspection with the aid of configuration files should be used. Our first release will be targeting support for ZigBee Home Automation, but support for ZigBee Light Link, Telecom, Energy, and other profiles should be possible without source level updates.

2. Portability. We'll be targeting Linux/gcc (TODO: version here), but care should be taken so that the code can either be easily ported or is portable from the start to other platforms.

# AllJoyn Interface
## Clusters
### Methods
### Properties
### Signals
### Property Changes
## Default Values
## Ranges

# Device Identification

# Type Mappings