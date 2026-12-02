---
podcast: Bits + Bips
date: 2026-12-01
source_transcript: data/podcasts/transcripts/Bits_+_Bips/2026-12-01_Why_Anthropic's_Lattice_Cryptography_Result_Doesn't_Threaten_Bitcoin_Yet.md
---

# Bits + Bips — "Why Anthropic's Lattice Cryptography Result Doesn't Threaten Bitcoin Yet"

**Host:** Austin Campbell (introduced as "high scholar of Zero Knowledge Group"). **Co-hosts:** Rahm Alawalia (introduced as "Maester of Wealth, Leader of Lumida"); Chris Perkins (introduced as "golden hand of Franklin Crypto"). **Guests:** None. The captions may mis-transcribe these introductory titles and names.

## TL;DR

- **The Anthropic result targets lattice-based post-quantum schemes, not RSA or the curves securing Bitcoin and Ethereum** — the hosts say the paper, captioned as "quasipolomial quantum algorithms for integral latises," is a post-quantum cryptography result, not an attack on RSA or elliptic curve cryptography.
- **The RSA rumor spread on secondhand posts** — Alex Thorne traced it to vague posts starting November 15, and as of the discussion there was "still zero public evidence for any of it."
- **Expert readers call the result significant but not an immediate threat** — Nadim Koves, who said he read the paper, called it "very significant" and said it does not concern RSA; Adam Back said neither outcome is likely to impact SHA-256 or elliptic curve cryptography.
- **The 2030 migration target may need to move up** — Perkins notes NIST's 2024 guidance set 2030 for migrating critical systems, and argues that target should now be "bumped up, you know, to now" in light of the AI results.
- **"Crypto agility" is the call to action** — Perkins cites about $500 trillion in assets protected by public-key encryption and argues AI agents should monitor and patch the attack surface, with crypto's concentration of cryptographers positioned to lead.
- **Harvest now, decrypt later is the underappreciated risk** — the hosts argue adversaries collecting encrypted traffic today could decrypt it once computing power improves, which may require rethinking what gets transmitted electronically at all.
- **Bitcoin's lag reflects sentiment and institutional process, not the lattice result** — Bitcoin is down about 20% in November while the S&P 500 rose 5.6% and the Nasdaq 6.7%; Rahm Alawalia says Bitcoin now relates to "animal spirits, policy, momentum, attention" rather than inflation.

---

**Rumors, Verification, and What Has Been Disclosed**

Austin Campbell opens by noting that for about two weeks rumors had circulated that an AI lab had broken a major cryptographic scheme, with some claiming RSA-2048, some elliptic curve cryptography, and some lattice-based schemes. The hosts say the verified news is narrower: a real Anthropic cryptanalysis result targeting lattice-based post-quantum schemes, which Campbell says appears to be titled along the lines of a quasi-polynomial quantum algorithms paper on integral lattices. Campbell says Andrew Curran's "Nothing is safe. Everything will be cracked" and Elon Musk's repetition of the RSA rumor, which Musk said he had heard "from a few people," both circulated without evidence. The hosts also say the rumor gained traction after an Anthropic-linked claim that Claude helped prove a conjecture unsolved for 167 years; the captions render the conjecture garbled, most likely the Riemann hypothesis. Scott Aaronson, as the captions render his name, wrote that the breakthrough "will not lead to imminent danger for any currently deployed crypto systems." Campbell cautions that the hosts do not know whether OpenAI, Google, or other frontier labs hold comparable results, and notes that Google DeepMind had recently published cryptography work.

**Crypto Agility and the Post-Quantum Timeline**

Chris Perkins describes the moment as "very exciting" and "very scary" at once, noting that lattice schemes were among those NIST recommended in 2024. He says he does not see an imminent threat, but argues the industry must adopt "crypto agility," with AI agents continuously monitoring and patching what he calls a massive attack surface. Rahm Alawalia says SHA-256 is paired with the lattice framework that governments, hyperscalers, and the cryptography community are adopting, so that one can cover for the other if it fails, and that the industry has roughly 10 to 20 years to find replacements. A co-host pushes back on that range, arguing AI is accelerating quantum hardware and software and the timeline may be shorter. The hosts agree that quantum decryption of SHA-256 is far off, since it requires quantum hardware well beyond current qubit counts, but differ on how much margin to assume.

