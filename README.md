# Smart Contracts

A collection of Solidity smart contracts and exercises covering core language concepts, object-oriented patterns, and practical contract examples.

This repository is primarily intended for learning and experimentation. It is configured for use with **Remix IDE** and includes example contracts, Remix compiler artifacts, and Solidity test files.

## Repository Overview

The contracts are organized by topic using numbered filenames:

| File | Topic |
|---|---|
| `C1_Basics.sol` | Solidity basics |
| `C2_functions.sol` | Functions and function behavior |
| `C3_inherit.sol` | Contract inheritance |
| `C4_Moemory.sol` | Memory and storage concepts |
| `C5_Array.sol` | Arrays |
| `C6_Structure.sol` | Structures |
| `C7_enum.sol` | Enums |
| `C8_mapping.sol` | Mappings |
| `C9_constructor.sol` | Constructors |
| `C10_events.sol` | Events |
| `C11_function_modifiers.sol` | Function modifiers |
| `C12_Cryptography.sol` | Cryptography-related examples |
| `C13_Libraries.sol` | Libraries |
| `C14_OOPS.sol` | Object-oriented Solidity patterns |

Additional directories:

- `real_contracts/` — example contracts with more practical use cases
- `tests/` — Solidity test contracts
- `artifacts/` — compiled contract and deployment artifacts
- `.states/` — Remix workspace state
- `.deps/` — Remix dependency files

## Current Examples

- `real_contracts/solana_supply.sol` — a supply-related Solidity contract example
- `tests/C1_Basics_test.sol` — tests for the basics contract
- `tests/newFile_test.sol` — an additional Solidity test example

> Note: The repository name and topics include "Solana," but the contracts use the Solidity language and Solidity tooling conventions, so they are intended for Ethereum-compatible environments such as BNB Smart Chain unless a contract explicitly specifies another target.

## Getting Started with Remix

1. Open [Remix IDE](https://remix.ethereum.org/).
2. Clone or upload this repository into a Remix workspace.
3. Open a contract file, such as `C1_Basics.sol`.
4. Open **Solidity Compiler** and compile the contract.
5. Open **Deploy & Run Transactions** to deploy it to a selected network or the Remix VM.

No local dependencies are required for basic use inside Remix.

## Running Tests

The test files in `tests/` can be executed with Remix's Solidity Unit Testing plugin.

1. Open Remix and select the **Solidity Unit Testing** plugin.
2. Select a test file from the `tests/` directory.
3. Run the tests using the Remix VM.

The test files should also be compatible with other Solidity testing workflows, but the repository does not currently include a Hardhat or Foundry configuration.

## Project Structure

```text
.
├── C1_Basics.sol
├── C2_functions.sol
├── ...
├── C14_OOPS.sol
├── real_contracts/
│   └── solana_supply.sol
├── tests/
│   ├── C1_Basics_test.sol
│   └── newFile_test.sol
├── artifacts/
├── .deps/
├── .states/
├── remix.config.json
└── .prettierrc.json
```

## Development Guidelines

- Use a pragma or compiler version compatible with the contract you are editing.
- Test contracts locally in Remix before deploying to a public network.
- Never expose private keys or seed phrases in contract source, test files, or environment files.
- Treat experimental and learning contracts as unaudited code.

## Security Warning

These contracts are educational examples and have not been described as audited or production-ready. Do not use them to manage real funds or deploy to a mainnet without:

- a security review,
- comprehensive unit and integration tests,
- network-specific deployment checks,
- and a careful verification of permissions and external dependencies.

## Contributing

Contributions are welcome. You can help by:

- correcting or improving Solidity examples,
- adding unit tests,
- documenting contract behavior,
- fixing typos or compiler warnings,
- and adding safer real-world examples.

Please keep educational examples easy to understand and include comments where behavior is not obvious.

## License

No license is currently specified in this repository. Unless a license is added, contributors and users should not assume permission beyond GitHub's platform terms.
