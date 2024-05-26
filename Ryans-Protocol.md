# What is RyansProtocol

RyansProtocol is the protocol designed to communicate with RyansDB in a normalized way. The protocol itself is based on the HTTP Protocol. ([learn more](https://datatracker.ietf.org/doc/html/rfc2616))

[See in the code](https://github.com/RyanMouraBrocco/RyansDB/tree/main/src/Protocol)

Some questions have been raised about what the protocol should look like:

- [X] Control Version
- [X] A charset config ? yes! always will be utf-8
- [X] A Content-Encoding Such as accepting gzip, compress, etc ? maybe just gzip 
- [X] A Content-Type ? yes! just string
- [X] A custom headers communication ? yes!!!!!

I'm still pondering these questions, but they aren't hindering me from designing the first version of the protocol.

## 1. Request

<p align="center">
  <img src="https://github.com/RyanMouraBrocco/RyansDB/blob/main/docs/imgs/protocol/ryans_protocol_request.png" />
</p>


* **Version:** The protocol version (currently at 1.0.0).
* **CommandType:** The type of the command.
  1. RawQuery
  2. StoredProcedure
* **Headers:** Request headers where we can pass, for example, Content-Encoding.
* **Message:** The actual message, typically containing the SQL query.


## 2. Response
<p align="center">
  <img src="https://github.com/RyanMouraBrocco/RyansDB/blob/main/docs/imgs/protocol/ryans_protocol_response.png" />
</p>
  
* **Version:** The protocol version (currently at 1.0.0).
* **StatusCode:** The status code of the response (Status codes not defined yet).
* **ErrorDescription:** The error description of the status code (when applicable).
* **Headers:** Response headers where we can pass, for example, Content-Encoding.
* **Message:** The response to the query.

## Why aren't you currently using a binary protocol to encapsulate this RyansProtocol?

I haven't implemented it yet because I judged it unnecessary for the current stage. Since we're only transmitting a string (the query) as the message, there wouldn't be a significant improvement from using a binary protocol at this point. 

For me, the biggest advantage of a binary protocol is the ability to transmit smaller representations of integer types using VarInts. This can significantly reduce message length when dealing with integers, booleans, etc. ([learn more about binary encoding](https://protobuf.dev/programming-guides/encoding/))

**However**, this is not a final decision. In the future, I might consider adding binary encoding to improve the transmission of headers, status codes, or even the message itself if it goes beyond just strings.

## State Machines

It's crucial to have well-defined state machines for deserializing protocol formats within a class. This is even more important for ensuring the correctness of the transmitted data. Of course, I could use a regex here to extract this data in a more performant way, but as I said, the idea here in this open-source project is to help develop the skills necessary to create a functional database. Therefore, here are some state machines I created (using deterministic finite automata) to deserialize the information of both the request and response protocol formats.

### 1. Request Protocol

<p align="center">
  <img src="https://github.com/RyanMouraBrocco/RyansDB/blob/main/docs/imgs/protocol/state_machine_request_protocol.png" />
</p>

In implementing the request protocol deserializer, I considered using a state machine as a foundation. To achieve this, I decided to implement the state machine using a design pattern called the [state pattern](https://en.wikipedia.org/wiki/State_pattern). While I'm aware that this pattern can impact performance due to heap memory allocation and increased method calls on the stack compared to a sequential approach, the priority here is to keep the code as simple as possible to align with the educational goal of teaching about databases (and again mostly learn).

The code follows a simple idea. We have a deserializer class responsible for holding the protocol builder (inspired by the [builder pattern](https://en.wikipedia.org/wiki/Builder_pattern)).This class initiates the state machine by calling the StartState. Each state adds values to the protocol builder. When all states execute successfully, the deserializer calls the Build method and returns the deserialized protocol as a [RequestProtocol contract class](https://github.com/RyanMouraBrocco/RyansDB/tree/main/src/Protocol/Contracts/Request).  The diagram below illustrates the flow and its association with the state machine definition.

<p align="center">
  <img src="https://github.com/RyanMouraBrocco/RyansDB/blob/main/docs/imgs/protocol/class_diagram_request_deserializer.png" />
</p>

Check out the code [here](https://github.com/RyanMouraBrocco/RyansDB/tree/main/src/Protocol/Serialization)

### 2. Response Protocol

<p align="center">
  <img src="https://github.com/RyanMouraBrocco/RyansDB/blob/main/docs/imgs/protocol/state_machine_response_protocol.png" />
</p>

The response protocol has been designed but is not yet implemented. It's included here because it will be necessary when creating the RyansDbClient.