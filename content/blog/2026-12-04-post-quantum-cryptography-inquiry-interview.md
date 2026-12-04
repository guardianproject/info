---
title: "Believing the Unbelievable: Nathan Freitas on Post-Quantum Cryptography"
date: 2026-12-04
author: Guardian Project Team
categories:
  - News
  - Thoughts
tags:
  - post-quantum
  - cryptography
  - quantum
  - tor
  - orbot
  - onion routing
  - proofmode
  - threat modeling
  - free software
  - privacy
  - security
images: ["/images/pqc-inquiry-interview.jpg"]
---

*In 2025, our founder and director, Nathan Freitas, sat down with the [Post-Quantum Cryptography Inquiry](https://post-quantum-cryptography-inquiry.net/) to talk about forward secrecy, onion routing, and making sure no one gets left behind when the "post-crypto moment" arrives.*

[![Watch the interview: Believing the Unbelievable, Nathan Freitas on post-quantum cryptography](/images/pqc-interview-social-1200x675.png)](https://www.youtube.com/watch?v=22hW7B2xqZU)
<small>*[Watch the full interview on YouTube](https://www.youtube.com/watch?v=22hW7B2xqZU)*</small>

In June 2025, Nathan sat down in Boston, at the [Berkman Klein Center for Internet & Society at Harvard University](https://cyber.harvard.edu/), where he was a fellow about ten years ago, for an interview with the [Post-Quantum Cryptography Inquiry](https://post-quantum-cryptography-inquiry.net/). The Inquiry is a video survey of the science of cryptography in the face of the quantum computing threat. Its makers are interviewing experts in cryptography, quantum physics, mathematics and cybersecurity. Nathan was there as what he called "a builder, a practitioner". Harvard has many brilliant people who write papers and books and hold conferences, but "people shipping apps to millions of people in the world" are more rare.

The full interview runs about 45 minutes and is well worth watching. Below are some of the key themes, with timestamps, if you want to jump ahead.

## We Believe What Others Think Is Unbelievable

For fifteen years, Guardian Project has turned the usual "trickle-down" model of security technology upside down. We design for the threat model of a journalist, a human rights defender, or someone who might be targeted by a nation state, not for a business user. That means living, as Nathan put it, "in that boundary between real and theoretical all of the time" ([3:00](https://www.youtube.com/watch?v=22hW7B2xqZU&t=180s)):

> "What we do is we believe what others think is unbelievable. Someone will say, 'Hey, my phone is acting weird,' and other people might call that person paranoid, and immediately I'm like, 'Well, that could be this, this, this, or this.' It's like the Ghostbusters. We're ready to believe you."

Post-quantum work fits this mindset. We have long cared about forward secrecy: the question is not only whether something is encrypted today, but whether it will still be safe ten or twenty years from now. That matters for whistleblower data, for messages crossing mobile operator networks, and for evidence of war crimes that may need to hold up in court for decades.

The threats are also not only quantum. Nathan points to machine learning attacks on encrypted voice calls, which can make better guesses because "it knows it's a voice," and to Pegasus-style spyware and baseband exploits that "infect phones from the bottom up" ([4:00](https://www.youtube.com/watch?v=22hW7B2xqZU&t=240s)). Moving from PGP's single long-lived key to the Signal Protocol's double ratchet, which rotates keys all the time, was "one of those small steps to the future."

## NIST Is a Starting Point, Not a Finish Line

Asked about the NIST post-quantum algorithms, Nathan was glad to have "some established starting point," but cautious about treating the problem as solved ([6:15](https://www.youtube.com/watch?v=22hW7B2xqZU&t=375s)). The history of cryptography has plenty of moments where someone said "Yep, it's solved, this is good enough," and they were wrong.

Most of our effort is going into everything around the algorithms: making this practical. When the interview was recorded, we had just put out a release candidate of [Orbot](https://orbot.app), our Tor app for mobile, that supports post-quantum TLS when the network offers it. It was our first post-quantum release. Even so, we have to weigh the cost in compute and memory on real phones, because "if we go too far in the future, you degrade the performance today." Signal's approach, putting a post-quantum envelope around the encryption it already uses, also seems like a smart design to us.

## Upgrades Are Hard, and the Supply Chain Is Long

The hardest part of any cryptographic transition is the upgrade itself ([9:00](https://www.youtube.com/watch?v=22hW7B2xqZU&t=540s)). Open-source software depends on many other projects, some maintained and some not, and attacks keep moving down into the supply chain: "I can't break the endpoint. I might be able to infect one of the libraries."

Nathan compared how quickly different kinds of systems can change. Tor is run by a community of thousands of relay operators and serves tens of millions of clients, so upgrades roll out slowly unless someone "rings the red alert." Signal is run by one organization and can upgrade its stack overnight. Email is still struggling to get basic encryption between SMTP servers. The web is the hopeful case: [Let's Encrypt](https://letsencrypt.org/) moved us from HTTP to HTTPS remarkably fast. Nathan credits its success to campaigning and partnerships as much as technology, and suggests that the "PQ world" rollout will need the same kind of creativity.

At the bottom of the stack is hardware. Mobile networks layer 2G through 5G on top of each other, still have known weaknesses like SS7, and run on proprietary basebands that are hard to update. For those systems, the fix "will be based on the hardware upgrade cycle and not a patch."

## Onion Routing for Everything

One of Nathan's favorite pitches is that onion routing isn't just about "the darknet and whistleblowers" ([12:45](https://www.youtube.com/watch?v=22hW7B2xqZU&t=765s)):

> "Onion routing is about confidential, authenticated routing of internet packets... The internet started broken, without confidentiality or authentication."

He has made this case to the West Point Cyber Academy, Amazon Web Services and others. Internet of Things devices can be watched at the packet level, which can show what devices are in a home and when someone comes home and flips a light switch. Power grids keep getting attacked because they expose public IP addresses, "and then you add a post-quantum attack on top of that and... we're screwed."

Traffic analysis is not abstract for the people we support ([30:00](https://www.youtube.com/watch?v=22hW7B2xqZU&t=1800s)). Nathan described activists being deported from authoritarian states by officials who said, in effect, *we don't know what you're saying, but we know who you are talking to*. Confidential packet routing protects against that, "whether current crypto or post-quantum." He also described how his own phone, plugged in on the nightstand each night, becomes a [Snowflake proxy](https://snowflake.torproject.org/) for hundreds of people in Russia, Iran and China. It's the same idea behind our [Orbot Kindness Mode](/2025/11/13/kindness-mode-help-people-connect-to-tor-on-world-kindness-day/), and part of why he calls onion routing "a kind of vaccination for the internet."

## Layering, Hard Lines, and Safes Within Safes

If public key cryptography breaks, what do we fall back on? Nathan pointed out that symmetric cryptography is resilient to these attacks. He also described how [ProofMode](https://proofmode.org) already layers many things together: SHA-256 and SHA-512 hashes, PGP signatures, notarization on public ledgers, and [C2PA](https://c2pa.org/) content credentials using X.509 certificates ([22:30](https://www.youtube.com/watch?v=22hW7B2xqZU&t=1350s)). The same system could put a symmetric key, shared ahead of time with a trusted team, at its core.

That idea of building trust before you need it is also how we help at-risk organizations prepare. Some groups we have worked with didn't set up a backup, and when their usual systems were compromised, they had no safe way left to communicate. Others had a "hard line" ready and knew exactly when to "break glass" and switch over. As Nathan put it, all encryption is "just friction," and layering "safes within safes" makes every attack slower and more expensive.

## Holistic Threat Modeling

Nathan also talked about our two years of work with UNICEF on a holistic tech assessment framework for civil registration and vital statistics software: the systems that hold birth, death, marriage and vaccination records ([32:00](https://www.youtube.com/watch?v=22hW7B2xqZU&t=1920s)). We looked at code, dependencies and ciphers, and also at deployment documentation, data sovereignty laws, and how quickly each project fixed reported vulnerabilities. None of the projects had included genocide in their threat model, even though they held records about everyone in a population. "That's the kind of thinking that we need to do... and be ready to talk about these worst case scenarios."

## Ten or Twenty Years Is Not That Far Away

On timelines, Nathan doesn't sell fear, but he doesn't dismiss the risk either ([36:00](https://www.youtube.com/watch?v=22hW7B2xqZU&t=2160s)). He remembers when a one gigahertz machine at university felt like a supercomputer, and now "we all have it in our pocket many times over." With Guardian Project itself now fifteen years old, "just by saying it's 10 or 20 years doesn't mean it's that far away." We should be concerned, but not paralyzed, and look to fields like public health, from smoking bans to fast vaccine development, for examples of how breakthroughs can change what seemed impossible.

## No One Left Behind

The part of the interview closest to our mission comes at the end ([42:45](https://www.youtube.com/watch?v=22hW7B2xqZU&t=2565s)). Who gets the post-quantum upgrade? Is it only people who buy a new phone?

> "Or is it the person who's on the super old iPhone because they can't afford a new one? That sort of equity and access is important when we think about the countermeasures."

This is one reason we see [free and open-source software](/2026/05/12/why-free-libre-and-open-source-software-is-essential-for-internet-freedom/) as an ethical commitment. Nathan recalled working with the Tibetan exile community in North India, where pirated copies of Windows meant no updates and constant compromise. [GhostNet](https://en.wikipedia.org/wiki/GhostNet), the first major espionage botnet, was found on computers in His Holiness the Dalai Lama's office. Moving the community to Linux, Chromebooks or properly licensed Windows made a real difference. The same thinking about upgrade cycles, supply chains and equity has to guide the post-quantum transition, "to make sure that no one gets left behind when this happens."

## Watch, Share, and Get in Touch

Thank you to the Post-Quantum Cryptography Inquiry team for a thoughtful conversation, and for documenting the many perspectives on this transition. Please [watch the full interview](https://www.youtube.com/watch?v=22hW7B2xqZU) and share it. If you're working on post-quantum readiness for at-risk communities, open infrastructure, or onion routing in places it hasn't gone before, [reach out to us](https://guardianproject.info/contact/). We'd love to compare notes.
