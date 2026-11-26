# Telegram AI Knowledge Base — Product Catalog & Website Answers

Give customers product and pricing answers in Telegram using your own catalog and website as reference sources. **Telegram Agent: Knowledge Base** combines personal-account Telegram automation with source-grounded answers and a built-in check for unverified numbers.

- **Official website:** https://message-assistent.pro/
- **Product page:** https://message-assistent.pro/products/knowledge-agent.html
- **Video tutorials:** https://www.youtube.com/@message-assistent

> This repository describes a ready-made commercial Windows application. It is not an open-source chatbot framework or the application's source code.

## Overview

Knowledge Base is an edition of Telegram Agent that looks up information in sources you provide before answering customer questions. It uses your personal Telegram account, your configured AI provider and one or both of these knowledge sources:

- A product catalog in CSV or Excel format.
- A public website address.

The application checks prices and other figures against the available sources. If a number cannot be verified or sources conflict, the reply is blocked and the conversation is handed to a human.

## Knowledge sources

### Product catalog

Supported catalog formats include CSV, XLSX, TSV, TXT and XLSM. Use clear column headings in the first row and one product per row. Useful fields include product name, SKU, price, stock, description and specifications.

### Public website

Enter a public HTTP or HTTPS website address. The reader can retrieve up to eight pages from that site, including supported structured product data. It does not execute JavaScript, so content rendered only by scripts may not be available. A saved website snapshot can be used for up to six hours if the site becomes unreachable.

## Key features

- Replies from your personal Telegram account in incoming private chats.
- Looks up product facts from a CSV/Excel catalog and/or public website.
- Checks prices, percentages and larger numbers against available sources.
- Blocks a reply containing an unverified figure and hands the chat to a human.
- Uses configurable role, rules, tone and conversation stages.
- Reads supported customer attachments, including common office documents and images (image understanding depends on the AI model).
- Stores conversation history locally.
- Supports manual takeover, working hours and sending limits.
- Uses a proxy configured by the user.

## How it works

1. Connect the Telegram account already signed in through Telegram Desktop.
2. Configure the AI provider, model and proxy.
3. Select a catalog file and/or enter a public website URL.
4. Define the assistant's role, rules and conversation stages.
5. Test the Telegram connection and knowledge sources.
6. Start the agent and monitor conversations.

When a customer asks about a product, the agent retrieves relevant catalog rows or website content, generates a response and checks figures against the available source data before sending.

## Who is it for?

- Online stores and retailers.
- Product distributors and B2B suppliers.
- Service businesses with price lists.
- Sales and customer-support teams.
- Businesses that receive repeated product questions through Telegram.

## Requirements and limitations

- Windows 10 or Windows 11.
- Telegram Desktop signed in to the account to be used.
- An API key from an AI provider offering an OpenAI-compatible API.
- A compatible proxy and internet connection.
- Optional CSV/Excel catalog and/or a public website.

The application answers incoming private chats, not groups or channels. It does not message first. It only runs while the PC and application are on. AI-provider usage is billed separately.

A knowledge base reduces unsupported answers but cannot guarantee that every AI response is correct. Keep product data current and review important customer communications.

## Privacy

Conversation history is stored locally on your PC. Message text, attachment text and relevant catalog or website excerpts used for an answer are sent to the AI provider you configure. They are not sent to Message-Assistent servers. Protect your Telegram session file and local business data.

## Video tutorials

Visit the [official Message-Assistent YouTube channel](https://www.youtube.com/@message-assistent) for setup and connection videos. Select the Knowledge Base tutorial where available.

## Pricing and ordering

The listed price is **USD 150, one-time**. AI-provider token charges are separate. Orders are placed through the Telegram bot linked from the official website.

Product details: https://message-assistent.pro/products/knowledge-agent.html

## Official links

- Website: https://message-assistent.pro/
- Telegram Agent: Knowledge Base: https://message-assistent.pro/products/knowledge-agent.html
- YouTube: https://www.youtube.com/@message-assistent
- Support and help: https://message-assistent.pro/help.html

## Buyer guide and alternatives

See the [Knowledge Base buyer guide](docs/BUYER-GUIDE.md) for source-grounded answers, limitations and adjacent platforms.