Austin Campbell frames the core issue as nonlinearity. A neutral betting market on whether SHA-256 breaks within ten years would have been close to zero five years ago, and AI-driven mathematical results have raised the odds of an unexpected breakthrough that could arrive abruptly. He says the financial system is poorly set up to absorb such a shock, and that the current sentiment swings reflect the "unknown quadrant" of Donald Rumsfeld's four boxes.

**Harvest Now, Decrypt Later**

A co-host raises the risk that adversaries collect large volumes of internet traffic today and decrypt it once computing power improves, asking how people would feel about most of their transmissions over the last 20 years becoming public. The hosts agree this is "harvest now decrypt later," already used by threat actors and governments, and argue it may require rethinking what information gets transmitted electronically at all. One co-host jokes that serious conversations may need to return to in-person lunches.

**Hacks, Social Engineering, and the Internet's Architecture**

The hosts discuss reported breaches of an unclassified CIA/ODNI system, Treasury's FinCEN (which handles suspicious activity reports for banks, captioned as "Fininsen"), and the Air Force's Cloud One platform, along with a rumored Pentagon personnel breach affecting about 2.7 million people. Rahm Alawalia argues the frequency of government hacks may not have risen, only the disclosure, since security has become a dominant news topic. Perkins contends that the internet "as it was designed is just not working," and calls for AI-driven hardening and better compartmentalization, accepting the efficiency trade-off. A co-host argues the internet was built on the optimistic assumption that most traffic is valid, and that AI and nation-state threat actors may force a shift to a default "I don't trust you" framework, which would slow the network. Another co-host counters that this describes crypto's trustless, permissionless design, though a third argues crypto has not offered answers people accept, such as whitelisting. The hosts agree social engineering using AI avatars is now the larger practical threat, and Campbell calls it "the number one threat" to losing assets online.

**Speculation About Frontier Labs and Regulatory Motives**

Rahm Alawalia suggests the AI labs seek relevance by inserting themselves into each day's dominant issue, with cybersecurity now, biology likely next, and earlier the Anthropic–Department of War dispute. He points to Dario Amodei's call for more regulation and a slowdown as a possible attempt to slow competitors, while saying he respects Anthropic's technical team. Another host says he understands why Amodei would want this but not why others might. The hosts treat these motives as speculation.

**Bitcoin's Lag and the Institutional Hurdle**

Austin Campbell notes that Bitcoin did not participate in the rally: it is down about 20% in November, while headline PCE came in at 3.8% year-over-year and core at 3.3%, markets are fully pricing a Fed hike the following week, and the S&P 500 and Nasdaq rose 5.6% and 6.7%. Rahm Alawalia says Bitcoin is very oversold, at levels not seen since April of last year, but that investors face a choice between Bitcoin and AI-linked equities that can grow with earnings, and he expects rallies to be sold. Chris Perkins argues that retail trades on memes and momentum, while institutions move methodically. He says investment committees will ask about encryption risk, even if it is FUD, which adds time to institutional adoption but is a "speed bump" rather than a barrier, and that clearer regulatory transparency is helping institutions evaluate tokens on fundamentals.

**Why Agents Might Not Use Cards, and Who Wins**

A co-host asks why AI agents would not simply use credit cards, since a ruthless optimizer could max out whichever card pays the highest rewards. The hosts argue that agents would erode margins built on consumer inattention, such as rewards programs and bank deposit rates, making consumers the winners. They argue that scarce physical goods and choke points, such as surgeons or Manhattan real estate, may gain relative value. Vanguard is named as a potential beneficiary because agents may favor its simple funds with fees that do not change. The hosts also predict that policymakers may need quasi-circuit breakers to prevent runs caused by hyper-optimizing agents. On stablecoins, a co-host argues that Circle's profitability comes from interest on reserves, calling Circle "T bills with the technology multiple."

**Venture Capital, Tokens, and Where Value Accrues**

The hosts debate whether AI is crowding out crypto venture. One host says the money is flowing to AI and that crypto has become "like Antarctica," while another argues that nearly every founder now uses AI and that some crypto funds still raised capital. Both sides agree tokens are wrappers whose value comes from the underlying asset, though one host cites the "fat protocol" thesis that value accrues to the underlying network, and a co-host argues it accrues to the application layer. One host argues the valuation case has moved toward hardware, defense, energy, and physically scarce assets, and that Nvidia faces margin pressure from competitors, citing prominent VC Vinod Khosla (captioned "Venode Kosla"). The hosts criticize a letter by Leopold that they say argued real estate and gold would go to zero, calling those claims nonsensical.
