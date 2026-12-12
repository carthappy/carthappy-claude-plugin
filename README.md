# CartHappy for Claude

Build your grocery list in chat. CartHappy automatically compares prices at the stores near you and saves your list.

Type your list, take a photo of a receipt or a product, or paste a product link. Claude finds each product, compares prices across US retailers at stores near you, and keeps your list so you only add new items next time.

## What you can do

- Price a whole grocery list and see where to shop
- Check one product at the stores around you
- Save products to your CartHappy grocery list, sorted under the store where each one costs least

## What's included

- **CartHappy MCP server** (`https://www.carthappy.com/mcp/claude`): tools to find stores near a zip, compare product prices, and manage the user's grocery list. Tools that use the user's stores or grocery list ask them to sign in with their CartHappy account.
- **`grocery-shopping` skill**: takes the user from a rough list (typed, a photo, a receipt or a product link) to where to buy it for less, and saves it to their grocery list.

MCP documentation: https://www.carthappy.com/mcp/claude/docs

## Install

```bash
claude plugin marketplace add carthappy/carthappy-claude-plugin
claude plugin install carthappy@carthappy
```

## Structure

```
.claude-plugin/
  plugin.json        # plugin manifest
  marketplace.json   # makes this repo installable as a marketplace
.mcp.json            # CartHappy MCP server
skills/
  grocery-shopping/
    SKILL.md
```
