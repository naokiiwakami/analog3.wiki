# SynthServ Messages

Messages are exchanged in asynchronous manner. Any request comes with a sequence number; The request
initiator should generate a unique number within the connection. The reply message just returns the
sequence number of the corresponding request message.

Binding is for receiving notifications. When value of a component changes, bound client would get notified.
Even a VALUE\_CHANGE\_REQUEST sender won't receive change notification until it binds to the target instance.

| Message Type         | Parameters                                   | Sender    | Description                                             |
| -------------------- | -------------------------------------------- | --------- | ------------------------------------------------------- |
| LIST_MODELS          | sequence:uint32                              | Client    | Request for list of model IDs the server is loading     |
| LIST_MODELS\_RESP    | sequence:uint32 <br /> status:bool <br /> [model\_id:uint32]    | Server    | Response for LIST_MODELS                                |
| GET_MODELS           | sequence:uint32 <br /> [model\_id:uint32]    | Client    | Request for model descriptor for given model IDs.       |
| GET_MODELS\_RESP     | sequence:uint32 <br /> status:bool <br /> [model:SynthNode]     | Server    | Response for GET_MODELS                                 |
| LIST_INSTANCES       | sequence:uint32                              | Client    | Request for list of instance IDs the server is managing |
| LIST_INSTANCES\_RESP | sequence:uint32 <br /> status:bool <br /> [instance_id:uint32]  | Server    | Response for LIST_INSTANCES                             |
| GET_INSTANCES        | sequence:uint32 <br /> [instance\_id:uint32] | Client    | Request for values for given model IDs.                 |
| GET_INSTANCES\_RESP  | sequence:uint32 <br /> status:bool <br /> [model:SynthNode]     | Server    | Response for GET_INSTANCES                              |
| BIND                 | sequence:uint32 <br /> [instance\_id:uint32] | Client    | Client bind request. If instance\_id is empty, the client binds to all available instances. |
| BIND_RESP            | sequence:uint32 <br /> status:bool           | Server    | Response for BIND                                       |
| UNBIND               | sequence:uint32                              | Client    | Client unbind request                                   |
| UNBIND_RESP          | sequence:uint32 <br /> status:bool           | Server    | Response for UNBIND                                     |
| VALUE\_CHANGE\_REQ   | instance\_id:uint32 <br /> component\_number:uint32 <br /> new\_value:uint32 | Client | Value change request  |
| VALUE\_CHANGE\_NOTIF | instance\_id:uint32 <br /> component\_number:uint32 <br /> new\_value:uint32 | Server | Notifies a value change to each bound client |
