## 1.How to become a pom node:
* You need to have a MeshBox device;
* Download the MeshBox APP and connect and bind to activate your own MeshBox device;

## 2.Join the network:
* When the user activates their MeshBox device, the device information and the wallet address in the device are sent to the MeshBox server: The server administrator will call the AddMeshBox() method in the pom contract (contract address: 0x00000000000000000000000000000000004000) to add the devices that meet the requirements to the In mesh network;
* The MeshBox device wallet that joins the network needs to have a certain amount of smt for the gas when the pom challenge sends the transaction (note: the user needs to regularly check the smt balance of the wallet in the device to avoid the network transaction cannot be completed due to insufficient balance);

## 3.pom challenge:
* The MeshBox device calls the getTarget() method in the pom contract every 120 blocks (about 1 hour) to obtain the target node of this challenge from the network (Note: After the user calls the getTarget() method, they need to monitor the GetTarget() method. address indexed challenger, address target) event to get the target node obtained this time);
* After obtaining the target node, send the signed data to the target node through the libp2p network;
* After the target node receives the challenger's signature data, it broadcasts its own signature challenge information to nearby witness nodes through the mesh network;
* After the witness node near the target node receives the broadcast signature data, it sends the data of its own signature target node back to the challenger node through the libp2p network;
* The challenger node monitors the signature data sent to itself by multiple witness nodes on the mobile phone, and ensures that it is within 20 blocks (about 10 minutes, in order to avoid network congestion, there should be enough time for the transaction to be packaged into the area) block) call the sendPOMReceipt method in the pom contract with valid multiple witness signature list data, the parameters are the target node address and the signature array list (note: the signature data needs to be divided into R, S, V arrays);

## 4.pom reward:
The last block of each epoch (note: every epoch contains 21 blocks) will allocate MESH rewards to valid pom challenge nodes. For the specific reward rules, please refer to [here]();