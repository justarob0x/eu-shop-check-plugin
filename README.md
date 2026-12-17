# EU Shop Check

A Claude plugin that reads the public pages of an online shop and reports which EU consumer-law notices and wording it could and could not find: environmental claims covered by Directive (EU) 2024/825, the EU legal guarantee notice, and for German shops the Impressum, withdrawal, privacy, VAT and delivery-time basics.

## How to use it

Ask Claude "check my shop example-shop.de for EU rules". The plugin's skill calls one tool, `check_shop`, on the plugin's server.

## What it sends and fetches

The shop address you give is sent to the plugin's server. The server fetches that shop's home page and up to a dozen product pages, without cookies or credentials, and returns a summary. It is read-only: it changes nothing on the shop and stores neither the address nor any page content.

## Limits

It reads served HTML only. "Could not find" does not mean the shop lacks something. It is not legal advice.

Privacy: https://shopcheck.justarobot.online/privacy · Support: support+shopcheck@justarobot.online
