# SynthServ Messages

## Overview

| Message Type      | Parameters        | Initiator | Description                                         |
| ----------------  | ----------------- | --------- | --------------------------------------------------- |
| LIST_MODELS       |                   | Client    | Request for list of model IDs the server is loading |
| LIST_MODELS\_RESP | [model_id:uint16] | Server    | Response for LIST_MODELS                            |
| GET_MODELS        | [model_id:uint16] | Client    | Request for model descriptor for given model IDs.   |
| GET_MODELS\_RESP  | [model:SynthNode] | Server    | Response for GET_MODELS                             |
| To Be Continued... |                   |           |                                                     |

