# Application Protocols

These are the different protocol types that we had to create, and what each one of them entails;

- [Network Database](#network-database)
- [I2NP](#i2np)
- [I2CP](#i2cp)
- [Application Layer](#application-layer)

---

## Network Database

Network database is an I2P implementation of a distributed hash table using Kademlia with a few changes. I2P uses a FloodFill algorithm where routers self-select based on bandwidth and perceived trustworthiness to be special routers to handle most traffic. Given a small network (~10,000 peers), most lookups are O(1). Floodfill routers know most of their neighborhood. Each Router tries to detect bad behavior and can report it to other routers, There are also preventions for Sybil attacks; however, this is an ongoing area of improvement for I2P. For our implementation, we assumed everyone is a flood fill router.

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
      New Peer ->> Bootstrap Peer: Lookup(Key)
      Bootstrap Peer ->> New Peer: Search Reply
   end
      
```

---

## I2NP

---

## I2CP

---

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