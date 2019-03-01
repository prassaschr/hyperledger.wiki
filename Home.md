In order to chat use rocket chat (like slack) from the official documentation site.
 
Two organizations in same network and same channel
Organization #1 has 3 peers
Organization #2 has 3 peers
They are in same channel, they can see each other, they can communicate, they are synchronized.
They have SDK (NodeJS, Java, Pythin, GO)
Run an operation, for example change ownership of an asset.
Create proper transaction, take the certificate from the certificate authority, we embed the proper attributes inside the certificate, we provide the proper arguments in the transaction
The transaction prepared from the SDK and is called transaction proposal (propose transaction to the peers)
Now, this transaction send to one or many peers.
Inside the ledger nothing is changed.
The peer accepts the proposal and simulated with the current version of the ledger.
Th result of that simulation will be a read/write/set and actually contain a particular key that was updated from the simulation and the new version of value. THis is done in every peer you send the transaction.
The peer take the results and cryptographically sign it and send back endorsement responce to the SDK.
That response have the cryptographic material of the peer, of the transaction and the read/write/set value.
The SDK collects all the endorsement responses of the peers and pack them in invocation requests, and sign that package with the key.
This invocation request send it to orderer.
Orderer verify all the cryptographic materials, verify the policy (important because we execute a particular chaincode to a particular channel), verify a lot of other things.
A policy example would be "all the members of the channel must agree on the results and we send the transaction proposal only to one peer, then this policy will not be valid and the orderer will say that NO this is not a valid invocation request because there must be endorsement from all the members of the network"
In that situation the orderer will say that NO, this transaction will not be committed inside the ledger, this will not change the state of the ledger.
This transaction will store it in the blockchain but it will not update the state of the ledger.
This way you can check later what happened by checking the blockchain and check the certificates, the read/write/set and check if there was any security issue.
The orderer a) verifies that the policy that is required for update is there, b) verify the read/write/set from every single endorsement response and they must be the same, c) decides which operation is first (deterministic operation).
If all is ok the orderer sends the data to all peers that is part of the network and say that here is a valid transaction please apply it to the ledger.
In Kafka database you can control the size and time of the queue and this is the way to control the size of the block or the performance.
Why I have to send transaction proposal and receive a responce? Why I have to verify these crypto materials? Why this read/write/set is so complex?
SDK ---> send transaction proposal to ---> Peer/s ---> Simulate the transaction, sends the result of the simulation. The results are cryptographicaly signed it, and inside them are the key of their version with the time of the simulation ---> SDK ---> combined the data from all the peers and ---> orderer that verify the cryptosignatures, verify that read/write/set are the same from all endorsement responses and finally order to the peers to update this read/write/set because the equation is correct and if the keys and versions are ok ---> the peers update/apply the transaction in the new state. ---> update ledger and blockchain.
The orderer does not execute the invocation requests directly (immediately). There is a queue and this queue can be controlled. When orderer hgets enough transactions (2,10,1000,10000) packs them in a block. Cryptographically sign that block and then send it back to the peer.
About the queue you have to config the maximum size of the block and the maximum time. For example "execute transaction every 500 transactions or every second which one comes first". Align that dynamically.

Peers
The peers can talk each other only if they are on same organization. If they are on different organization they can't talk each other.
The peers know who is the allowed orderer for them and their organization name (genesis file).

Apache Kafka

Anchor peers (at the genesis create Genesis block)
Anchor peers are special peers that allow communication between different organizations (anchor peers of the other organization).
Anchor peers must always used to show the strength of hyperledger.

Chaincodes
The chaincodes does not run inside the peers, are completely new containers and is completely isolated with different permissions and the only thing that runs inside is the chaincode itself.
Example: dev-peer1.org2.....-mycc-1.0 says that the chaincode with the name "mycc" and version "1.0" is connected with the "peer1" in "organization 2"

Crypto config
Remove all container from previous video.
Start with who is who with the cryptographic configuration.
In crypto-config.yaml we have orderer and peers.
Never run only one orderer (single point of failure).
The certificate defines the identity of the entities and tells the peer and orderer that you are from a specific organization.
We can also use Fabric CA that can use/create certificate dynamically for our users and not statically like when I know how many users I have in my network.
Orderers can serve more than one organizations.


Configuration file to genesis create Genesis block
First block of the blockchain (genesis)
Contains Public keys of all entities of the network and other settings
The modification is not possible from external parties. Can be modified by a special tool only.
Configtx.yaml
MSP: Member Service Provider: Handle all cryptographic operations
MSPID: short name of the place that holds all crypto material
Anchor peers configuration here.
Don't use SOLO for production environment, only for developing.

Configuration file to genesis create configuration blocks 