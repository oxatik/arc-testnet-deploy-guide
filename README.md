

# Deploying a Smart Contract to Arc Testnet with Foundry

A minimal guide to writing, testing, and deploying a Solidity contract on Arc Testnet.

---

## Prerequisites

- [Foundry](https://book.getfoundry.sh/getting-started/installation) installed
- A terminal (macOS or Ubuntu/WSL on Windows)

```bash
curl -L foundry.paradigm.xyz | bash && source ~/.bashrc && foundryup
```

---

## 1. Initialize the Project

```bash
forge init arc-greeter && cd arc-greeter
```

## 2. Configure Environment

```bash
touch .env
```

Add the following to `.env`:

```env
ARC_TESTNET_RPC_URL="https://rpc.testnet.arc.network"
PRIVATE_KEY="0x..."         # from step 3
ARCGREETER_ADDRESS="0x..."  # filled after deployment
```

> ⚠️ Never commit your `.env` file. Add it to `.gitignore`.

## 3. Create a Wallet

```bash
cast wallet new
```

Save the output `Address` and `Private key` securely, then update `PRIVATE_KEY` in `.env`.

```bash
source .env
```

## 4. Get Testnet USDC

Arc requires USDC for gas. Claim free testnet USDC at [faucet.circle.com](https://faucet.circle.com) — select **Arc Testnet** and enter your wallet address.

## 5. Write the Contract

Replace `src/Counter.sol`:

```bash
rm src/Counter.sol && touch src/ArcGreeter.sol
```

`src/ArcGreeter.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.30;

contract ArcGreeter {
    string private message;

    event MessageUpdated(string newMessage);

    constructor() {
        message = "Hello Arc Testnet!";
    }

    function setMessage(string memory newMessage) public {
        message = newMessage;
        emit MessageUpdated(newMessage);
    }

    function getMessage() public view returns (string memory) {
        return message;
    }
}
```

## 6. Write Tests

```bash
rm -rf script && rm test/Counter.t.sol && touch test/ArcGreeter.t.sol
```

`test/ArcGreeter.t.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.30;

import "forge-std/Test.sol";
import "../src/ArcGreeter.sol";

contract ArcGreeterTest is Test {
    ArcGreeter arcGreeter;

    function setUp() public {
        arcGreeter = new ArcGreeter();
    }

    function testInitialMessage() public view {
        assertEq(arcGreeter.getMessage(), "Hello Arc Testnet!");
    }

    function testSetMessage() public {
        arcGreeter.setMessage("Merhaba Arc!");
        assertEq(arcGreeter.getMessage(), "Merhaba Arc!");
    }

    function testMessageUpdatedEvent() public {
        vm.expectEmit(true, true, true, true);
        emit ArcGreeter.MessageUpdated("Building on Arc!");
        arcGreeter.setMessage("Building on Arc!");
    }
}
```

## 7. Test & Compile

```bash
forge test && forge build
```

All three tests should pass before proceeding.

## 8. Deploy

```bash
forge create src/ArcGreeter.sol:ArcGreeter \
  --rpc-url $ARC_TESTNET_RPC_URL \
  --private-key $PRIVATE_KEY \
  --broadcast
```

Copy the `Deployed to:` address, add it as `ARCGREETER_ADDRESS` in `.env`, then reload:

```bash
source .env
```

## 9. Verify

Read the on-chain message:

```bash
cast call $ARCGREETER_ADDRESS "getMessage()(string)" --rpc-url $ARC_TESTNET_RPC_URL
```

Expected output: `"Hello Arc Testnet!"`

View the transaction on [testnet.arcscan.app](https://testnet.arcscan.app) using the `Transaction hash` from the deployment output.

---
## Credits
Contracts sourced from:
https://github.com/circlefin/evm-cctp-contracts
## Author

- Twitter: [@Ladin90A](https://x.com/Ladin90A)
- Discord: `atkw3`
- GitHub: [oxatik](https://github.com/oxatik)
