# Day 1: Who's Home?

**Topic:** Windows user accounts, account types, Security event logs
**Tools:** Local Users and Groups, Event Viewer

## The scenario

McSkidy is back in her SOC but the town should be empty, and she has signs that someone else is on the Wareville Workstation. The job was to work out which account should not be there and lock it out.

## How I worked through it

**1. Who has access.** Local Users and Groups lists every account on the machine. Accounts do not disappear when people leave, so every one of them is a possible way in.

**2. Who are the admins.** Checked the Administrators group, since these accounts can do almost anything to the machine.

**3. Who is new.** In Event Viewer I filtered the Security log on Event ID 4720 (account created). Three accounts had been created. Two were made by a named staff member during working hours. One was made late at night by the built-in Administrator account, which a notice on the board said should only be used in emergencies.

![Event ID 4720: accounts created](images/1_4720.png)

**4. Who was active last night.** Filtered on Event ID 4624 (successful login) between the town emptying and McSkidy's morning login. The Logon Type on each event told the story:
- Type 5 (Service) at 2am, which matched the nightly backup job
- Type 10 (Remote) at 3am, someone connecting remotely in the middle of the night
- Type 2 (Local) at 8am, McSkidy at her desk

![Event ID 4624: remote login at 3am](images/4_type10.png)

**5. Checking the alibis.** The Notice Board and Mail explained most of the activity: a new intern, a staff member on holiday, and the IT lead who said she would be logging in remotely over the holidays. One account had no explanation at all.

**6. Locking them out.** Disabled the suspicious account from its properties. I disabled the wrong account first, a staff member who turned out to be on holiday with no logins in the window. That was a good reminder to check activity and alibis before acting, not just when an account was created.

![Disabling the wrong account first](images/5_wrong_account.png)

## In a real SOC

- **4720 and 4624 are two of the most useful Windows events.** In Sentinel the same checks become queries on the SecurityEvent table, for example:

  ```kql
  SecurityEvent
  | where EventID == 4720
  | project TimeGenerated, SubjectAccount, TargetAccount
  ```

  That shows every account created and who created it.
- **Logon Type matters as much as the login itself.** A remote logon (type 10) at 3am is very different from a service logon (type 5) on a schedule.
- **Built-in accounts should stay quiet.** Activity from the built-in Administrator is worth an alert on its own. The room hints the root cause was a weak password on that account, which is why these accounts should be disabled or have strong unique passwords.
- **Containment can hurt innocent users.** Disabling the wrong account locks out a real person, so confirm with the evidence before acting.

## Takeaway

Finding the intruder came down to two event IDs and asking whether each piece of activity had a reason behind it.