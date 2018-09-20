Kovan setup (Parity)

---

Kovan chain only works with parity.

- Add parity tap:
  `brew tap paritytech/paritytech`

- Install parity with
  `brew install parity`

- Sync with kovan chain
  `parity --chain=kovan`

- You will need to move the geth keystore file, or export the metamask keystore file and move to:

`~/Library/Application Support/io.parity.ethereum/keys/kovan`

It will look like:
`UTC--2018-07-19T22-21-46.544691752Z--3d70f5f9b66311bbbd497471d9a69f476ea1d70b`

- Then restart syncing on kovan, and unlock the account

`parity --chain kovan --fast-unlock --unlock "0x3d70f5f9b66311bbbd497471d9a69f476ea1d70b" --password ../password.txt`