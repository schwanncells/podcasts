---
podcast: Unchained
date: 2026-12-02
source_transcript: data/podcasts/transcripts/Unchained/2026-12-02_The_Chopping_Block_Reacting_to_The_Altruists,_the_Lattice_Cryptography_Leak,_Leopold's_167-Page_Letter,_and_Will_AI_Kill_VC.md
---

# Unchained — "The Chopping Block: Reacting to The Altruists, the Lattice Cryptography Leak, Leopold's 167-Page Letter, and Will AI Kill VC?"

**Host:** Tarun (Gauntlet, "Giga Brain and Grand Poobah"), jokingly named host mid-episode; the show is a four-person panel. **Guests:** None. Panelists are Timber Tom (DeFi Maven and Master of Memes), Tarun (Gauntlet), Robert (crypto connoisseur and czar of Superstate), and Steve (head hype man at Dragonfly).

## TL;DR

- **The Altruists flopped on Netflix** — the show failed to crack the top 10 and drew under 1.4 million global views in its opening week. The panel found its depiction of FTX and Alameda inaccurate, with CZ portrayed as worse than Sam Bankman-Fried.
- **The "go all in" Kelly betting scene misreads the math** — the show has Sam and Caroline argue that going all in every day is "mathematically optimal." The panel called this obviously wrong and said the writers were "insulting the intelligence of the viewer."
- **A leaked MIT CSAIL agenda raised alarm** — an invite-only "Lattice Frontier Workshop" discussed "understanding the anthropic results." Charles Hoskinson posted a hash of a paper title, which was later brute-forced to "Quasi-Poly Quantum Algorithm for Ring LWE / Module LWE."
- **The lattice result is narrower than the rumors** — the paper reportedly still requires a quantum computer, its constants are "really terrible," and it does not affect RSA or ECDSA. The "factoring in P" rumor remains unconfirmed, and the panel said it could believe factoring is super-polynomial but sub-exponential.
- **Leopold's fund had a volatile year** — the leaked fifth investor letter from Situational Awareness shows a 65% net loss in Q3, but still up 88% year to date and about 500% since inception.
- **Leopold's predictions are aggressive** — he expects Anthropic to reach $780 billion in ARR by end of next year, labs combined to exceed a $1 trillion run rate, Claude to automate half of R&D by June next year, and 400-plus S&P names to go to zero. The panel found the real estate-to-zero argument hard to follow, though a steelman about location-based value was interesting.
- **AI could reshape venture capital** — the panel expects AI deal selection to improve, with Standard Capital's no-human-diligence model as an example. They predict a barbell: solo family offices on one end, large platforms on the other, and fees compressing toward "1 in 15" for indexers.

---

**The Altruists and the Myth of Go-All-In**

The panel had watched the Netflix series mostly through clips and social media reaction. The panel said Laura Shin's scathing review discouraged them from watching the full show. The panelists agreed the series took liberties and diverged from reality, and they were most critical of the craft: the acting was "quite mediocre," the story was made into a love story that the FTX people said they never witnessed, and the writers "just don't understand what's going on," as seen in $20,000 to $40,000 bets presented as Alameda's fund activity.

The CZ scene drew the sharpest reaction. In the show, CZ urges Sam to have Alameda front-run FTX customers, a suggestion the panel called "the most crazy Twilight Zone version of history" and inverse to CZ's actual position as a 20% FTX owner. The panel noted that the show's depiction of CZ as worse than Sam is probably the worst part of the series, and one panelist argued that the real story is "morally interesting, compelling," but the show chose "a very simple, untrue version." Their proposed fix was to embrace antiheroes rather than making every protagonist likable.

**The Lattice Cryptography Leak**

The panel's central crypto story began with a leaked agenda for an invite-only "Lattice Frontier Workshop" at MIT CSAIL. The attendees included Justin Thaler and Dan Bonet, both tied to a16z crypto, plus researchers from IBM, Stanford, and NUS. A panel originally titled "understanding the anthropic results" was later renamed, and "responsible non-disclosure" panels appeared on the agenda. The panel described this as the source of the rumors.

Charles Hoskinson posted an unsalted hash of a paper title, and people brute-forced it to "Quasi-Poly Quantum Algorithm for Ring LWE / Module LWE." The panel said this applies to post-quantum schemes including MLKEM, used by Signal and Cloudflare. Reportedly, the paper still requires a quantum computer, the constants are terrible, and the exponent is very large, so RSA and ECDSA are not broken. The panel said the factoring-in-P rumor, which Andrew Curran and then Scott Aaronson had floated, remains unproven. One panelist argued the result could be dismissed as a "nothing burger" if the labs had a bigger result, while another replied that "responsible non-disclosure" was a more accurate description than responsible disclosure.

The panel also discussed unconditional lower bounds. A matrix multiplication lower bound of 9/4 and the result that VNP is not equal to VP were both described as unconditional, which would make an unconditional cryptosystem secure in principle. Lattices are harder to analyze because their security model has more attack surfaces. The panel expected migrations to post-quantum algorithms, or simply larger keys if lower bounds emerge. Quantum key distribution, which relies on ring LWE, was flagged as the one concern they could not shrug off. A Polymarket on RSA-2048 breaking by the end of 2028 was priced at 15% with a few hundred thousand dollars in volume, which one panelist read as the market not buying the rumor.

On AI and cryptanalysis, the panel expected LLMs to be strong at implementation search. They predicted models would find SHA-1 implementations that leak preimage information, and said LLMs are good at "optimizing the shit out of the memory usage," citing a Wikipedia compression benchmark whose size reportedly halved in the last six months.

**Leopold's 167-Page Letter**

Situational Awareness's fifth investor letter leaked to the press. Net performance was down 65% in Q3, up 88% year to date, and about 500% since inception. The panel questioned whether the return was money-weighted, noting that subscriptions came in at different times, and they cited an unverified estimate of a loss figure. The panel also doubted that many people read a 167-page letter, though one panelist believed Leopold wrote it.

The forecasts drew the most discussion. Leopold believes Anthropic will reach $780 billion in ARR by the end of next year, the labs combined will exceed a $1 trillion run rate, 2027 will be a "3x normal progress year," and Claude will automate half of R&D by June next year and 95% by November, barring a ban on superintelligence. He also predicts NVIDIA cannot survive in its current form, more than 400 S&P names will go to zero, gold will go to zero because of asteroid mining, and real estate will go to zero. The panel found the real estate claim hard to understand, though a steelman was interesting: if people can work from anywhere, location-based value dominates, so "most goes to zero" while some locations go up. One panelist said the more plausible point was that the labor-city wage connection breaks, but service-sector jobs would still pay well.

**Will AI Kill VC?**

The panel discussed whether AI can replace venture capital's allocation role. One panelist said AIs are likely better at picking than humans, citing Robot Ventures, and another described a "central clearinghouse" where entrepreneurs submit deals. Standard Capital was offered as an example of a fund that does little human diligence, relying on data rooms and agents, and the panel warned this creates adverse selection, where too many crowded-in investors buy "lemons."

The panel expected a barbell market. Early-stage investing could move toward solo family offices and high-net-worth founders who made quick exits, such as those from the Anthropic IPO, while large platforms like Benchmark's new growth fund move up-market. They argued the access question determines fee pressure: a panelist said indexers currently get a lower fee than top managers (the transcript's fee figures are garbled, so exact numbers are unverified), and predicted the best funds would stay near 2-and-20 while indexers would pay closer to 1-in-15. The panel disagreed on whether VC was unbundling or becoming more bundled, with most arguing it has become more bundled over five years.
