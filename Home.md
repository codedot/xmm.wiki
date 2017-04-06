This project encapsulates [RippleAPI][2], providing both CLI and API,
and implements an automated multi-currency market maker for
[the Ripple network][1] using the Talmud investment strategy.

# Overview

The canonical Talmud investing strategy dictates that the funds are
split between three types of assets: business, land and cash. Our
modification of the Talmudic advice is to split the money into several
virtual currencies while keeping the amounts of each currency such that
the values of each asset are being kept equal at the current exchange rate.
The Ripple Network offers a reasonably cheap and convenient platform to
automate such strategy, which is what this project brings about.

The CLI is the recommended way of using XMM. The underlying API was
developed to support our command line client by providing a
higher-level interface to [RippleAPI][2] after it had become apparent
that the latter was not convenient for developing a Ripple Network
client running for a prolonged time.

The CLI operates on specific assets kept in Ripple wallets. Users configure
these parameters using a JSON configuration file. The syntax of the
configuration file is described elsewhere in this document.

# Setup

One begins using XMM by setting up a dedicated Ripple wallet. This wallet needs to be topped up with the desired currencies in such a manner that the values for each currency amount are equal with respect to the current exchange rate. 

For example, suppose that XMM will be trading three currencies: USD, EUR and BTC. At the moment of setup, 1 BTC trades for 1000 USD and 1 USD trades for 1 EUR. The total amount of funds in the wallet is worth, say, 600 USD (or 600 EUR or 600 mBTC). In such a case the funds are divided into 200 USD, 200 EUR and 200 mBTC.

In what follows we denote the Ripple address of the dedicated wallet by `rippleADDRESS`.

XMM issues its own virtual currency. In our installation this currency goes by the symbol XMM. The balance for the XMM part in the trading bot's Ripple wallet is always negative. It is convenient to think that the bot owes money to the investor, and this debt is denoted in the units of XMM. Simultaneously, investors hold XMMs; the total amount of XMMs held by investors is equal in the absolute value to the negative balance of the XMM currency in the Ripple wallet of the trading bot, that is, the algebraic sum of all XMM units always remains zero. This means that investors can exchange all of their XMM units to other currencies.

TODO: example

# Operation

XMM trading bot executes in an infinite loop. Normally, it is launched in command line as `while date; do xmm hedge rippleADDRESS -n 2 -o 2 -y 2>&1; done | tee -a rippleADDRESS.log`. At each iteration, the trading bot makes sure that order pairs exist for selected (more on currency pair selection later in this document) pairs of currencies according to the following rules:

```
buy balanceA * delta / (1 - delta)
for balanceB * delta / (1 + delta)
```
and
```
buy balanceB * delta / (1 - delta)
for balanceA * delta / (1 + delta)
```

Once either of such orders is executed, the balances for currencies A and B become equal in value at the exchange rate at which the order was executed.
Note that asset growth is measured in basis points (1% = 100 bp). As for the integral characteristic of the wealth associated with the Ripple wallet, the geometric mean of saldos for all currencies with positive balance is being used:
```
(balanceA1 * ... * balanceAn) ^ (1 / number_of_assets) / number_of_shares
```

TODO: XMM exchange rate wrt other currencies.

The XMM currency held by the investors can at any time be traded in just the same manner as any other currency - for instance, if and when investors want to withdraw wealth from the trading bot wallet, they sell their XMM funds for whichever other currency they might wish at that moment. Then, the negative XMM balance in the trading bot's wallet would go down in absolute value. XMM trading works just as well the other way around: an investor wishing to invest their funds buys XMM currency issued by the trading bot; thereby, the absolute value of the XMM balance in the trading bot's wallet would increase. Of course, and this is an important thing to understand, nobody is guaranteed to get the initial investment, denoted in whatever currency their XMMs were bought for, back. Therefore, due diligence includes full understanding of this paragraph.

