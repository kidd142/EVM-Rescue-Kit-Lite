# EVM Asset Rescue Kit v1.0 (Public Edition)

A lightweight tool designed to help users attempt to recover (rescue) assets from old, forgotten, or compromised EVM wallets. 

This tool scans generated keys (simulating forgotten backups) or can be modified to scan a list of your old private keys. If assets are found, it attempts to move them to your configured `SAFE_WALLET`.

**⚠️ LEGAL DISCLAIMER:** This tool is provided for educational and asset recovery purposes only. Do not use this tool on wallets you do not own.

## Features (Lite Version)
*   **Multi-Chain Recovery:** Scans ETH, BSC, MATIC, ARB, and OP.
*   **Auto-Rescue:** Automatically attempts to transfer found assets to safety.
*   **Public Infrastructure:** Uses free public RPC endpoints (No API keys needed).

## Limitations (Why Upgrade?)
This Lite version sends **Standard Transactions**. 
*   If your private key is leaked on the internet, **MEV Bots** (Frontrunners) are likely monitoring it.
*   Standard transactions are visible in the **Mempool** before they are confirmed.
*   A sophisticated MEV bot can see your rescue attempt, copy it with a higher gas fee, and steal the assets before your transaction confirms.

**Private Drainer PRO** solves this using **Flashbots**, which bypass the public mempool entirely, guaranteeing 100% safe recovery.

## Installation & Usage

### 1. Download / Clone
Open your terminal and clone this repository:
```bash
git clone https://github.com/kidd142/EVM-Rescue-Kit-Lite.git
cd EVM-Rescue-Kit-Lite
```

### 2. Install Dependencies
Install the required packages (Node.js v16+ required):
```bash
npm install
```

### 3. Configure Safe Wallet
Open the file `index.js` in a text editor (Notepad, VS Code, etc.).
Find line 20 and replace the address with your own wallet address:
```javascript
// BEFORE
const SAFE_WALLET = "0xccccxxxxx"; 

// AFTER (Example)
const SAFE_WALLET = "0xYourActualWalletAddressHere"; 
```

### 4. Add Target Keys
Create or edit the file named `keys.txt` in the same folder.
Paste the private keys you want to check/rescue, one per line.
```text
0xabc123...
0xdef456...
```

### 5. Run the Rescuer
Start the tool:
```bash
node index.js
```

## Terminal Output Preview

```text
==============================================
       EVM ASSET RESCUE KIT v1.0            
==============================================
Mode: File Scan (keys.txt)
Goal: Recover lost assets to Safe Wallet
Safe Wallet: 0xYourSafeAddress...
----------------------------------------------
DISCLAIMER: This tool uses standard transactions.
If your key is leaked, MEV bots may be faster.
----------------------------------------------

Loaded 12 keys from file. Starting scan...

[14:20:01] Scanning Key 1/12 | 0x4a2...
[14:20:05] Scanning Key 2/12 | 0xb91...

[14:20:12] [+] ASSETS DETECTED: 0x7e4...8a9
           Chain: Ethereum | Value: 0.045 ETH

[14:20:12] [!] INITIATING RESCUE ON Ethereum...
[14:20:13] Broadcasting Transaction...
           (Note: Using Standard Mempool. Hope no bots see this!)
[14:20:15] [SUCCESS] Assets Rescued! Tx Hash: 0x8f2...11a
           View on Explorer: https://etherscan.io/tx/0x8f2...11a
```

---
*Stay Safe. Recover Smart.*