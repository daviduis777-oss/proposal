# BPP9000: Take the Hourly BTC Result from Polymarket

## Proposal
Do you (the Computors) want BPP9000 to take each new hour's BTC result (up or down) from Polymarket's hourly "Bitcoin Up or Down" market, instead of comparing two Binance BTC/USDT prices?

### Available Options:
> Option 0: No, keep Binance BTC/USDT

> Option 1: Yes, use the settled result of Polymarket's hourly BTC market

## Details

### Why
BPP9000 calls each hour of bitcoin up or down. The natural place to use these calls is Polymarket's hourly "Bitcoin Up or Down" market. But the two measure the hour with different prices, so a call can be right for Qubic and wrong for the market.

Two hours in a row on 18 December 2026 show it:

| Hour (UTC) | Binance BTC/USDT | Polymarket settled |
|---|---|---|
| 06:00–07:00 | about +$15, **up** | **down** |
| 07:00–08:00 | about −$20, **down** | **up** |

The BPP9000 call matched Binance both times and lost on Polymarket both times.

This happens on small moves. Over the 168 hours from 24 December 11:00 to 31 December 11:00 UTC, the two sources gave the same direction in 166 hours and a different one in 2.

Come-from-Beyond, #price-discussion, 18 Dec 2026: "Somebody should write proposal for computors to switch from Binance to Polymarket data feed".

### How it works today
- Five minutes after each hour begins, the core asks the Price oracle for the **Binance BTC/USDT** price at the start of that hour ([price_feed.h, `btcFeedMakeQuery`](https://github.com/qubic/core/blob/c0ee814850bbd6f9ffb183ee4bd443ad77ecf16f/src/mining/price_feed.h#L142-L150)).
- The oracle machine returns the close of the 1-minute Binance candle that ends at that moment ([exchange_provider.cpp](https://github.com/qubic/oracle-machine/blob/72192dae250cfc4a647d35710db422c49b0d430b/oracles/price/src/exchange_provider.cpp#L93-L96)).
- An hour is "up" when its price, **rounded to whole USDT**, is not below the hour before ([price_feed.h, line 540](https://github.com/qubic/core/blob/c0ee814850bbd6f9ffb183ee4bd443ad77ecf16f/src/mining/price_feed.h#L540)).

### How Polymarket settles
- The hourly market resolves "Up" if the BTC price at the end of the hour is **greater than or equal to** the price at its start, otherwise "Down".
- The price is a 60-second average from the Chainlink BTC/USD stream.
- The result of every hour is published in Polymarket's public APIs and can be read without a key.

In the same 168 hours, every market was settled. The market's own closing time was 19 to 51 seconds after the end of the hour, 32 seconds in the middle case.

### When the result can be read
The closing time is not the moment the result appears. The first text of this proposal mixed the two up. Thanks to the community member who tested it and posted the numbers in #computor-operator.

| Public address | Result readable after the end of the market |
|---|---|
| `gamma-api.polymarket.com/events?slug=btc-updown-1h-<unix time of the hour's start>` | 2 min 16 s to 6 min 56 s (12 hourly markets, 30-31 December, test from #computor-operator) |
| `clob.polymarket.com/markets/<condition id>`, field `winner` | first seen after 1 min 20 s, stable after 2 min 30 s (hourly market 18:00-19:00, 31 December). On nine 5- and 15-minute markets the same evening: first seen after 28 to 94 s, stable within 2 min 30 s |

This is a small test. It should be repeated on more hours before the switch.

The network first asks for an hour 5 minutes after it ends. If no valid answer arrives, that attempt times out after 2 minutes, and the network asks again 5 minutes after that, about 12 minutes after the end of the hour. It keeps trying for about 24 hours ([public_settings.h](https://github.com/qubic/core/blob/e2ae0766f10316e41ac8c41db5097be4294edfdc/src/public_settings.h#L165-L169)). At the first attempt the faster address already had the result in every market of this test. If it is late, it is not lost: the hour is stored a few minutes later, at the next attempt.

### Why the result, and not the Chainlink price
The first version of this proposal (18 December) suggested reading the Chainlink stream directly. That does not fit Qubic: it is a paid subscription, every user has their own credentials, and the terms do not allow redistributing the data, while here 676 computors would read it and write it to the network. The settled Polymarket result needs no subscription, and it is exactly what the market pays on.

### What would change if Option 1 wins
1. **Oracle machine:** a new "hourly outcome" query. For a given hour it returns up or down, read from the settled Polymarket market. It reads the faster address first and uses the other one as a check. Right after the end of the hour the faster address can still switch between "settled" and "not settled", so an answer counts only when a winner is set.
2. **Core:** for each new hour, the target comes from that outcome instead of the comparison of two Binance prices.
3. **The past year stays on Binance.** The current hourly series on Polymarket starts on 18 November 2026, so it cannot fill a full year.
4. **If the result is not there yet,** the oracle machine gives no answer, the attempt times out after 2 minutes, and the network asks again 5 minutes later, as it does today. Binance is used only if the result is still missing after a waiting time. Such an hour is flagged.
5. It starts at an epoch boundary that the core team announces, after testing.

What does **not** change: the networks, the mining, the scoring rule, the hourly rhythm, the 60-minute deadline before the end of each hour.

### For the core and oracle teams to decide
- How long to wait before the Binance fallback is used. Suggestion: 30 minutes after the end of the hour, which leaves room for about four attempts.
- The switch to the Binance fallback must be one rule for the whole network, so that all computors answer the same question.
- How the outcome is stored next to the hourly prices.

## Risks
- **A few minutes later.** When the first attempt finds no result, the hour is stored about 7 minutes later than today.
- **One external source.** Polymarket is a single company. Its API can be down, change its format, or be unreachable from some locations. The Binance fallback covers missing hours. Operators should test access from their servers before the switch.
- **Terms of use.** Polymarket's terms for automated use of its data should be confirmed before the switch.
- **Polymarket can change its rules.** Until mid-November 2026 its hourly BTC market settled on Binance. If the source changes again, the settled result still matches what the market pays.
- **A mixed year.** For some time the networks are scored on Binance hours and Polymarket hours together. The two differ only on small moves.

## Disclaimer
This proposal changes only where BPP9000 reads the hourly BTC result. It is not financial advice and says nothing about the accuracy of BPP9000.
