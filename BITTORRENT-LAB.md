#  1. Download the BitTorrent software from the given link https://www.bittorrent.com/

![IP BT DOWNLD](https://github.com/aakashraajkumar/BITTORRENT/assets/73184652/162f110d-796c-4a25-addd-11490e7bda13)

# 2.Then download any one Torrent file and then save it on your device. 

![IP BT Q@](https://github.com/aakashraajkumar/BITTORRENT/assets/73184652/5e1ca22b-2d31-42f2-8cb5-e26d5f65447b)

# 3.Open Wireshark in the background by choosing the appropriate interface

![IP wireshrk](https://github.com/aakashraajkumar/BITTORRENT/assets/73184652/34b2e019-60ff-4f06-aa68-0834ef2067ce)

 4. Then open your torrent file and start the download at least 20%. Stop the capture and
 document the answers to the following questions:

![IP 4](https://github.com/aakashraajkumar/BITTORRENT/assets/73184652/5cb4877f-c7d0-40d1-a318-06f472936fee)

 We can see that we have downloaded about 50% of the file. Give a detailed study about the working of BitTorrent in your downloading scenario. BirTorrent - is a peer-to-peer (P2P) file sharing protocol which allows users to download a piece  of a large file and seed it(allow other users to download).

#  Working of BitTorrent
 The user's BitTorrent client contacts the tracker server and registers itself as a peer wanting to
 download/upload the file.
 The tracker server responds with a list of peers and seeds who are currently sharing the file or
 downloading it.
 The downloading peer selects a few peers from the list and establishes connections with them.
 The downloading peer requests specific pieces of the file from the connected peers.
 Peers respond by sending the requested pieces to the downloading peer.
 While downloading, the peer also starts uploading the pieces it has to other peers.
 Working of BitTorrent.
 The user's BitTorrent client contacts the tracker server and registers itself as a peer wanting to
 download/upload the file.

 ## Protocol Level Analysis.
 Protocol Level Analysis.
 Handshake: Initiating communication, peers exchange handshake messages containing protocol
 identifiers, info_hash, and peer_id. Keep-Alive: Empty message sent to maintain the connection.
 Choke/Unchoke: Used for flow control. Peers can stop sending or resume sending to 
specific peers.
 Interested/Not Interested: Indicate whether a peer is interested in the pieces another  peer has.
 Have: Sent when a peer has downloaded a specific piece.
 Bitfield: Indicates which pieces a peer has.
 Request: Sent to request a specific piece from another peer.
 Piece: Contains a piece of the file requested by another peer.
 Cancel: Sent to cancel a request previously made.
 Port: Sent by a peer to inform about its listening port for incoming connections

4.TRACKER STATUS
![IP TRACKER STATUS](https://github.com/aakashraajkumar/BITTORRENT/assets/73184652/dca920f4-1fc6-466f-b78f-eddecd056f35)

DHT STATUS

![IP BT trackers](https://github.com/aakashraajkumar/BITTORRENT/assets/73184652/6a017691-bc13-42e5-9252-be69433dfc74)

Identify other peers involved in the communication.
![IP PEERS](https://github.com/aakashraajkumar/BITTORRENT/assets/73184652/73f5f37c-1a12-44c3-8145-d4eb8565691c)


![IP wrk](https://github.com/aakashraajkumar/BITTORRENT/assets/73184652/807dc841-0317-468d-b6a0-d0f80d6a5f56)

![ip wrk2](https://github.com/aakashraajkumar/BITTORRENT/assets/73184652/492230a1-ec2f-4f85-bdf5-98f21bbdd8ed)

In the HTTP filter, we can filter out 200-OK responses and see the data of the website

![udp](https://github.com/aakashraajkumar/BITTORRENT/assets/73184652/4b8eabb4-e8ba-4be6-a347-92365dd58b2e)


 5. Try to export the 20% of data you have captured as traffic in Wireshark while downloading
 files in Torrent.
 ANS - To export - We can use the filter "bittorrent" and select all packets and export the selected
 packets
![IP Q5](https://github.com/aakashraajkumar/BITTORRENT/assets/73184652/49668545-1d71-4f3d-ad8e-d3eb6b7bd3fe)

Downloading - Downloading involves more varied requests for different pieces of the file.
Seeding - Seeders mainly upload pieces of the file to other peers, and the uploading traffic is
 usually more consistent



