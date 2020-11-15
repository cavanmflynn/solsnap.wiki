Welcome to Solana snap wiki!

Solana [snap (plugin)](https://github.com/MetaMask/metamask-snaps-beta/wiki) enables [Solana network](https://solana.com/) inside Metamask and by doing this provides dApps easy integration.

> Wiki covers snap architecture and integration steps, as well as detailed API documentation.

##### Contents  

* [Architecture](#architecture)  
* [Integration](#integration)
* [API Documentation](https://github.com/cavanmflynn/solsnap/wiki/API-Documentation)

## Architecture

Solana Metamask snap is installed using [@solana-tools/solsnap-adapter](https://www.npmjs.com/package/@solana-tools/solsnap-adapter). More details inside [integration steps](#integration).

## Integration

### Prerequisites

- Add [@solana-tools/solsnap-adapter](https://www.npmjs.com/package/@solana-tools/solsnap-adapter) package to your project.

`yarn add @solana-tools/solsnap-adapter`

- [_Optional_] Add [types for the adapter](https://www.npmjs.com/package/@solana-tools/solsnap-types) to your project in case you will interact with snap specific API.

`yarn add @solana-tools/solsnap-types`

---

### Integration steps

1) **Install snap** by calling `enableSolanaSnap` from `@solana-tools/solsnap-adapter` package. 

This will prompt the user to:
 - accept the snap installation
 - accept all snap permissions

This function accepts the configuration object for defining network properties, the same as `configure` method from [Solana Snap API](https://github.com/cavanmflynn/solsnap/wiki/API-Documentation).
After successful installation, it will return `MetamaskSolanaSnap` object ([see Architecture overview for details](#architecture)).

2) **Invoke Solana Snap API**

`MetamaskSolanaSnap` object has an exposed method for obtaining API `getSolanaSnapApi`. For more details about exposed API see [API documentation](https://github.com/cavanmflynn/solsnap/wiki/API-Documentation).
