## ­Main Features<br>
    1. Message Log (Local) – Stores all incoming and outgoing messages in a file.
    2. Server Map (Local & Shared) – Stores a map of all possible servers as well as a ping. These are checked for up-time and reliability. The top 3 with the best connection and reliability will be used.
    3. Update Log (Local & Shared) – Stores all variable changes
    4. Contracts (Local & Shared) – A list of all variable contracts, a contract allows a server to update an object in a manager. Contacts last x amount of time. A server with an existing contract has the ability to renew it’s contract before it expires.
    5. Manager + Object (Local and Shared) – A manager is designed to store objects. Objects store information and can be used by workers, and other processes. An object can only be modified by one server at a time. However, it can be access by any server at any time. A contract is required to modify it.
    6. Authentication (Universal) – An authentication key is created and required by default. It can be a key of any length. However the default is a pseudo-random 2048 character string including A-Z,a-z,0-9
    7. Broadcast Log (Local and Shared) – This is a broadcast log of all major events. This is highly prioritized as this needs to be up to date. All contracts, connections, disconnections; will be stored here.

<br><br>
## How connecting would work<br>
For a server to connect to the network, you need to know one of the connection points. Every server is a connection point unless specially disabled. When you connect the server will give you a response with a server map. This map allows you to ping every server in the system and determine which are the best ones to communicate with.

<br><br>
## Notes<br>
Honestly I am considering switching over all authentication to an rsa key based system. All servers would have a private key, and you would require a server connection point and public key to join the network. The public keys would be stored in a main index. Private keys would remain 100% private. These would also be used to encrypt all data being sent between servers. I am not sure how this would work entirely yet and I want to develop the core system. So I will definitely be looking to add this in the future before the software is publicly released.