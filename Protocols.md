# Protocols
Being a true peer to peer network and trying to follow the core of I2P spec we have multiple different protocols for Network, Transport and application layers. I2NP is our network layer protocol for router to router communication, I2CP is a psuedo-transport protocol(not a true "transport" protocol) for Client to Router communication, and the application layer has all the protocols for the audio streaming service. The goal of this is to separate the responsibilities of each layer. 

- [Network Database](#network-database)
- [I2NP](#i2np)
- [I2CP](#i2cp)
- [Application Layer](#application-layer)

## Router
When the router starts up it creates three thread, one RouterServiceThread(RST) to handle I2NP Router-To-Router communication, one temporary thread to run the [bootstrap algorithm](#Bootstraping) that router and a Client Service Thread(CST) to handle Router-To-Client applications. The RST and CST have a map of shared message queues to pass messages between each other. This maps "binds" client destinations to inbound tunnel ids, the messages sent over those tunnels are added to the queue and served to the client. 

```mermaid
stateDiagram-v2
    state fork_state <<fork>>
    Router --> fork_state
    fork_state --> Bootstrap
    fork_state --> CST
    fork_state --> RST
    CST --> RST
    RST --> CST
    Client --> CST
    CST --> Client
  ```

## Network Database

Network database is an I2P implementation of a distributed hash table using Kademlia with a few changes. I2P uses a FloodFill algorithm where routers self-select based on bandwidth and perceived trustworthiness to be special routers to handle most traffic. Given a small network (~10,000 peers), most lookups are O(1). Floodfill routers know most of their neighborhood. Each Router tries to detect bad behavior and can report it to other routers, There are also preventions for Sybil attacks; however, this is an ongoing area of improvement for I2P. For our implementation, we assumed everyone is a flood fill router.

## I2NP

### Bootstraping
   - Observe at the end of bootstrap bootstrap peer knows about new peer and new peer knows about bootstrap router. The bootstrap peer must publish a host and port it is listening for UDP packets so the new peer can send the first Store message.
```mermaid
sequenceDiagram
   New Peer ->> Bootstrap Peer: Store(New Peer)
   note over New Peer: Wait (1 Second)
   New Peer ->> Bootstrap Peer: Lookup(key: New Peer, from: New Peer)
   Bootstrap Peer ->> New Peer: Store(Bootstrap peer)
   note over New Peer: Wait (1 Second)
   opt Learn about other routers
      New Peer ->> Bootstrap Peer: Lookup(Null Key)
      Bootstrap Peer ->> New Peer: Search Reply
   end
      
```

### Database Store
   - This is simplified
```mermaid
sequenceDiagram
  participant Alice's In-Tunnel
  Alice ->> Bob: DatabaseStore
  opt replyFlag > 0
    Alice's In-Tunnel ->> Alice: DeliverStatus
  end
```
   - This is the full thing
```mermaid
sequenceDiagram
  participant Alice's In-Tunnel
  alt Router to Router
    Alice ->> Bob: Store
  else From - Tunnel
    Bob's In-Tunnel ->> Bob: Store
  end
  opt replyFlag > 0
    note over Bob: Bob runs FindPeerForReply if needed
    Bob ->> Alice's In-Tunnel: DeliverStatus
    Alice's In-Tunnel ->> Alice: DeliverStatus
  end
```

### Database Lookup
```mermaid
sequenceDiagram
  participant Alice's In-Tunnel
  Alice ->> Bob: Database Lookup
  opt replyFlag == 0
    alt Record found
      Bob ->> Alice: Database Store
    else No record
      Bob ->> Alice: Database Search Reply
    end
  end
  opt replyFlag == 1
    alt Record found
      Alice's In-Tunnel ->> Alice: Database Store
    else No record
      Alice's In-Tunnel ->> Alice: Database Search Reply
    end
  end
```

### Database Search Reply
```mermaid
sequenceDiagram
  participant Alice
  participant Bob's In-Tunnel
  participant Bob
  participant Peer's In-Tunnel
  participant Peer

  alt Direct from Router
    Alice ->> Bob: Search Reply
  else From Inbound Tunnel
    Bob's In-Tunnel ->> Bob: Search Reply
  end

  loop Go through peers
    note over Bob: bob runs FindPeerForReply if needed
    alt If RouterInfo - Direct
      Bob ->> Peer: Lookup
    else If LeaseSet - Tunnel
      Bob ->> Peer's In-Tunnel: Lookup
      Peer's In-Tunnel ->> Peer: Lookup
    end
  end
  alt Found record
    Peer ->> Bob: Store
  else Not found
    Peer ->> Bob: Search Reply
  end

  alt Found Record
    Bob's In-Tunnel ->> Bob: Store
  else Not Found
    Bob's In-Tunnel ->> Bob: Search Reply
  end
```

### Find Peer for Response
   - Since we send hashes, not actual records it's possible we won't know where to send a reply
```mermaid
sequenceDiagram
  participant Alice's In-Tunnel
  participant Alice
  participant Peer's In-Tunnel
  participant Peer

  note over Alice: Get K closest peers
  loop Loop over K closest peers
    alt If Router Info direct peer
      Alice ->> Peer: Lookup
    else If Lease Set use tunnel
      Alice ->> Peer's In-Tunnel: Lookup
      Peer's In-Tunnel ->> Peer: Lookup
    end
  end
  note over Alice: Wait some time
  alt Record found
    Peer ->> Alice: Store
  else Record not found
    Peer ->> Alice: Search Reply
  end

  alt Record found
    Alice's In-Tunnel ->> Alice: Store
  else Record not found
    Alice's In-Tunnel ->> Alice: Search Reply
  end
  note over Alice: Check Network DB
```
### Tunnel Build Messages
```mermaid
sequenceDiagram
    participant OB as Outbound Gateway (Sender)
    participant H1 as Hop 1 (Participant)
    participant H2 as Hop 2 (Endpoint)
    participant H3 as Hop 3 (Inbound Gateway)

    OB->>H1: Tunnel Build Message (Record for H1 and H2)
    Note right of H1: Decrypts its record<br>Replaces record with dummy data and flag<br>Finds next hop (H2)

    H1->>H2: Forwarded Tunnel Build Message<br>(Encrypted Records for H2)
    Note right of H2: Decrypts its record<br>Replaces record with dummy data and flag<br>Finds next hop (H3)

    H2->>H3: Forwarded Tunnel Build Message
    Note right of H3: This is the indound gateway<br>Data is forwarded along the hops

    H3-->>OB: Some inbound tunnel previously created.<br>If creation message is for inbound, direct send

    Note over OB: Outbound Gateway receives<br>reply and marks tunnel as ready

```
### Tunnel Data Message
The core transmission protocol...
```mermaid
sequenceDiagram
    participant C as Client
    participant GW as Tunnel Gateway (OBGW)
    participant H1 as Tunnel Hop 1 (Participant)
    participant H2 as Tunnel Hop 2 (Participant)
    participant EP as Outbound Endpoint
    participant IG as Inbound Gateway

    C->>GW: I2NP Message (e.g. GarlicMessage)

    Note right of C: ElGamal-encrypt payload
    Note right of GW: AES-encrypt full message for each hop<br>with their AES keys

    GW->>H1: AES Layer 3 (Encrypted Tunnel Data Message)
    Note right of H1: Decrypts AES layer with its key<br>Finds next hop (H2)

    H1->>H2: AES Layer 2 (Still Encrypted Tunnel Data)
    Note right of H2: Decrypts AES layer with its key<br>Finds next hop (EP)

    H2->>EP: AES Layer 1 (Almost decrypted)
    Note right of EP: Decrypts AES layer<br>Now has ElGamal-encrypted I2NP payload<br>reads next hop instructions

    EP->>IG: Forwards the message to inbound gateway of destination

    Note left of IG: Inbound gateway repeats this process<br>its endpoint forward to destination client<br> who decrypts payload
```
---

## I2CP

---
### Create Session
   - Establish a session between a Client and Router
```mermaid
sequenceDiagram
  Client ->> Router: Create Session
  Router ->> Client: Session Status

  alt Status == ACCEPTED
    Router ->> Client: Request Lease Set
    Client ->> Router: Create Lease Set
  end
```

### Reliable Client Send
   - Client sending a message to a destination reliably with best effort
```mermaid
sequenceDiagram
  Client ->> Router: Send Message
  Router ->> Client: Message Status(Accepted)

  alt Message Delivered
    Router ->> Client: Message Status(Success)
  else Message Failed
    Router ->> Client: Message Status(Best Effort Failure)
  end
```

### Unreliable Client Send
```mermaid
sequenceDiagram
  Client ->> Router: Send Message
```

### Receive Message
```mermaid
sequenceDiagram
  participant Client
  Router ->> Client: Payload Message
```

### Destroy Session
   - Terminate session ... with extreme prejudice
```mermaid
sequenceDiagram
  opt Client Destroyed
    Client ->> Router: Destroy Session
  end 
  opt Router Destroyed
    Router ->> Client: Session Status(Destroyed)
  end
```

## Application Layer

This is where the client can interact with the server through the mini-I2P network layer. The client will be able to add songs to the database, play songs from the database, and list all the songs in the database. The client will also have to create a user account with the database and set up opt authentication.

### Create User 
- Adding a user to the users database and setting up the authentication process
```mermaid
sequenceDiagram

  Client ->> I2P Network: Request(User Name?)
  I2P Network ->> Server: Request(User Name?)

  alt Added User Successfully
    Server ->> I2P Network: Response(True, Otp Base32 Secert)
    I2P Network ->> Client: Response(True, Otp Base32 Secert)
  else Didn't Add User Successfully
    Server ->> I2P Network: Response(False)
    I2P Network ->> Client: Response(False)
  end
```

### Authentication 
- Authenticating the user to the server.

```mermaid
sequenceDiagram

  Client ->> I2P Network: Request(username, password, OPT code)
  I2P Network ->> Server: Request(username, password, OPT code)

  alt Authenticated Successfully
    Server ->> I2P Network: Response(True)
    I2P Network ->> Client: Response(True)
  else Not Authenticated Successfully
    Server ->> I2P Network: Response(False)
    I2P Network ->> Client: Response(False)
  end 
```

### Adding Songs
- This is how clients will add songs to the server's database

```mermaid
sequenceDiagram
  note over Client: Authentication Protocol <br/> Done First

  Client ->> I2P Network: Request(songname)
  I2P Network ->> Server: Request(songname)

  alt Song Exists
    Server ->> I2P Network: Response(True)
    I2P Network ->> Client: Response(True)

    note over Client: Read wav file and chunk <br/> it into many byte[]

    loop Till not more byte[] Chunks
      Client ->> I2P Network: ByteMessage(byte[])
      I2P Network ->> Server: ByteMessage(byte[])
    end 

    note over Server: Read byte[] and save <br/> song byte[] so a <br/> file in the database

  else Song Doesn't Exist
    Server ->> I2P Network: Response(False)
    I2P Network ->> Client: Response(False)
  end 
```

### Playing Songs
- This is how the client will play songs from the server's database

```mermaid
sequenceDiagram
  note over Client: Authentication Protocol <br/> Done First

  Client ->> I2P Network: Request(songname)
  I2P Network ->> Server: Request(songname)

  alt Song Exists
    Server ->> I2P Network: Response(True)
    I2P Network ->> Client: Response(True)

    note over Server: Read saved file and chunk <br/> it into many byte[]

    loop Till not more byte[] Chunks
      Server ->> I2P Network: ByteMessage(byte[])
      I2P Network ->> Client: ByteMessage(byte[])
    end 

    note over Client: Read byte[] and play <br/> song with Java's <br/> built in Audio System

  else Song Doesn't Exist
    Server ->> I2P Network: Response(False)
    I2P Network ->> Client: Response(False)
  end 
```

### Listing Songs 
- This is how the client will list all the songs in the database

```mermaid
sequenceDiagram
  note over Client: Authentication Protocol <br/> Done First

  Client ->> I2P Network: Request(list)
  I2P Network ->> Server: Request(list)

  Server ->> I2P Network: Response(songlist)
  I2P Network ->> Client: Response(songlist)
```