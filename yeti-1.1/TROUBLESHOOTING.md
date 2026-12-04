# Troubleshooting

Find the error message you're seeing below.

**`Method not found`**

The command name is misspelled. For example, `walletprocess` instead of `walletprocesspsbt`. Copy the command from this guide again instead of typing it.

**`Could not connect to the server 127.0.0.1:8332`**

Bitcoin Core isn't running. On the offline computer, start it with the command in 5b (it needs `-deprecatedrpc=create_bdb`). On the online computer, start it the way Step A4 of the Yeti 2.0 guide shows.

**`Invalid private key` (5b)**

At least one character of your WIF is wrong. Go back to 5a and recheck each line, especially uppercase versus lowercase letters.

**`No such file or directory` (5c)**

The seed CD isn't mounted, or the file number in the command doesn't match the disc in the drive. Check the CD's icon in Ubuntu's sidebar and the `yetiseedN.txt` name on the disc.

**The 5c check prints nothing**

The key isn't in your descriptor. Check that every 5b and 5c command used the same wallet name (`k1`, `k2` or `k3`), then recheck your WIF from 5a.

**Two seed CDs give the same xpub**

Either a command still named the previous wallet, or Ubuntu is showing the previous disc's contents because the disc was ejected with the drive's button. See the two notes in 5d.

**Fewer than `3` in the Section 6 swap check**

One of your `k` files doesn't hold the key you think it does. Go back to 5c and rerun the check for each of `k1`, `k2` and `k3`.

**`Can't get descriptor string`**

You ran `listdescriptors true` on `yetisign`. Core refuses because the wallet holds only 3 of the 7 private keys. The wallet is fine, so you can ignore this.

**`Transaction needs a change address, but we can't generate it. Error: No bech32 addresses available`**

You tried to send less than a whole coin. A Yeti 1 wallet has no change addresses, so each coin must be spent in full. Use the coin's full `amount` from `listunspent` in 7a.

**`TX decode failed Unsupported version number` (7b)**

The PSBT was made as version 2, which Core 29.5 can't read. Go back to 7a and make sure the command ends in `psbt_version=0`.

**`"complete": false` (7b)**

The signing wallet didn't add enough signatures. Check that you're using `-rpcwallet=yetisign`, and that Section 6 ended with `3` and 6a showed matching addresses.

**The 7c check prints nothing**

The PSBT isn't fully signed, or you loaded `unsigned.psbt` instead of `signed.psbt`. Go back to 7b.

**The rescan in Section 4 seems frozen**

That's normal. It can take an hour or more, and the terminal shows nothing until it finishes. Don't close it or press Ctrl-C.
