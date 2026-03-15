# Auction Bots

- starting bot which will start auction for user if it is necessary - yarn startAuctionBot
- starting bot which will buy from auction if it is profitable - yarn buyFromAuctionBot

## Environment variables

- see in .env.example file

## Testnet Sandbox

To run the bots against **BSC Testnet**, follow these steps:

1. Copy the testnet example file and fill in your private key:
   ```bash
   cp .env.testnet.example .env.testnet
   # Edit .env.testnet and set PRIVATE_KEY to your BSC Testnet wallet key
   ```

2. Run the auction start bot on testnet:
   ```bash
   yarn startAuctionBot:testnet
   ```

3. Run the auction buy bot on testnet:
   ```bash
   yarn buyFromAuctionBot:testnet
   ```

The `.env.testnet.example` file already contains the BSC Testnet contract addresses for the Helio Finance protocol. You only need to provide your own `PRIVATE_KEY` and update the `API` endpoint to point at the testnet liquidation data service.
