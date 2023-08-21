# SnapSync

## NAVH 2023 - OH SNAP!

SnapSync leverages IPFS and Piñata to enable the backup and sharing of Metamask Snap states across multiple devices and browsers.

There are two Github repositories required to demonstrate the functionality.

1. The [SnapSync repo](https://github.com/agencyenterprise/navh23-snapsync), which is the underlying snap that handles the connection to IPFS and can be included in other snaps as an npm package.
2. This demo repo, which implements the snap and demonstrates saving and fetching the states from IPFS.

![img](./snapsync-demo-screenshot.png)

### Team

| Name              | Github                                             |
| ----------------- | -------------------------------------------------- |
| Daniel Cruz       | [@ddanielcruz](https://www.github.com/ddanielcruz) |
| Jonathan Bertoldi | [@jayremias](https://www.github.com/jayremias)     |
| Ruan Azevedo      | [@RuanAzevedo](https://www.github.com/ruanazevedo) |
| Steve Caldwell    | [@scald](https://www.github.com/scald)             |

## Getting Started

Clone this repo and run the following to launch the demo:

```shell
yarn install && yarn start
```

Ensure you have installed the underlying SnapSync Snap by following the instructions in the [SnapSync repo](https://github.com/agencyenterprise/navh23-snapsync) first!

1. Open the project in your browser. Default is `localhost:8000`, although if you are still running the SnapSync repo, this may be running on a different port such as 8001.
2. Click "Connect" to install this demo Snap.
3. Open your developer console to view events from the Snap.
4. click "Send" under Persist State to send a test document to IPFS
5. Open this project in another browser that does not share the cache with the current browser.
6. Connect this Snap to Metamask on the second browser.
7. Open the developer console and click "Send" under "Get persisted state" to see your synced state for the Snap.

## Future plans

We’d like to build a hosted platform model for developers to securely manage their apps and IPFS providers. This will enable users to connect their wallet to the DAPP to generate a secure key for interacting with IPFS.

The platform will also support additional IPFS providers in the future, such as Infura and Filebase, giving developers more flexibility in configuring syncing for their Snaps.