One can follow the XMM trading bot operation using the Statistics page available at `https://codedot.github.io/xmm/?rippleADDRESS=YYYY-MM-DD`. In the latter URL, `YYYY-MM-DD` needs to be replaced with the date against which annual interest rate and total growth are desired to be calculated.

TODO:
* only positive balances traded, negative balances are assumed to be number of shares;
* list aliases for Ripple addresses `--wallets` and aliases for currencies in `--assets`;
* `--delta` and `--hedge` options.

# Examples

TODO:
* matryoshka arguments for a wallet `rHb9CJAWyB4rj91VRWn96DkukG4bwdtyTh`, an asset in that wallet `XRP@rHb9CJAWyB4rj91VRWn96DkukG4bwdtyTh`, a value of that asset `XRP:123.45@rHb9CJAWyB4rj91VRWn96DkukG4bwdtyTh`, and an offer of a value for another value `XRP:100/USD.rvYAfWj5gh67oV6fW32ZzP3Aw4Eubs59B:0.5~0@rHb9CJAWyB4rj91VRWn96DkukG4bwdtyTh`;
* `--hedge` configurations `["XRP/USD", "USD/BTC", "BTC/XRP"]`, `["XRP/USD/BTC/XRP"]`, `["XRP,BTC,USD"]`, `["XRP/*", "BTC/*"]`, `["*/*"]`, and `["*"]` are equivalent if the `rippleADDRESS` wallet has non-negative balances for `XRP`, `USD`, and `BTC`.

# CLI

This package provides an `xmm` command with the following interface:

```
Usage: xmm [options] <command> [arguments]

Commands:
  altnet            Generate altnet configuration     [aliases: dummy]
  balance <me>      Check balances in a wallet       [aliases: b, bal]
  cost <dst> [me]   Estimate cost of a value          [aliases: price]
  generate          Create a new address           [aliases: gen, new]
  hedge <me>        Apply the Talmud strategy   [aliases: run, talmud]
  kill <offer>      Cancel an existing order     [aliases: cancel, rm]
  ledger [count]    Wait for ledger(s) to close        [aliases: wait]
  offer <offer>     Create a limit order      [aliases: create, order]
  send <src> <dst>  Pay or convert a value              [aliases: pay]
  trust <dst>       Set a trust line                    [aliases: set]
  view <me>         List active orders         [aliases: active, list]
  what <string>     Tell what a string means          [aliases: parse]

Options:
  --assets       Dictionary of assets                    [default: {}]
  --count, -n    Number of ledgers to close               [default: 1]
  --cushion, -f  Factor to multiply estimated fee         [default: 1]
  --delta, -d    Stake to trade                        [default: 0.01]
  --dry, -p      Output script without running               [boolean]
  --hedge        List of pairs to trade                  [default: []]
  --ledger, -l   Historical ledger version                    [number]
  --maxfee, -m   Maximum fee to pay                 [default: 0.00001]
  --offset, -o   Offset from the current legder           [default: 2]
  --server, -s   WebSocket server     [default: "wss://s1.ripple.com"]
  --timeout, -t  Timeout in seconds for requests         [default: 10]
  --wallets      Dictionary of wallets                   [default: {}]
  --yes, -y      Do not ask for confirmation                 [boolean]
  --config, -c   Path to JSON config file       [default: ~/.xmm.json]
  --version, -v  Show version number                         [boolean]
  --help, -h     Show help                                   [boolean]

```

# API

Through `require("xmm")` this package exports two functions.

The `.altnet()` function returns a Promise of dummy configuration
for [the Ripple Test Net][3] with one funded account created for
developing and testing purposes.

The `.connect(config)` function takes configuration as its argument and
returns a Promise of an XMM object encapsulating an instance of [RippleAPI][2]
already connected to a server and after a ledger has been closed.

[1]: https://ripple.com/
[2]: https://ripple.com/build/rippleapi/
[3]: https://ripple.com/build/ripple-test-net/

# License

Copyright (c) 2015-2017 Anton Salikhmetov

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.  IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.