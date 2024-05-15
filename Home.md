## What is RyansDB?

This project was designed to be a relational database and handle all connections using its own protocol (The RyansProtocol ([[learn more|Ryans-Protocol]])).

The main goal of this code is to teach (and primarily learn) about how a database operates behind the scenes. The idea here is to be as simple as possible to convey the idea of teaching about databases.

Of course, I would like to add something more unique into the project, and i this database would be a relational database GPU-based

## RyansDB Flow

Everything here is still in the conceptual phase, so many ideas will likely change in the future. However, this outlines the intended functionality of RyansDB when it receives a data access request.

<p align="center">
  <img src="https://github.com/RyanMouraBrocco/RyansDB/blob/main/docs/imgs/ryansdb_flow.png" />
</p>

1. The TCP server will receive the request and establish a TCP communication channel between the client and the server.
2. The client and server will communicate using the request/response method defined in the [[RyansProtocol|Ryans-Protocol]]
3. The server will deserialize the received message into a corresponding class object.
4. The server will validate the request to ensure it's well-formed. If valid, the message is sent to the compiler section for processing. Otherwise, an error response is sent back to the client.
5. The compiler section will analyze the query and generate a data access structure to fetch the requested data.
6. The DataAccess module will determine the optimal way to access the data (create an execution plan) and then fetch it from two files: one storing table metadata and the other containing the actual data.
7. Once retrieved, the data will be sent back to the client.