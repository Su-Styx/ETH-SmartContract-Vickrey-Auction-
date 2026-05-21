# Vickrey Auction Smart Contract
A Solidity implementation of a sealed-bid Vickrey auction for ERC-721 NFTs. The contract was designed around the core auction phases of deposit, bidding, reveal, settlement, withdrawal, and closure, while aiming to preserve bid privacy, deterministic winner selection, and practical security against common smart contract attack vectors.
​

Unlike a traditional open auction, participants do not reveal their bid values during the bidding phase. Instead, each bidder submits a cryptographic commitment to their intended bid and only reveals the true value later, which is the mechanism used here to keep bids hidden until the reveal phase.
​

## Overview
This contract supports the auction of a single ERC-721 token deposited by the seller at the beginning of the process. The seller starts the auction by transferring custody of the NFT to the contract, after which bidders may submit one sealed bid each, backed by a deposit equal to the reserve price.
​

The payment logic follows the Vickrey model: the highest valid bidder wins the NFT, but the final price paid is derived from the second-highest valid bid rather than the winner's own bid. In this implementation, the reserve-price deposit is separated from the later payment step so that bid privacy is maintained during bidding.
​

## Auction Design
Phases
Phase	Purpose
NFT deposit	Seller transfers the NFT into contract custody and starts the auction timer.
Sealed bidding	Bidders submit a hashed bid plus a reserve-price deposit.
​
Reveal	Bidders disclose bid amount, secret, and address so the contract can verify the original commitment.
​
End auction	Seller finalises winner selection after the reveal window closes.
​
Withdraw / claim	Losing valid bidders withdraw deposits; winner pays the remaining amount and claims the NFT.
​
Finalisation	Seller closes the contract after the withdrawal window and sweeps unclaimed balances.
​
## Bid privacy
A key design decision is that bidders do not send their true bid value during the submission phase. Instead, each bidder sends only a deposit equal to the reserve price and a sealed hash generated from the bid amount, a secret, and the bidder address, which avoids leaking the bid value through msg.value during the live auction phase.
​

The helper function sealBid() uses keccak256(abi.encode(...)) to generate the commitment hash. This mirrors the security rationale discussed in the project write-up, where abi.encode is preferred over packed encoding because it offers stronger collision resistance for this use case.
​

## Winner selection and pricing
Once the reveal phase is over, the contract tracks the highest and second-highest valid bids without iterating over arrays of bids. This choice keeps winner selection efficient and deterministic while still preserving the second-price property expected of a Vickrey auction.
​

If two bidders reveal the same amount, the contract keeps the first valid reveal as the winning bid, which creates a deterministic tie-breaking rule. That behaviour is explicitly aligned with the design described in the report: earlier valid reveal takes precedence over a later equal reveal.
​

## Security Approach
The contract was designed with several anti-cheating and anti-abuse mechanisms. The seller must own the NFT at deployment and must transfer it into the contract before bidding begins, which prevents the auction from proceeding without the asset actually being in custody.
​

The implementation also follows a pull-based withdrawal model for deposits and seller proceeds, rather than pushing funds automatically to multiple participants. This is consistent with the report's stated goal of reducing re-entrancy risk and allowing important state changes to be made before transfers occur.
​

## Main protections
ReentrancyGuard is applied to Ether-transfer functions to reduce re-entrancy risk.
​
Deposits are written to a dedicated mapping so valid refundable balances can be tracked without iteration.
​
A single-bid-per-address policy is enforced through the bids mapping.
​
Time-based modifiers restrict bidding, reveal, withdrawal, and finalisation to the intended auction window.
​
The contract avoids loops in core logic, reflecting the design aim of keeping execution predictable and reducing DoS or griefing risk from unbounded iteration.
​


## Dependencies
This contract depends on OpenZeppelin contracts and should be compiled with Solidity 0.8.21.

