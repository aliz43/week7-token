# Week 7 — SPL Tokens & Token Extensions (Devnet)

- **Standard:** Token-2022
- **Wallet:** `B2M6bVA2Ak5XGuvhRsd1BR1FN8SZRcjfzECiFWxgVcMx`
- **Token Name / Symbol:** `TBD` (`TBD`)
- **Mint Address:** `TBD`
- **Create & Metadata Tx:** `TBD`
- **Transfer Tx:** `TBD`
- **Cluster:** Devnet
```[cite: 16]

1. `week7-token` ішіндегі **`README.md`** файлын ашып (оң жақтағы қаламша белгісін басып), осы мәтінді қойып, **Commit changes** басыңыз[cite: 16].
2. Сосын **`token-info.mjs`** файлын қосыңыз (`Add file → Create new file`):

```javascript
import { Connection, PublicKey, clusterApiUrl } from "@solana/web3.js";

const connection = new Connection(clusterApiUrl("devnet"), "confirmed");
const WALLET = new PublicKey("B2M6bVA2Ak5XGuvhRsd1BR1FN8SZRcjfzECiFWxgVcMx");

const balance = await connection.getBalance(WALLET);
console.log("Wallet:", WALLET.toBase58());
console.log("Devnet SOL:", balance / 1e9);
```[cite: 16]
