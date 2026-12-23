---
title: "Nano"
icon: 'xno.svg'
date: '2026-12-23'
tags: ['service']
short_desc: "A cryptocurrency with no transaction fees, good for small tips."
---
Nano (abbreviated XNO) is a cryptocurrency with [zero transaction
fees](https://docs.nano.org/what-is-nano/overview/) and confirmations
that usually take a second or two. Since sending it costs nothing, even
very small tips arrive in full, which makes it a good fit for a donation
address on your website.

Note that Nano is **not** a private currency: like Bitcoin, every
account and every transaction is public on the ledger. If privacy
matters to your donors, offer [Monero](/monero) as well.

## Generate a Nano wallet

[Nault](https://nault.cc) is a free and open source Nano wallet. You can
use it in the browser, but for holding money it is better to download
the desktop program from [its releases
page](https://github.com/Nault/Nault/releases), where there is an
AppImage for Linux as well as builds for Windows and Mac. The same page
lists checksums so you can check the integrity of the download.

If you want a wallet on your phone, [Natrium](https://natrium.io) is a
Nano wallet for Android and iOS.

Once you open Nault, choose to **generate a new seed and mnemonic**.
**If you are paranoid, you can disconnect your computer from the
internet while generating a wallet.**

Nault will now show you your seed (a 64-character hexadecimal string)
and the same seed as a 24-word mnemonic phrase. **These words are your
money!** Whoever has them can spend everything you receive. Never show
them to anyone and don\'t keep them on your computer: write them down on
paper and store them somewhere safe where only you have access.

Nault will then ask you for a password. This only encrypts the wallet
on your computer; it is the seed that actually holds your money.

## Your address

Finally, you get to the main wallet screen, where you can see your
account. Its address is the long string that starts with `nano_`
(65 characters in total), for example:

<code class=crypto>nano_3t6k35gi95xu6tergt6p69ck76ogmitsa8mnijtpxm9fkcm736xtoncuohr3</code>

That one is just an example (the address of Nano\'s genesis account),
so do not use it. Copy your own address from the wallet: this is the
address you put on your website. Nault can also show a QR code for it,
which you can save and put on your site so people can scan it with their
phone wallet.

## Receiving money

One thing that is different from Bitcoin and Monero: in Nano, money sent
to you has to be **received** by your wallet before it shows up in your
balance. Nault and Natrium do this by themselves while they are open, so
just open your wallet now and then to collect your donations.

You can look up any address and its transactions on a block explorer
such as [Nanexplorer](https://nanexplorer.com), e.g.
`https://nanexplorer.com/nano/accounts/nano_...` with your own address.

## What do I do now?

You can now receive Nano/XNO donations! All you need to do is put either
your full address or your QR code on your site and people can send you
tips in Nano.
