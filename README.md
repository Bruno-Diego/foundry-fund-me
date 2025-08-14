# FundMe Contract

A sample funding contract built with Solidity, demonstrating Chainlink price feeds, funding logic, and owner withdrawals. This project is designed for educational purposes and showcases best practices for smart contract development and testing.

## Features

- Accepts ETH funding, enforcing a minimum USD value using Chainlink price feeds.
- Tracks funders and their contributions.
- Allows only the contract owner to withdraw funds.
- Includes optimized withdrawal logic (`cheaperWithdraw`).
- Modular configuration for different networks (local, Sepolia, zkSync).

## Contract Overview

- [`src/FundMe.sol`](src/FundMe.sol): Main contract implementing funding and withdrawal logic.
- [`src/PriceConverter.sol`](src/PriceConverter.sol): Library for ETH/USD conversion using Chainlink price feeds.
- [`script/HelperConfig.s.sol`](script/HelperConfig.s.sol): Network configuration and mock deployment logic.
- [`test/mock/MockV3Aggregator.sol`](test/mock/MockV3Aggregator.sol): Mock Chainlink aggregator for local testing.

## Scripts

- [`script/DeployFundMe.s.sol`](script/DeployFundMe.s.sol): Deploys the FundMe contract with the correct price feed for the current network.
- [`script/Interactions.s.sol`](script/Interactions.s.sol): Scripts for funding and withdrawing from the deployed FundMe contract.

## Testing

Unit and integration tests are provided to ensure contract correctness:

- [`test/unit/FundMeTest.t.sol`](test/unit/FundMeTest.t.sol): Thorough unit tests for funding, withdrawal, and edge cases.
- [`test/integration/InteractionsTest.t.sol`](test/integration/InteractionsTest.t.sol): Integration tests for contract interactions via scripts.
- [`test/unit/ZkSyncDevOps.t.sol`](test/unit/ZkSyncDevOps.t.sol): Tests for zkSync compatibility and edge cases.

## How to Use

### Install Dependencies

```sh
forge install
```

### Build

```sh
forge build
```

### Test

```sh
forge test
```

For zkSync tests:

```sh
foundryup-zksync && forge test --zksync
```

### Deploy

Deploy to local or Sepolia:

```sh
forge script script/DeployFundMe.s.sol:DeployFundMe --rpc-url <RPC_URL> --private-key <PRIVATE_KEY> --broadcast
```

## Network Configuration

The contract uses [`HelperConfig`](script/HelperConfig.s.sol) to select the correct price feed for the current chain. Local deployments use a mock aggregator.

## License

MIT

```// filepath: /mnt/d/Bruno/Documentos/Coding Projects/BLOCKCHAIN/CyfrinUpdraft/Solidity/Foundry/foundry-fund-me/README.md

# FundMe Contract

A sample funding contract built with Solidity, demonstrating Chainlink price feeds, funding logic, and owner withdrawals. This project is designed for educational purposes and showcases best practices for smart contract development and testing.

## Features

- Accepts ETH funding, enforcing a minimum USD value using Chainlink price feeds.
- Tracks funders and their contributions.
- Allows only the contract owner to withdraw funds.
- Includes optimized withdrawal logic (`cheaperWithdraw`).
- Modular configuration for different networks (local, Sepolia, zkSync).

## Contract Overview

- [`src/FundMe.sol`](src/FundMe.sol): Main contract implementing funding and withdrawal logic.
- [`src/PriceConverter.sol`](src/PriceConverter.sol): Library for ETH/USD conversion using Chainlink price feeds.
- [`script/HelperConfig.s.sol`](script/HelperConfig.s.sol): Network configuration and mock deployment logic.
- [`test/mock/MockV3Aggregator.sol`](test/mock/MockV3Aggregator.sol): Mock Chainlink aggregator for local testing.

## Scripts

- [`script/DeployFundMe.s.sol`](script/DeployFundMe.s.sol): Deploys the FundMe contract with the correct price feed for the current network.
- [`script/Interactions.s.sol`](script/Interactions.s.sol): Scripts for funding and withdrawing from the deployed FundMe contract.

## Testing

Unit and integration tests are provided to ensure contract correctness:

- [`test/unit/FundMeTest.t.sol`](test/unit/FundMeTest.t.sol): Thorough unit tests for funding, withdrawal, and edge cases.
- [`test/integration/InteractionsTest.t.sol`](test/integration/InteractionsTest.t.sol): Integration tests for contract interactions via scripts.
- [`test/unit/ZkSyncDevOps.t.sol`](test/unit/ZkSyncDevOps.t.sol): Tests for zkSync compatibility and edge cases.

## How to Use

### Install Dependencies

```sh
forge install
```

### Build

```sh
forge build
```

### Test

```sh
forge test
```

For zkSync tests:

```sh
foundryup-zksync && forge test --zksync
```

### Deploy

Deploy to local or Sepolia:

```sh
forge script script/DeployFundMe.s.sol:DeployFundMe --rpc-url <RPC_URL> --private-key <PRIVATE_KEY> --broadcast
```

## Network Configuration

The contract uses [`HelperConfig`](script/HelperConfig.s.sol) to select the correct price feed for the current chain. Local deployments use a mock aggregator.

## License

MIT