text
import "@openzeppelin/contracts/token/ERC721/IERC721.sol";
import "@openzeppelin/contracts/security/ReentrancyGuard.sol";
Deployment
Remix IDE
Open Remix IDE.

Add VickreyAuction.sol into the contracts/ folder.

Ensure OpenZeppelin dependencies are available in Remix.

Compile with Solidity compiler version 0.8.21.

Deploy using:

_reserve: minimum acceptable bid / reserve-price deposit

_nftContractAddress: deployed ERC-721 contract address

_tokenID: NFT token ID to auction

Before calling depositNFT(), the seller must approve the auction contract to transfer the NFT on their behalf.

Local Hardhat setup
If using a local project instead of Remix:

Make sure to install the openzeppelin dependancy with:
npm install @openzeppelin/contracts

Then place the contract under:
bash
contracts/VickreyAuction.sol

## Usage Flow
1. Seller deploys the auction
The seller deploys the contract with the reserve price, NFT contract address, and token ID. Deployment also checks that the seller currently owns the NFT being auctioned.
​

2. Seller deposits the NFT
The seller calls depositNFT() to transfer the NFT into contract custody and begin the auction timers. Once deposited, bidding becomes active.
​

3. Bidder seals a bid
Each bidder creates a commitment hash off-chain or by using the public pure helper function:

text
sealBid(bidAmount, secret, bidderAddress)
The resulting 32-byte hash is what gets submitted during bidding, not the bid amount itself.
​

4. Bidder submits sealed bid
Each bidder calls submitBid() with the sealed hash and sends exactly the reserve price as a deposit. This acts both as a seriousness guarantee and as a privacy-preserving mechanism, since all submitted values are identical during bidding.
​

5. Bidder reveals bid
During the reveal window, each bidder calls revealBid() with the original amount, secret, and address. The contract reconstructs the hash and checks that it matches the stored sealed bid.
​

6. Seller ends the auction
After the reveal window closes, the seller calls endAuction(). At this point the winning address and amount due are determined according to the stored highest and second-highest bid state.
​

7. Winner claims NFT, others withdraw
The winner calls claimNFT() and pays the remaining amount required under the auction's pricing rule. Valid non-winning bidders can call withdraw() to recover their reserve-price deposits.
​

8. Seller withdraws proceeds and finalises
After the NFT has been claimed, the seller can withdraw the auction proceeds. After the withdrawal window expires, the seller can finalise the auction and sweep any unclaimed balance remaining in the contract.
​
## Smart Contract Phases
![alt text](./readme_imgs/contract_phases.png)


## Design Notes
The implementation favours simple constant-time state updates over more feature-rich but more expensive designs. This follows the same trade-off discussed in the report: additional state tracking and explicit checks increase code complexity slightly, but they improve safety, fairness, and predictability.
​

Another deliberate choice is that the contract handles a single auctioned NFT at a time rather than supporting multiple simultaneous auctions in one deployment. That keeps the state model easier to reason about and avoids the additional mapping complexity seen in more generalised auction systems.
​

## Important Notes
The contract is independent of Remix's default tutorial contracts such as Storage.sol, Owner.sol, and Ballot.sol.

It should live in its own file, typically contracts/VickreyAuction.sol.

The current implementation uses a short withdrawal window in the code for testing; this should be extended before any real deployment.
​

The project is best presented as a standalone NFT auction repository rather than being bundled with unrelated tutorial contracts.

File Placement
Recommended repository layout:


project-root/
├── contracts/
    └── 1_Storage.sol
    └── 2_Owner.sol
    └── 3_Ballot
│   └── 4_VickreyAuction.sol
├── scripts/
    └── scripts...deploy_with_ethers.ts
    └── scripts...ethers-lib.ts
├── tests/
    └── tests...Ballot_test.sol
    └── tests...storage.test.js
├── README.md
├── remix.config.json
├── remix.config1.json
└── .prettierrc.json
Licence
GPL-3.0





