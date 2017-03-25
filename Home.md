This project encapsulates [RippleAPI][2], providing both CLI and API,
and implements an automated multi-currency market maker for
[the Ripple network][1] using the Talmud strategy.

The canonical Talmud investing strategy dictates that the funds are
split between three types of assets: business, land and cash. Our
modification of the Talmudic advice is to split the money into several
virtual currencies while keeping the amounts of each currency such that
the values of each asset are being kept equal at the current exchange rate.
The Ripple network offers a reasonably cheap and convenient platform to
automate such strategy, which is what this project brings about.

The CLI is the recommended way of using XMM. The underlying API was
developed to support our command line client by providing a
higher-level interface to the [ripple-lib][4] after it had become apparent
that the latter was not suitable for developing a Ripple network
client running for a prolonged time.

The CLI operates on specific assets kept in Ripple wallets. Users configure
these parameters using a JSON configuration file. The syntax of the
configuration file is described elsewhere in this document.

# Examples

[1]: https://ripple.com/
[2]: https://ripple.com/build/rippleapi/
[3]: https://ripple.com/build/ripple-test-net/
[4]: https://github.com/ripple/ripple-lib