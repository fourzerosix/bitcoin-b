# bitcoin-b

```
       ||   ||
       ||   ||
   _____________
    |           \
    |    ____    |
    |   |    |   |
    |   |____|   |
    |           /
    |    ____   \
    |   |    |   |
    |   |____|   |
    |            |
   _|___________/
       ||   ||
       ||   ||
```

> *Not your keys, not your coins.*

`bitcoin-b` draws the **Bitcoin ₿ symbol** in your terminal, stroke by stroke,
in ANSI gold. Eight stages. Sparks flying. Optional price crash. Optional moon.
Optional blockchain scroll. A meditation on money, math, and the audacity of
a pseudonymous cypherpunk who decided the whole banking system was optional.

A sibling project to [`cool-s`](https://github.com/fourzerosix/cool-s) and
[`anarchy-a`](https://github.com/fourzerosix/anarchy-a).

---

## Install

**From source:**
```bash
git clone https://github.com/fourzerosix/bitcoin-b.git
cd bitcoin-b && make && sudo make install
```

**Via pip:**
```bash
pip install bitcoin-b
bitcoin-b
```

**Via Docker:**
```bash
docker run --rm -it fourzerosix/bitcoin-b
```

---

## Usage

```
bitcoin-b [OPTIONS]

  -f                Fast mode (instant render)
  -d USECS          Per-pixel delay (default: 25000)
  -s SCALE          Scale 1-8 (default: 2, auto-fits)
  -r                Rainbow finale
  --hodl            HODL tagline (steady hands, number go up eventually)
  --moon            Symbol rockets upward off the screen
  --crash           Price crash: symbol falls apart under gravity
  --blockchain      Scrolling blockchain animation after draw
  --satoshi         Morse code SATOSHI tagline
  --fed             Draws the symbol then marks it
  --plain           No color
  -h, --help        Help
```

```bash
bitcoin-b                  # Full animated ₿
bitcoin-b --hodl           # Steady hands
bitcoin-b --crash          # Number go down (gravity applied)
bitcoin-b --moon           # Number go up (to the moon)
bitcoin-b --blockchain     # Scrolling chain of blocks
bitcoin-b --satoshi        # Satoshi lives
bitcoin-b -f -s 4          # Instant, large
bitcoin-b -d 50000 -r      # Slow + rainbow
```

---

## The Lore

### Part I: What is money, and why does anyone accept your pocket lint?

Before we get to Bitcoin, we need to talk about money. Not in the "here's how
to balance your checkbook" sense. In the "this is a philosophical concept that
humanity has been arguing about for six thousand years" sense.

Money is, at its core, a **shared fiction**. The dollar bill in your wallet is
a piece of cotton-linen blend worth approximately zero dollars as a physical
object. It is worth one dollar because the United States government says it is,
because laws require debts to be settled in it, because your landlord accepts it,
and -- most importantly -- because you believe that when you hand it to someone
they will also believe these things. It's turtles all the way down, and we've
all agreed not to look too closely.

This is not a new arrangement. The history of money is the history of humans
finding increasingly abstract ways to represent value, each more detached from
physical reality than the last, each working right up until it doesn't.

#### The three functions (economics class, abridged)

Economists describe money using three functions:

**Medium of exchange** -- avoids the "double coincidence of wants" problem in
barter. If you're a farmer with wheat and you want shoes, you need to find a
cobbler who wants wheat, at exactly the moment you both need things from each
other. Money lets you sell the wheat to anyone and buy shoes from anyone else.

**Store of value** -- holds purchasing power over time. A problem that has
plagued every currency ever created to varying degrees, because:
(a) governments keep printing more of it, and
(b) things change.

**Unit of account** -- a common measure. Pricing everything in terms of
everything else (how many shoes is a cow worth?) requires an astronomical
number of exchange rates. Money collapses this to one dimension.

Bitcoin is a reasonable store of value (if volatility doesn't kill you first),
a poor unit of account (nobody prices groceries in satoshis), and a passable
medium of exchange (better than it used to be, worse than Visa). Draw your
own conclusions. We are not financial advisors.

---

### Part II: Ancient money (a tour of currency through the ages)

#### Cowrie shells (circa 1200 BCE -- 20th century CE)

The most widely used currency in human history is not the dollar, not gold, not
even grain. It's a small gastropod mollusk shell: *Cypraea moneta*, the money
cowrie. Used as currency across Africa, South Asia, East Asia, and the Americas
for over three thousand years, cowrie shells had the properties that good money
needs: durable, portable, difficult to counterfeit (you can't grow them inland),
and scarce enough to be valuable without being so rare as to be useless.

The word "money" itself may trace back through the Latin *moneta* (the goddess
Juno Moneta, in whose temple Roman coins were minted) ultimately to *mana*, a
Polynesian concept of spiritual power also found in the cowrie-using Pacific
cultures. This is probably a coincidence. Probably.

The cowrie shell standard didn't end because of some financial crisis or policy
decision. It ended because Europeans showed up with shipfuls of the things.
The Royal African Company flooded West African markets with imported cowries
in the 17th and 18th centuries to purchase enslaved people, deliberately
creating hyperinflation in the local currency. This is possibly the earliest
example of deliberate currency manipulation as a geopolitical weapon, and it
is not a proud chapter.

#### Mesopotamian grain and silver (circa 3000 BCE)

The earliest written records of anything are Sumerian clay tablets, and a
remarkable number of them are receipts. "X barrels of barley delivered to
the temple of Inanna." "Y shekels of silver owed." The Sumerians were
running a sophisticated credit economy before they invented the wheel.

The shekel (from *sheqel*, meaning "to weigh") was originally a unit of
weight for silver -- approximately 8.33 grams. Not coins, but weighed
lumps. You'd bring your silver to a transaction, someone would weigh it,
and that was the price. The temple functioned as both religious authority
and central bank, maintaining weights and standards.

The Code of Hammurabi (circa 1754 BCE) includes detailed regulations on
interest rates, loan terms, and debt: grain loans charged 33% annual
interest, silver loans 20%. This was considered the *regulated* rate.
Before Hammurabi's code, lenders could charge whatever they wanted, which
they did, enthusiastically.

#### Chinese bronze coins and paper money (circa 1000 BCE -- 1455 CE)

China invented coins, then paper money, then hyperinflation, roughly in
that order. Bronze coins with holes through the center appeared during the
Zhou Dynasty, probably around 1000 BCE. The hole was practical: you could
string them together, which is how the Chinese denominated large amounts --
a "string of cash" was 1,000 coins, standardized enough to be the unit of
account for the entire economy.

Paper money arrived during the Tang Dynasty (618-907 CE) as "flying money"
(*fei qian*) -- essentially promissory notes allowing merchants to deposit
metal in one city and withdraw in another, avoiding the risk of transporting
heavy coin. The Song Dynasty (960-1279 CE) issued the first true government
paper money, the *jiaozi*, initially backed by iron coins and then by... nothing
in particular, at the government's pleasure.

The Yuan Dynasty (Kublai Khan's Mongol empire) pushed paper money aggressively,
prohibiting the use of gold and silver and demanding all trade be conducted in
government paper. Marco Polo was so impressed by this arrangement that he
dedicated several chapters to it, essentially introducing Europeans to the
concept of fiat currency. Then the Yuan government printed too much of it,
hyperinflation followed, and the Ming Dynasty that replaced them went back
to metal for a while. This story repeats itself in various forms throughout
monetary history.

#### Wampum (circa 1500s-1800s, North America)

Wampum -- cylindrical beads made from quahog clam shells, white and purple --
functioned as currency among Indigenous peoples of the northeastern North
American coast and became integrated into colonial trade during the 17th and
18th centuries. White beads were worth half as much as purple; ratios varied
by time and location.

The Massachusetts Bay Colony declared wampum legal tender in 1637. This worked
well until European colonists with metal drills began mass-producing wampum in
the 1640s, inflating the supply faster than the economy could absorb. By 1661,
Massachusetts demonetized it. This pattern -- colonial powers destroying local
currency systems through oversupply -- appears repeatedly in the history of
European expansion.

#### Salt (Roman Empire and beyond)

"Salary" comes from *salarium*, the Latin word for a soldier's allowance to buy
salt. Whether Roman soldiers were literally paid in salt is debated (the sources
are ambiguous), but salt was sufficiently important and portable that it
functioned as currency across Africa, China, and Europe for centuries. In
Ethiopia, blocks of salt called *amole* were used as currency into the 20th
century. In Mali, Timbuktu was a major trading hub precisely because it sat
at the intersection of salt routes from the Sahara and gold routes from the south.

#### Rai stones (Micronesia, ongoing)

The island of Yap in the Caroline Islands uses enormous limestone discs -- some
as large as four meters in diameter and weighing four tons -- as a form of
currency called *rai*. The stones are quarried on a different island (Palau,
about 400 km away) and transported by canoe. They're too large to move in
daily transactions, so ownership is tracked by oral record: the entire community
knows who owns which stone.

One particularly famous rai sank to the bottom of the ocean during transport
centuries ago. The community knows it's there. It's still considered valid
currency and still changes hands. This is essentially the blockchain: a
distributed ledger where everyone maintains the record of ownership, and the
physical token doesn't need to move (or even exist visibly) for the transaction
to be valid. Satoshi's innovation was doing this with math instead of collective
memory.

#### Medieval bills of exchange (Europe, circa 1300s-1700s)

The Medici banking family didn't invent the bill of exchange, but they
industrialized it. A merchant in Florence who needed to pay a supplier in
Bruges could deposit money with the local Medici agent and receive a *lettera
di cambio* -- a letter of exchange -- which the Bruges agent would honor.

This avoided: (a) the physical danger of transporting gold across bandit-infested
roads, (b) the Church's prohibition on usury (interest was hidden in the exchange
rate), and (c) the logistical nightmare of cross-border currency conversion.
It was, functionally, an early wire transfer. The Medici ran what was essentially
the first multinational banking network, and made themselves the most powerful
family in Europe as a result. Money has always flowed toward whoever builds the
infrastructure for it.

---

### Part III: The Halloween white paper (October 31, 2008)

On Halloween 2008, in the depths of the worst financial crisis since the Great
Depression, a message appeared on a cryptography mailing list from an address
registered to "Satoshi Nakamoto." The subject: "Bitcoin P2P e-cash paper."

*"A purely peer-to-peer version of electronic cash would allow online payments
to be sent directly from one party to another without going through a financial
institution."*

Nine pages. Thirty-one footnotes. No institutional affiliation. The timing was
not coincidental: Lehman Brothers had collapsed six weeks earlier. The US
government was in the process of spending $700 billion to bail out the banks
that had broken the economy. The genesis block -- mined on January 3, 2009 --
contained an embedded headline: *"The Times 03/Jan/2009 Chancellor on brink
of second bailout for banks."* A timestamp. A news headline. A statement of
intent. All in one.

#### The key technology

**Blockchain**: A distributed ledger where transactions are grouped into blocks,
each containing a cryptographic hash of the previous block. To tamper with any
historical transaction, you'd have to recompute every subsequent block while
simultaneously outpacing the entire rest of the network. At Bitcoin's scale,
this would require more energy than most countries produce.

**Proof of Work**: Miners repeatedly hash block data with a random nonce until
the result starts with enough zeros. This can't be faked or shortcut -- it
requires actual computation. The difficulty adjusts every 2,016 blocks to
target 10-minute block times. The energy expenditure is the security.

**The 21 million cap**: Hardcoded into the protocol. No government, no central
bank, no emergency can create more Bitcoin than the protocol allows. The supply
schedule is known in advance: approximately 19.7 million have been mined as of
2024, and the last Bitcoin won't be mined until around 2140.

**The halving**: Every 210,000 blocks (~4 years), the block reward halves. It
started at 50 BTC, fell to 25, then 12.5, then 6.25, and in April 2024 dropped
to 3.125 BTC. Eventually, miners will run entirely on transaction fees. Whether
this will sustain network security is one of the genuinely open questions in
cryptocurrency.

#### Who is Satoshi Nakamoto?

Nobody knows. The person or group behind the pseudonym published the white paper,
wrote the original software, mined the genesis block, corresponded with early
developers for two years, and then in April 2011 sent a farewell email and
vanished.

Satoshi's wallet holds approximately 1.1 million BTC, accumulated through early
mining. At peak prices this was worth around $70 billion. These coins have never
moved. If Satoshi is alive and has access to the keys, they are one of the
wealthiest people on Earth who has chosen to remain anonymous. If Satoshi is
dead, those coins are gone forever -- a monument to the one-way nature of
cryptographic key loss.

The candidates proposed over the years:

**Hal Finney** -- Cryptographer, cypherpunk, received the first Bitcoin
transaction (10 BTC) from Satoshi on January 12, 2009. Died of ALS in 2014.
Denied being Satoshi, which is what Satoshi would say. His wife has said he
wasn't Satoshi, which is what Satoshi's wife would say.

**Nick Szabo** -- Computer scientist who designed "bit gold," a conceptual
precursor to Bitcoin with almost identical properties. Has denied being Satoshi.
Linguistic analysis of both Szabo's writing and the Bitcoin white paper suggests
heavy overlap in phrasing and style.

**Craig Wright** -- Australian entrepreneur who has repeatedly claimed to be
Satoshi, producing increasingly elaborate (and widely disputed) evidence. UK
courts ruled in 2024 that he is not Satoshi Nakamoto. The community broadly
agrees with this assessment, often loudly.

**A group** -- Many researchers believe the technical breadth of Bitcoin
(cryptography, distributed systems, economics, game theory) suggests multiple
people. The "Satoshi" name is Japanese (roughly "wise" + "foundation"), which
some take as evidence of Japanese origin and others as evidence of deliberate
misdirection.

The mystery is, in its way, perfect. A system designed to not require trust in
individuals was created by someone who didn't trust us with their identity.

---

### Part IV: The cryptocurrency ecosystem (a field guide)

#### Bitcoin (2009)

The original. Digital gold. Store of value. Slow (7 transactions per second vs.
Visa's ~24,000), expensive (transaction fees spike during congestion), but
maximally decentralized and battle-tested. Has survived being declared dead
hundreds of times. The Lindy effect suggests that every year it survives makes
it more likely to survive another year. Counterarguments exist.

#### Ethereum (2015)

Vitalik Buterin's insight: what if the blockchain could run arbitrary code?
Ethereum introduced **smart contracts** -- programs stored on the blockchain
that execute automatically and irreversibly when conditions are met. This
enabled DeFi (lending, trading, yield farming), NFTs (unique digital ownership
tokens), DAOs (organizations governed by code), and a vast ecosystem of
financial instruments ranging from genuinely innovative to spectacular frauds.

Ethereum switched from proof-of-work to proof-of-stake in "The Merge" (September
2022), reducing its energy consumption by ~99.95%. Bitcoin has not done this and
the community is roughly as divided on whether it should as the US Congress is
on anything.

#### Stablecoins

Cryptocurrencies pegged to fiat (usually USD). USDT (Tether) and USDC are backed
by dollar reserves. Algorithmic stablecoins attempt to maintain the peg through
code -- TerraUSD/UST collapsed in May 2022, erasing approximately $40 billion
in value in under a week. The algorithm worked exactly as designed; the design
was catastrophically flawed. This is a meaningful distinction in engineering that
provides very little comfort to people who lost their savings.

#### The FTX collapse (2022)

Sam Bankman-Fried's exchange FTX was once valued at $32 billion, sponsored
major sports venues, ran Super Bowl ads, and was the favorite of institutional
investors who thought crypto had "matured." It emerged that FTX had been lending
customer funds to its sister trading firm Alameda Research, which had been losing
money. When this became public, customers tried to withdraw $6 billion in 72
hours. There wasn't $6 billion. SBF was arrested, tried, convicted on seven
counts of fraud and conspiracy, and sentenced to 25 years. FTX customers
recovered roughly 118 cents on the dollar through bankruptcy proceedings,
which is either remarkable or infuriating depending on how you measure things.

---

### Part V: The Federal Reserve (a snarky layman's guide to central banking)

Let's talk about the Fed. Not the way your economics professor talked about the
Fed. The way you'd talk about it after reading too much late-night Wikipedia
and realizing how strange the whole arrangement actually is.

#### What it is

The Federal Reserve System was created by the Federal Reserve Act of 1913,
following the Panic of 1907 -- a banking crisis triggered when a bunch of
bankers tried to corner the copper market, failed, and nearly took down the
entire US financial system. J.P. Morgan personally organized a bailout, which
embarrassed Congress sufficiently that they decided to create an institution
that could do that automatically in the future.

The Fed is technically neither fully public nor fully private. The twelve
regional Federal Reserve Banks are owned by their member commercial banks,
who receive dividends on their stock. The Board of Governors is a federal
agency, appointed by the President and confirmed by the Senate. This hybrid
structure was intentional -- designed to be insulated from day-to-day politics
while remaining nominally accountable to government. Whether this has worked
depends heavily on which era you're examining and who you ask.

The Fed's powers:
- **Sets the federal funds rate** -- the benchmark interest rate that cascades
  through the entire economy. When the Fed raises rates, mortgages get more
  expensive, businesses borrow less, the economy slows, inflation falls.
  When it cuts rates, the reverse. It is a single lever controlling an
  enormously complex system.
- **Controls the money supply** -- through open market operations (buying and
  selling US Treasury securities). Buying bonds injects money; selling
  absorbs it. "Quantitative easing" is buying bonds at scale to push money
  into the economy when the interest rate lever is already at zero.
- **Acts as lender of last resort** -- banks can borrow from the Fed's
  "discount window" when they can't borrow anywhere else. This backstop
  prevents bank runs from cascading into systemic collapse. Usually.

#### The conspiracy section (buckle up)

We're going to be clear: some of what follows is documented fact. Some is
well-sourced historical argument. Some is tin-foil-hat territory. We'll try
to label which is which, but this is the internet and you should verify
everything yourself.

**The creature from Jekyll Island** (mostly documented fact, disputed framing):
The Federal Reserve Act wasn't drafted in Congress. It was drafted in November
1910 at a secret meeting on Jekyll Island, Georgia, attended by Senator Nelson
Aldrich and representatives of the major New York banking houses: Morgan, Kuhn
Loeb, Rockefeller. They arrived separately, used first names only to avoid
recognition, and spent 10 days drafting what became the Federal Reserve Act.
This is documented. G. Edward Griffin's *The Creature from Jekyll Island*
(1994) argues this proves the Fed is a private banking cartel masquerading
as a public institution. Mainstream economists say it proves wealthy bankers
influenced legislation, which is not exactly news.

**"The Fed creates money from nothing"** (true but incomplete):
When the Fed buys Treasury bonds, it does so by crediting the seller's
account with numbers it creates electronically. There is no vault of money
that gets depleted. This sounds alarming ("they just make it up!") and is
technically accurate, but describes how all modern central banking works.
The relevant question is not whether money is "real" but whether creating
it produces more economic benefit than harm. Reasonable people disagree
about this across a wide range of specific circumstances.

**"The Fed is a private bank that charges the government interest"**
(significantly more complicated):
The Fed does receive interest on the bonds it holds. It also returns the
vast majority of its profits to the US Treasury -- about $109 billion in
2021, $78 billion in 2022 (lower because rates were rising and bond values
fell). The profit motive argument ignores the return-of-earnings mechanism.
The regional Fed banks' member commercial banks do receive dividends, capped
at 6% annually. This is a genuine conflict of interest worth noting.

**The Rothschild banking conspiracy** (this is where we depart from fact):
A significant current in anti-Fed literature involves claims about the
Rothschild family controlling global banking and by extension governments.
This is antisemitic conspiracy theory with a two-century history predating
the Federal Reserve by decades. The Rothschild family was a prominent 19th
century banking dynasty; the idea that they secretly control global finance
today is not supported by evidence and has been used to justify actual
violence. We mention it to name it clearly as what it is.

**Executive Order 11110** (disputed significance):
In June 1963, President Kennedy signed Executive Order 11110, authorizing the
Treasury to issue silver certificates. Some claim this was an attempt to bypass
the Federal Reserve and that it contributed to Kennedy's assassination five
months later. The order was never revoked -- it was superseded by later
legislation. Monetary historians generally view the EO as a minor technical
measure for managing the transition away from silver coinage rather than a
fundamental challenge to the Fed.

**Nixon's "temporary" closing of the gold window** (documented fact):
On August 15, 1971, Nixon announced that the United States would no longer
convert foreign-held dollars to gold at $35 per ounce. He said it was a
"temporary" measure. It was not temporary. The dollar has not been convertible
to gold since, and the "temporary" framing has been quietly retired. This
ended the Bretton Woods system, made the dollar a pure fiat currency, and
is arguably the most consequential economic policy decision of the 20th
century. It happened on a Sunday night to prevent immediate market reaction.
You'd think this would be more widely taught in schools.

**"Quantitative Easing is just money printing"** (mostly true, consequences disputed):
After 2008, the Fed purchased trillions of dollars in bonds through QE programs,
expanding its balance sheet from about $900 billion to over $4 trillion by 2015,
and to nearly $9 trillion by 2022. This injected enormous liquidity into the
financial system. Did it primarily benefit wealthy asset holders while doing
little for ordinary people? The data suggests yes -- asset prices rose
dramatically while wage growth remained sluggish. Whether this was an
inevitable consequence or a policy choice is genuinely contested by
serious economists, which tells you something about either the complexity
of the question or the discipline of economics.

**The "dual mandate" as selective enforcement**:
The Fed is legally mandated to pursue both maximum employment and price
stability. Critics (from multiple political directions) note that the
Fed appears to weight these asymmetrically: it moves aggressively to
combat inflation but more cautiously to reduce unemployment. Whether
this reflects genuine analysis or the class interests of the institutions
the Fed is structurally closest to is a legitimate debate that happens
mostly outside mainstream financial media.

#### What Bitcoin says about all this

Satoshi didn't publish a political manifesto alongside the white paper.
But the embedded headline in the genesis block, and the design choices
(fixed supply, no central authority, open source, pseudonymous) tell
you something about the problem the creator thought they were solving.

Bitcoin is, at minimum, an experiment in whether money can exist without
a central issuer. After fifteen years of being called a scam, a tulip
mania, rat poison, and a criminal's tool, it has a market cap larger than
most countries' GDP and is held by sovereign wealth funds, pension funds,
and a spot ETF approved by the SEC.

Whether this represents a genuine alternative to central banking or a
speculative asset that has been institutionalized into the very system
it was meant to circumvent is the question you're allowed to answer for
yourself, because we are not financial advisors.

---

### Part VI: The flags, explained

**`--hodl`** -- "HODL" originated in a December 2013 BitcoinTalk post titled
"I AM HODLING" by a user who was drunk and furious that the price was crashing
and wanted everyone to know he wasn't selling. The typo became the rallying cry
of the Bitcoin community and later a backronym: "Hold On for Dear Life." The
strategy has worked spectacularly over 10-year horizons. Over 2-year horizons
it has been catastrophic. This is Bitcoin in miniature.

**`--moon`** -- "To the moon" is the community's aspirational price target.
The distance to the moon is approximately 384,400 km. Bitcoin's all-time high
as of late 2024 is approximately $108,000. If one dollar equaled one meter,
Bitcoin would need to hit $384,400,000 to reach the moon. We're on our way.

**`--crash`** -- Bitcoin has lost more than 80% of its value at least four
separate times (2011, 2013-2015, 2018, 2022). Each time it subsequently
recovered and exceeded previous highs. The fifth crash has not happened yet
as of this writing. Whether this means the pattern will continue is
precisely the kind of question we are not qualified to answer.

**`--blockchain`** -- The blockchain is a linked list where each node
contains a cryptographic hash of the previous node. The genius is not
the data structure (which a CS sophomore could implement) but the
incentive system that makes honest participation more profitable than
cheating. Elegant. Genuinely elegant.

**`--satoshi`** -- `-- ... - --- ... .... ..` in international Morse
code spells SATOSHI. Hal Finney, who received the first Bitcoin transaction,
said in one of his last forum posts (typed laboriously as ALS had taken
away his ability to speak or move most of his body): "Bitcoin is not dead."
He's right so far.

**`--fed`** -- The Federal Reserve is 111 years old. Bitcoin is 16. We leave
the philosophical implications as an exercise for the user.

---

## How it works

### Construction stages

| Stage | What is drawn         | Color         |
|------:|-----------------------|---------------|
|     1 | Top serif strokes     | Bright yellow |
|     2 | Vertical stem         | Gold          |
|     3 | Top horizontal bar    | White         |
|     4 | Upper bump arc        | Bright cyan   |
|     5 | Middle horizontal bar | White         |
|     6 | Lower bump arc        | Bright yellow |
|     7 | Bottom horizontal bar | White         |
|     8 | Bottom serif strokes  | Bright yellow |

### The geometry

Square-pixel space (0..12 x 0..10), 2x column expansion for terminal aspect.
Bump arcs are parametric half-ellipses:
`x = x_stem + rx * sqrt(1 - ((y - cy) / ry)^2)`

Character at each row chosen from tangent slope: clean `\`, `/`, `-`, `|`
transitions around the curve. Same approach as `anarchy-a`'s circle.

---

## Installation

```bash
git clone https://github.com/fourzerosix/bitcoin-b.git
cd bitcoin-b && make && sudo make install
```

```bash
pip install bitcoin-b
```

```bash
docker run --rm -it fourzerosix/bitcoin-b
```

---

## Platform support

Linux, macOS, WSL -- full support. Needs VT100-compatible terminal.
Windows cmd.exe -- no.

---

## License

MIT -- see [LICENSE](LICENSE).

This software draws the Bitcoin symbol. It does not constitute financial advice.
Number can go down as well as up. DYOR. Not your keys, not your coins.
The Federal Reserve would like you to know this disclaimer is "temporary."

---

## Credits

- [Bitcoin white paper](https://bitcoin.org/bitcoin.pdf) -- Satoshi Nakamoto, 2008
- [Bitcoin -- Wikipedia](https://en.wikipedia.org/wiki/Bitcoin)
- [Cryptocurrency -- Wikipedia](https://en.wikipedia.org/wiki/Cryptocurrency)
- [Federal Reserve -- Wikipedia](https://en.wikipedia.org/wiki/Federal_Reserve)
- [Money -- Wikipedia](https://en.wikipedia.org/wiki/Money)
- [Currency -- Wikipedia](https://en.wikipedia.org/wiki/Currency)
- [Cowrie shell currency](https://en.wikipedia.org/wiki/Shell_money)
- [Rai stones of Yap](https://en.wikipedia.org/wiki/Rai_stones)
- [The Creature from Jekyll Island](https://en.wikipedia.org/wiki/The_Creature_from_Jekyll_Island) -- G. Edward Griffin, 1994
- [`cool-s`](https://github.com/fourzerosix/cool-s) and [`anarchy-a`](https://github.com/fourzerosix/anarchy-a)
