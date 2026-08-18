## Safe x Anvil x Hardhat Docker container

[![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)](https://hub.docker.com/r/gjeanmart/safe-anvil-node)

A Docker container for launching a local Ethereum node using Anvil (Foundry) and deploying Safe's singleton contracts deterministically. This ensures contracts remain deployed across node restarts without requiring redeployment.

## Getting started

### Quick Start with Docker

```shell
docker run --name safe-anvil-node --rm \
  -p 8545:8545 \
  -e CHAIN_ID=1337 \
  -e BLOCK_TIME=5 \
  gjeanmart/safe-anvil-node:latest
```

### Docker Compose

```yaml
node:
  image: gjeanmart/safe-anvil-node:latest
  ports:
    - 8545:8545
  environment:
    MNEMONIC: ${MNEMONIC}
    CHAIN_ID: ${CHAIN_ID}
    BLOCK_TIME: 2  # Optional: mine blocks every 2 seconds
  volumes:
    - ./data/anvil:/db
  healthcheck:
    test: curl -sf -X POST --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' localhost:8545
    interval: 5s
    timeout: 5s
    retries: 5
```

## Environment Variables

| ENV_VAR          | default value                                               | description                                                               |
| ---------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------- |
| DB               | /db                                                         | Path to the directory where the chain database is stored                  |
| MNEMONIC         | test test test test test test test test test test test junk | HD wallet mnemonic for generating initial addresses                       |
| RPC_PORT         | 8545                                                        | Port for the RPC server                                                   |
| CHAIN_ID         | 1337                                                        | Chain ID of the network                                                   |
| BLOCK_TIME       |                                                             | Block time in seconds (if not set, mines blocks instantly on transaction) |
| FUNDED_ACCOUNTS  | 10                                                          | Number of accounts to generate and pre-fund from the mnemonic             |
| ACCOUNT_BALANCE  | 1000                                                        | Initial ETH balance for each funded account                               |
| ANVIL_EXTRA_ARGS |                                                             | Additional arguments for the Anvil command                                |

## Development

### Prerequisites

- Docker and Docker Compose
- Node.js and Yarn (for local development)
- Bash shell (for running scripts)

### Setup

Install dependencies:

```shell
yarn install
```

### Testing Locally

Test the Docker container locally before publishing:

```shell
yarn test:docker
```

This script will:

1. Build the Docker image
2. Start a container with `BLOCK_TIME=2` (blocks mined every 2 seconds)
3. Wait for Anvil to be ready
4. Verify Safe contracts deployment (waits longer due to block time)
5. Test RPC endpoint
6. Display deployed contract addresses
7. Automatically stop and remove the test container

**Note:** The test script uses a 2-second block time to verify that the deployment works correctly with block time enabled. This ensures compatibility with production-like environments.

### Building Locally

Build the Docker image locally:

```shell
yarn build:docker
```

### Running with Docker Compose

For local development with persistent data:

```shell
docker compose up
```

## Publishing

### Versioning

This project uses semantic versioning (vX.Y.Z format):

- **Major version (X)**: Breaking changes
- **Minor version (Y)**: New features, backwards compatible
- **Patch version (Z)**: Bug fixes, backwards compatible

Current version is tracked in the `VERSION` file.

### Publishing to Docker Hub

1. **Test locally** to ensure everything works:

   ```shell
   yarn test:docker
   ```

2. **Build and publish** to Docker Hub:

   ```shell
   yarn publish:docker v1.0.0
   ```

   This script will:
   - Verify Docker Hub authentication (prompts login if needed)
   - Build multi-platform images (linux/amd64, linux/arm64)
   - Push to Docker Hub with version tag and `latest` tag
   - Update the `VERSION` file

3. **Tag the git repository**:

   ```shell
   git add VERSION
   git commit -m "Release v1.0.0"
   git tag v1.0.0
   git push origin main
   git push origin v1.0.0
   ```

4. **Verify** the image on [Docker Hub](https://hub.docker.com/r/gjeanmart/safe-anvil-node)

### Release Checklist

- [ ] Make and commit all changes
- [ ] Run `yarn test:docker` to verify locally
- [ ] Run `yarn publish:docker vX.Y.Z` to build and publish
- [ ] Verify image on Docker Hub
- [ ] Commit VERSION file changes
- [ ] Tag git repository with matching version
- [ ] Push tags to GitHub

## Scripts

All scripts are located in the `scripts/` directory:

- **test-local.sh** - Build and test the Docker container locally with block time enabled
- **publish.sh** - Build multi-platform images and publish to Docker Hub

## Pre-funded Accounts

When using the default mnemonic (`test test test test test test test test test test test junk`), the following accounts are available with `ACCOUNT_BALANCE` ETH each. These are derived from the standard HD path `m/44'/60'/0'/0/x` and are identical to those used by Anvil and Hardhat out of the box.

| Index | Address                                    | Private Key                                                        |
| ----- | ------------------------------------------ | ------------------------------------------------------------------ |
| 0     | 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266 | 0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80 |
| 1     | 0x70997970C51812dc3A010C7d01b50e0d17dc79C8 | 0x59c6995e998f97a5a0044966f0945389dc9e86dae88c7a8412f4603b6b78690d |
| 2     | 0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC | 0x5de4111afa1a4b94908f83103eb1f1706367c2e68ca870fc3fb9a804cdab365a |
| 3     | 0x90F79bf6EB2c4f870365E785982E1f101E93b906 | 0x7c852118294e51e653712a81e05800f419141751be58f605c371e15141b007a6 |
| 4     | 0x15d34AAf54267DB7D7c367839AAf71A00a2C6A65 | 0x47e179ec197488593b187f80a00eb0da91f1b9d0b13f8733639f19c30a34926b |
| 5     | 0x9965507D1a55bcC2695C58ba16FB37d819B0A4dc | 0x8b3a350cf5c34c9194ca85829a2df0ec3153be0318b5e2d3348e872092edffba |
| 6     | 0x976EA74026E726554dB657fA54763abd0C3a0aa9 | 0x92db14e403b83dfe3df233f83dfa3a0d7096f21ca9b0d6d6b8d88b2b4ec1564b |
| 7     | 0x14dC79964da2C08b23698B3D3cc7Ca32193d9955 | 0x4bbbf85ce3377467afe5d46f804f221813b2bb87f24d81f60f1fcdbf7cbf4356 |
| 8     | 0x23618e81E3f5cdF7f54C3d65f7FBc0aBf5B21E8f | 0xdbda1821b80551c9d65939329250132c444b3ea4ee0394b78d0f0e90c5b8d1b0 |
| 9     | 0xa0Ee7A142d267C1f36714E4a8F75612F20a79720 | 0x2a871d0798f97d79848a013d4936a73bf4cc922c825d33c1cf7073dff6d409c6 |

> **Warning:** These are well-known test keys — never use them on mainnet or any real network.

Use `FUNDED_ACCOUNTS` to control how many of these are generated (up to the mnemonic's derivation limit), and `ACCOUNT_BALANCE` to set their starting ETH.

## Safe Singleton Contracts

The container automatically deploys the following Safe singleton contracts:

- Safe Mastercopy (L2)
- Safe Proxy Factory
- Multi Send
- Multi Send Call Only
- Fallback Handler
- Sign Message Lib
- Create Call
- Simulate Tx Accessor

All contracts are deployed deterministically at the same addresses across restarts.

## License

MIT
