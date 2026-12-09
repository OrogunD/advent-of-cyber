# Day 2: Password Security

**Topic:** Weak vs strong passwords, attacker techniques, password managers, MFA
**Tools:** PassSec (three short challenge missions)

## The scenario

Attackers got into several elf accounts on SleighTrack because of passwords like `snowflake123` and `santa`. Before the team writes password training for the whole town, the job was to understand why those passwords failed and what actually makes one strong.

## How I worked through it

**The theory.** Weak passwords come from the same habits: keyboard walks like `qwerty`, dictionary words, personal details, and reuse. Attackers exploit these with brute force, dictionary attacks and credential stuffing. A strong password is long, unpredictable and used in only one place. Swapping letters for symbols (`P@ssw0rd!`) barely helps, because cracking tools try those swaps automatically.

**Mission 1: The Break-In.** This showed the order attackers actually work in: the famous-passwords list first, then dictionary words, then word plus year, then symbol swaps, and brute force only as a last resort. I then judged 20 passwords and scored 18. My two misses taught the most:
- `kX9!q` looked strong with mixed case, a number and a symbol, but at 5 characters brute force gets through it quickly. Meanwhile `zprmvqxutbnhskcw` is all lowercase but survives because it is long and random. Length beats complexity.
- `iloveyou` is longer, but it is on every common-passwords list, so it falls first.

**Mission 2: The Stalker's Notebook.** Playing a targeted attacker, I built guesses from public social media posts: pet names, birth years, cars, graduation years. I cracked two of three profiles. On the third I tried clever variations with symbols and missed the simplest guess, the person's own name plus a year from their profile. Attackers start with the obvious, and people overestimate how clever their password is.

**Mission 3: The Spare Key.** A pizza app's breach leaked one email and password pair. Reusing it on other sites got into two more accounts, which is credential stuffing in practice. The fix was a password manager, giving every account its own long random password, so a leak on one site only ever opens that one site.

## In a real SOC

- **Brute force and credential stuffing look different in logs.** Brute force and password spraying produce lots of failed logins (Event ID 4625 on Windows, failed sign-ins in Entra ID). Credential stuffing often succeeds first time because the password is correct, so the signs are context instead: a new location, an unfamiliar device or an odd time.
- **Banned password lists stop the Stalker's Notebook problem at the source.** Microsoft Entra Password Protection checks new passwords against a global list of weak passwords, and organisations can add their own terms such as the company name, products and local teams.
- **Leaked credential detection targets credential stuffing.** Entra ID Protection compares credentials found in breach dumps and paste sites against users' current passwords and flags matches as high risk.
- **Passwords are not enough on their own.** A phishing page can steal even a perfect password, which is why MFA matters. A stolen password without the second factor gets the attacker nowhere.

## Takeaway

Length and uniqueness do most of the work. Complexity is the finishing touch, not the foundation.