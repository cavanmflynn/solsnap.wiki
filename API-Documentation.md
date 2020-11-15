## Solana Snap API

<!--- configure -->
<details>
  <summary>
    <b>configure</b>
  </summary>
  <p></p>

  ```ts
  configure(configuration: Partial<SnapConfig>): Promise<void>;
  ```

  Configures snap for the specific network. It is possible to send custom configuration or select one from a set of predefined configurations by defining specific `network`.

  There are two predefined configurations for _testnet_ `"t"` and for _mainnet_ `"s"`. If selecting a predefined configuration only `network` property is required.

  ```ts
  export interface SnapConfig {
    derivationPath: string;
    network: SolanaNetwork;
    rpc: {
      token: string;
      url: string;
    };
    unit?: UnitConfiguration;
  }
  ```

 It is also possible to choose a predefined configuration and only change some specific properties. In the example `SnapConfig` below we selected predefined configuration for _testnet_ network and only changed TOKEN and URL for the RPC endpoint, all other properties will be the same as in predefined configuration for _testnet_ network.

  ```ts
  {
    network: "t",
    rpc: {
      token: "test.rpc.token",
      url: "test.rpc.url",
    }
  }
  ```

</details>

---

<!--- getAddress -->
<details>
  <summary>
    <b>getAddress</b>
  </summary>
  <p></p>

  ```ts
  getAddress(): Promise<string>
  ```

  Returns address for the generated account.

</details>

---

<!--- getBalance -->
<details>
  <summary>
    <b>getBalance</b>
  </summary>
  <p></p>

  ```ts
  getBalance(): Promise<string>
  ```

  Return balance for the generated account.

</details>

---

<!--- getRecentBlockhash -->
<details>
  <summary>
    <b>getRecentBlockhash</b>
  </summary>
  <p></p>

  ```ts
  getRecentBlockhash(): Promise<string>
  ```

  Fetch a recent blockhash from the cluster.

</details>

---

<!--- exportPrivateKey -->
<details>
  <summary>
    <b>exportPrivateKey</b>
  </summary>
  <p></p>

  ```ts
  exportPrivateKey(): Promise<string>
  ```

  Return private key for the generated account.

  _This method will invoke Metamask prompt to confirm action_

</details>

---

### Transactions

Sending a transaction is two-step process. First, sign a transaction using the `signTransaction` method and then send the signed transaction using `sendTransaction` method.

<!--- signTransaction -->
<details>
  <summary>
    <b>signTransaction</b>
  </summary>
  <p></p>

  ```ts
  signTransaction(transaction: string): Promise<string>
  ```

  Returns the base64 encoded signed transaction.

</details>

---

<!--- sendTransaction -->
<details>
  <summary>
    <b>sendTransaction</b>
  </summary>
  <p></p>

  ```ts
  sendTransaction(signedTransaction: string): Promise<TransactionStatus>
  ```

</details>

---

<!--- getTransactions -->
<details>
  <summary>
    <b>getTransactions</b>
  </summary>
  <p></p>

  ```ts
  getTransactions(): Promise<TransactionStatus[]>
  ```
  
  Returns all transactions saved inside the snap state (_all transactions sent through Solana snap_) as `TransactionStatus`. 

  ```ts
  interface TransactionStatus {
    signature: string;
    transaction: Transaction;
  }
  ```

</details>

---

## Solana snap API usage examples

#### Send transaction

```ts
// snap is already installed
const api = await snap.getSolanaSnapApi();

const toAddress = "9grmKMwTiZwUHSExjtbFzHLPTdWoXgcg1bZkhvwTrTww"
const amountSol = "1"

const recentBlockhash = await api.getRecentBlockhash();
const fromPubkey = new PublicKey(await api.getAddress());
const transaction = new Transaction({ recentBlockhash }).add(
  SystemProgram.transfer({
    fromPubkey,
    toPubkey: new PublicKey(recipient),
    lamports: new BigNumber(amount).times(LAMPORTS_PER_SOL).toNumber(),
  }),
);
transaction.setSigners(fromPubkey);
const signedTransaction = await api.signTransaction(
  transaction.serialize({ requireAllSignatures: false, verifySignatures: false }).toString('base64'),
);

const txResult = await api.sendTransaction(signedTransaction);

console.log(`Transaction sent with signature: ${txResult.signature}`);
```
