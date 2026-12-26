## ERC721 NFT Standard

## 1. Project Overview

A simple ERC721 NFT smart contract developed using Solidity, OpenZeppelin, and Remix IDE.

This project focuses on understanding non-fungible tokens, unique token IDs, NFT minting, ownership, transfers, and approval mechanisms.

## 2. Solidity Concepts Covered

### Programming Fundamentals
- Importing external contracts
- Inheritance
- Parent constructor
- Owner-based access control
- State variables and increment operator

### ERC721 Fundamentals
- Non-fungible tokens
- Unique token IDs
- Safe NFT minting
- NFT ownership and balances
- NFT transfers
- Individual and operator approvals

## 3. NFT Collection Information

| Property | Value |
|---|---|
| Collection Name | HSM Marketplace NFT |
| Symbol | HSM_NFT |
| Starting Token ID | 0 |
| Token Standard | ERC721 |

## 4. Smart Contract Features

- Mint NFTs to specified addresses.
- Restrict NFT minting to the contract owner.
- Assign a unique token ID to each NFT.
- Check NFT ownership and balances.
- Transfer NFTs between accounts.
- Manage individual NFT and collection-wide operator permissions.


## 5. Technologies Used

- Solidity
- OpenZeppelin Contracts v5.4.0
- Remix IDE
- Remix VM
- GitHub

## 6. How to Run

1. Open [Remix IDE](https://remix.ethereum.org/).
2. Create a file named `MyNFT.sol`.
3. Copy the smart contract code into the file.
4. Compile using a compatible Solidity compiler.
5. Deploy the contract using Remix VM.
6. Call `mintNFT()` using the contract owner's account and provide a recipient address.
7. Check NFT ownership using `ownerOf()`.
8. Check NFT balances using `balanceOf()`.
9. Interact with the inherited transfer and approval functions.

## 7. Learning Outcomes

- Understanding the ERC721 NFT standard.
- Understanding the differences between ERC20 and ERC721.
- Working with unique token IDs and NFT minting.
- Understanding NFT ownership and transfers.
- Working with individual and operator approval mechanisms.
- Compiling, deploying, and interacting with ERC721 smart contracts.

## 8. References

- [Solidity Documentation](https://docs.soliditylang.org/)
- [OpenZeppelin Documentation](https://docs.openzeppelin.com/contracts/5.x/)
- [ERC721 Token Standard](https://eips.ethereum.org/EIPS/eip-721)
- [Remix IDE](https://remix.ethereum.org/)

---

**Author:** Muhammad Hashim Khatri

**Assignment:** 04 — ERC721 NFT Standard

**Program:** Blockchain & Smart Contract Development
