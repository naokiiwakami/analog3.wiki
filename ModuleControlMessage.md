# Module Management Message
## Overview
Module Management Messages are sent using extended data frames.

Module management messages have two categories: broadcast and direct. Each category has different set of operations.

## Identifiers
The first 11 MSB of the address must be recessive (1) followed by 1-bit message category indicator whose values are broadcast (recessive:1) and direct (dominant:0). The next one bit is continuous frame flag. The rest 16-bit is component identifier.

```
// module management message data frame
struct mmm_data_id {
    int11 padding = 0x7ff;
    int1 category; // 1: broadcast, 0: direct
    int1 continuous; // 1: continue, 0: last frame
    int16 component_id;
};

C: category
c: continuous

|      padding = 0x7ff           |C |c |      component_id                             |
| 0| 1| 2| 3| 4| 5| 6| 7| 8| 9|10|11|12|13|14|15|16|17|18|19|20|21|22|23|24|25|26|27|28|
```

Sending a remote frame to a module management message ID requests broadcasting some data of the specified component.

```
struct mmm_remote_id {
    int11 padding = 0x7ff;    
    int2 request_type; // 0: the primary value of the component
                       // 1: full description of the component without sub-component IDs
                       // 2: full description of the component with sub-component IDs
                       // 3: list of listening signal IDs
    int16 component_id;
};

|      padding = 0x7ff           |type |      component_id                             |
| 0| 1| 2| 3| 4| 5| 6| 7| 8| 9|10|11|12|13|14|15|16|17|18|19|20|21|22|23|24|25|26|27|28|
```

## Message Descriptions
### Broadcast Message

```
data[0]   : command
data[1:n] : (variable length, n < 8) arguments

commands:
0x00 <number> : the primary value
0x01 <stream> : full description
0x02          : call for component manager ID
0x03 <short>  : answer component manager ID
0x04          : call for ID of performance signal generator
0x05 <short>  : answer performance signal generator ID
```

### Direct Message
```
data[0]     : command
data[1:3]   : target component address (2byte)
data[3:3+n] : (variable length, n &lt; 5) arguments
 
comm  arguments                          mnemonic
-------------------------------------------------------------------------------
0x00  value:number                       set value
0x01  signalID:int16[,gain:int16]        start listening to a signal
0x02  signalID:int16                     stop listening to a signal
0x03  unionID:int16[,gain:int16]         link to a union
0x04  unionID:int16                      unlink from a union
0x05  unionID:int16,description:stream   create a union (only for the manager)
0x06  unionID:int16                      delete a union (only for the manager)
```
 