### Ropsten Setup (Geth)

---

- Install geth with
  `brew install geth`

- Sync with Ropsten testnet using:
  `geth --rpc --rpcapi="personal,eth,network,net,web3" --testnet`

This will take over 2 hours to fully sync. Wait until you no longer see `Imported new state entries` in geth output. You have to sync the node from where you left off each time you want to deploy for each network.

- Import your Ropsten account

`geth --datadir ~/Library/Ethereum/testnet account import ./keys/ropsten`

It will ask you for a password to protect the imported keyfile. You only have to do this once.

- Restart ropsten with option to unlock account. Your password is required.

`geth --rpc --rpcapi="personal,eth,network,net,web3" --datadir ~/Library/Ethereum/testnet --unlock 0x3d70f5f9b66311bbbd497471d9a69f476ea1d70b --testnet`