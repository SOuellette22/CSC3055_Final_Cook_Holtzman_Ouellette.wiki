# C.H.A.T. Application

- Confidential
- Hosting
- Audio-relay-and-packet-tunneling-through-lightweight-darknet-inspired-peer-networks-utilizing-I2P-routing-primitives
- Transmission

## C.H.A.T Application (pirate translation)
- Cipherin’
- Hashin’!
- Arrr, our audacious audio packets chart a covert course ‘cross the min-i2p seas, hoppin’ from node to node through onion-layered tunnels and fresh ephemeral keys, so no landlubber can trace the wake nor name the crew!”
- Tunnellin’!

## Overview

This is our Final Project for our Network Security class, where made an audio streaming service that uses what we are calling mini-I2P. Mini-I2P is an anonymity network or "Dark net"(for the normies) inspired by I2P(Invisible Internet Project). We use a Peer-To-Peer overlay network to facilitate anonymous and confidential communication between peers. We used JSON instead of binary and do not include all of the rich features in I2P, we do try to stay true to much of the I2P spec. 

For our audio streaming service, we are using the built-in Java AudioSystem object to play music for the user. This means that we can only allow the playing of .wav files to be uploaded and played from our server. However, our server is completely public to all the users who have access. So once you set up an account with the server and verify, you can see and listen to any song that is in the database.

## Different Aspects of the Project

- [Protocols](/SOuellette22/CSC3055_Final_Cook_Holtzman_Ouellette/wiki/Protocols)
- [Messages](/SOuellette22/CSC3055_Final_Cook_Holtzman_Ouellette/wiki/Messages)
- [Usage](/SOuellette22/CSC3055_Final_Cook_Holtzman_Ouellette/wiki/Usage)

# The Team - Srandom 
## Contributors

- Sean Ouellette:
  - [GitHub Page](/SOuellette22)
  - Application layer and audio streaming service
  - Audio streaming across mini2p network 
  - Lead radio host

- Seth Holtzman:
  - [GitHub Page](/SethMC26)
  - Network and transport layer: I2NP, I2CP, RouterServiceThread and ClientServiceThread
  - Network Database: Distributed Hash Table with Sybil attack mitigation 
  - Lead bug hunter and Wireshark Whisperer
- Sam Cook:
  - [GitHub Page](/scook5570)
  - Network Layer: I2NP, Tunnel Build, Tunnel Reply and Tunnel Data
  - Providing anonymity and confidentiality with tunnel building and tunnel messages 
  - Lead Cryptographic researcher and resident encryption wizard