# CartHappy for Claude

Tell Claude what groceries you need. CartHappy compares prices across US retailers near you and shows you where your list costs less.

Type your list, take a photo of a receipt or a product, or paste a product link. Claude finds each product, compares prices at the stores near you and shows where each item costs less.

## What you can do

- Price your whole grocery list and see where to shop for less
- Start from a typed list, a photo of a receipt or a product, or a product link
- See prices with store discounts and coupons included
- Keep a grocery list that sorts each product under the store where it costs least

## What's included

- **CartHappy MCP server** (`https://www.carthappy.com/mcp/claude`): tools to find stores near a zip, compare product prices, and manage the user's grocery list. Tools that use the user's stores or grocery list ask them to sign in with their CartHappy account.
- **`grocery-shopping` skill**: takes the user from a rough list (typed, a photo, a receipt or a product link) to where to buy it for less, and saves it to their grocery list.

MCP documentation: https://www.carthappy.com/mcp/claude/docs

## Install

In Claude, open the plugin directory and add CartHappy.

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
