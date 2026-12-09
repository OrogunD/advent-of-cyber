# Day 3: Phishing

**Topic:** Phishing, social engineering, red flags in emails
**Tools:** Wareville Mail (inbox triage exercise)

## The scenario

Almost everyone in Wareville left town after one email promised a fully paid December off. McSkidy stayed because she spotted it as phishing. The job was to learn the signals she used, then triage a live inbox of 11 emails and call each one real or phishing.

## How I worked through it

**Why phishing works.** Phishing is social engineering. It goes after people rather than systems, by pulling on persuasion levers. The Wareville lure used three at once: authority (it claimed to come from the reader's employer), a tempting offer (a paid month off) and urgency (act before it disappears). AI has also removed the old giveaways, since attackers can now write thousands of clean, personalised variants in one campaign.

**The five red flags.**
1. The real sender address, not the display name, which anyone can set
2. Lookalike domains, like a capital I in place of a lowercase l, or extra words added to the real domain
3. Masked links, where the text says one thing and the destination is another, checked by hovering
4. Urgency and pressure
5. Generic greetings

Good spelling and grammar no longer prove an email is safe.

**Triaging the inbox.** I worked through all 11 emails in the same order each time: check the real sender address, hover the link, then judge the request. The first was a classic gift card scam. The display name said it was the CFO, but the address was a free outlook-mail account rather than the company domain, and it asked for gift cards and secrecy. Not every alarming email was fake, though. Some genuine messages were urgent and scary but came from the real domain with real links.

I got one wrong, and it was the one that mattered most. The last email was the "fully paid December off" message that emptied the town, and I called it legitimate. It looked like a normal message from Wareville, and the offer felt like the kind of thing an employer might send. That is exactly how it fooled everyone else. Checking the sender and the link first, before reading the story, is the habit that would have caught it.

## In a real SOC

- **The gift card email is business email compromise (BEC).** It has no malware and no link, just a request that looks like it comes from an executive, which is why it gets past filters and why the "verify through a second channel" rule matters most.
- **Sender checks go deeper than the address.** When triaging a reported email, an analyst reads the full headers, including SPF, DKIM and DMARC results, to see whether the sending server was allowed to send for that domain.
- **User reports are a detection source.** Every person who reports a suspicious email instead of clicking gives the SOC something to investigate and block for everyone else.
- **Awareness training works best when it shows the real signals.** At work I put together an awareness deck on ClickFix, a social engineering technique that tricks people into running commands themselves. The same principle applies here: people need to recognise the actual signals, not just hear "be careful".

## Takeaway

Verify the source, then the destination, then the request. The sender and the link give most scams away before the story gets a chance to persuade you.