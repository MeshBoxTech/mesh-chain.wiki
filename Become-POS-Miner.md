## 1.How to become a network pos block miner:

* Have enough MESH tokens, currently a pos node needs to deposit 5,000,000MESH;
* Run a mesh network node, refer to [here](https://github.com/MeshBoxTech/mesh-chain/blob/main/README.md) for details;
* Stably run the mesh sidechain smc node on the cloud server, and use the running smc terminal program to sign the wallet address of the deposited MESH token. The calling method is: tribe.bindSign(address), and the parameter is the wallet address of the deposit MESH;
* Call the deposit method in the pos deposit contract (contract address: 0x0000000000000000000000000000000003000), the parameter is the signature data in step 3 (note: the signature data needs to be split into r, s, v fields to pass);
* After the deposit is completed, the user's own smc node running stably on the server will be randomly selected as the block miner node and obtain block miner rewards;

## 2.Suspend block production and redeem deposit MESH:

* When the deposit wallet calls the stop method in the pos deposit contract, the block generation will be suspended. After the suspension, the corresponding server smc node will no longer be selected as the block generation node. The parameter is the smc node wallet address. The user can pass tribe.getMiner() to get the node address;
* After the user suspends block production, they need to wait for 20160 blocks (about 7 days) to call the removePosNode() method in the pos deposit contract to redeem the pledged 5,000,000MESH, and the parameter is the smc node wallet address;
* After the user actively suspends the block generation, the start method can be called to resume the block generation, and the parameter is the wallet address of the smc node;

## 3.User block miner node are blacked:

* After the user node is running unstable or the block with error is blacked by the substitute, the node needs to wait for 2880 blocks (about 24 hours) before the user can resume the block, the method of restoring the block and the method of actively suspending the block. Same;
* During the period of node blackout, the deposited mesh cannot be redeemed;

