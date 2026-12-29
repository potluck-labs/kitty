# Recording Transactions in Telegram

The MVP records Transactions with commands. A later release switches to "line, then card". This file lists the rules the MVP bot follows so that the switch changes only the bot.

Decided in [How recording an Expense feels in Telegram](https://github.com/potluck-labs/kitty/issues/12). The prototype with all four variants is `prototypes/telegram-recording/index.html` on the branch `prototype/telegram-recording`. Open it in a browser.

## MVP: commands

- One command per kind: `/expense`, `/transfer`, `/income`, `/loan`, and `/settle`.
- A command has fixed arguments and `key:value` options, for example `/expense 36.90 groceries at:lidl from:bank`.
- The bot saves at once and replies with a receipt.
- A command it can't read gets a usage reply, and the User sends the command again.
- The bot keeps no draft. The `Idempotency-Key` is `tg:<chat_id>:<message_id>`.
- In groups, usage replies and help text name the bot, as in `/expense@kitty_bot 36.90 groceries at:lidl from:bank`. With privacy mode on, a plain `/expense` reaches the bot only if it was the last bot to post in the group (ADR 0008).

The exact grammar and its defaults are decided in [Command grammar and defaults for recording in the MVP](https://github.com/potluck-labs/kitty/issues/26).

## MVP command grammar

### Commands

Fixed arguments come first, in order. Options follow in any order. An option's value runs until the next `key:` or the end of the line, so `at:Pizza Hut from:bank` works. `note:` comes last, because it takes the rest of the line. Option keys ignore case. A key is letters followed by `:`, so in `on:20.11 18:30` the `18:30` stays part of the value. An unknown key made only of letters is a problem, and the usage reply lists the keys. In groups, both `/expense` and `/expense@kitty_bot` work.

| Command | Fixed arguments | Options |
|---|---|---|
| `/expense` | `<amount> <category>` | `at:`, `by:`, `from:`, `split:`, `in:`, `on:`, `note:` |
| `/transfer` | `<amount> <from-account> <to-account>` | `on:`, `note:` |
| `/income` | `<amount> [account]` | `on:`, `note:` |
| `/loan` | `<amount> <borrower>` | `by:`, `from:`, `into:`, `in:`, `on:`, `note:` |
| `/settle` | `<amount> <payee> [shared\|loan]` | `by:`, `from:`, `into:`, `in:`, `on:`, `note:` |

- `at:` is the Merchant, free text stored as typed.
- `by:` is the Member whose money moved: the Payer of an Expense, the lender of a Loan, or the payer of a Settlement. It defaults to the sender. With `by:`, a Member can record that someone else paid, for example `/loan 50 me by:@ana` for "Ana lent me 50".
- `from:` names one of the sender's own Accounts, and it is allowed only when `by:` is the sender. Only the Payer picks their own Account.
- `into:` names the sender's own Account that received the money. It is allowed only when the sender is the borrower of a Loan or the payee of a Settlement. So each side picks only their own Account: the giver with `from:`, the receiver with `into:`. The word is `into`, not `to`, because "lent 50 to ben" names a person (rule 8).
- `in:` names a Group.
- `on:` is the date the Transaction happened, with an optional time. See "Dates" below.
- `note:` is a Note of up to about 200 characters.

### Amounts

- The decimal mark is `.` or `,`, followed by one or two digits: `36.90`, `36,90`, `36`.
- An optional `€` may come before or after the amount.
- There are no thousands separators. `1,000` and `1.000` get a usage reply that says to write `1000`.
- The amount must be above zero.

### Names

- A Category, Account, or Group is named by its name, matched on its letters and digits only, in any script, ignoring case and accents. So `eatingout`, `eating-out`, and `Eating_Out` all match "Eating out". A name with spaces is typed without them or with `-`, because a space ends an argument.
- An exact match wins. Otherwise a prefix that matches exactly one item wins, so `eat` works.
- A Member is named by their Telegram @username, by a tap-to-mention for people with no username, or by their full name, matched the same way. A prefix never selects a Member, because a wrong match puts a Share or a Loan on the wrong person. `me` is the sender. The Member must be in the Group the command goes to.
- Where names must be unique, as for Members, Accounts, and Categories, Kitty compares them the way matching reads them. So "Jo-Ann" can't be added while "Joann" exists, because both read as `joann`.
- Untracked money is never matched as an Account. `/transfer`, `/income`, `from:`, and `into:` can't name it, and naming it is a problem (ADR 0012).
- Zero matches, or two or more, is a problem. The usage reply lists the candidates.
- A Category must already exist in the Group the command goes to. An unknown name gets a problem with the closest candidates and a pointer to `/category new`, and the bot never creates it.

### Splits

- With no `split:`, every Member of the Group shares equally.
- `split:@ana,@ben` is equal between the Members listed.
- `split:@ana=20,@ben=16.90` gives exact amounts, which must add up to the amount.
- `split:@ana=60%,@ben=40%` gives whole-number percentages, which must add up to 100.
- Mixing amounts and percentages, or listing one Member twice, is a problem. The Payer is never added on their own.

### Dates

Decided in [Dates and time zones for Transactions and statistics](https://github.com/potluck-labs/kitty/issues/43). The Transaction date is fixed when it is written (ADR 0014).

- Without `on:`, the Transaction happened when the Telegram message was sent. So a command that reaches the bot late, such as after downtime, keeps the right time.
- `on:` accepts these values:
  - `today` and `yesterday`
  - `2026-11-20`
  - `20.11.2026`, `20.11.`, and `20.11`
  - `20/11/2026` and `20/11`
- An optional time can follow the date, as in `on:20.11 18:30`. The time goes inside `on:` because `at:` is the Merchant. A date with no time gets 12:00 in the sender's time zone. The time matters only for the opening check in ADR 0012, on the day an Account opens.
- A date with no year takes the current year, or last year if that date would be in the future.
- The day always comes before the month. Month-first dates are never accepted.
- A date or time after now, in the sender's time zone, is a problem with a usage reply. Any past date is allowed.
- The bot turns `on:` into a timestamp with the sender's time zone, which it reads from the directory. The backend fixes the Transaction date from that zone when it writes the revision. `/timezone` sets the zone (see "Dates and time zones" below).
- Receipts and Notifications always show the date as `20 Nov 2026`, including after an edit, and never show a time.

### Defaults

- **Account**: the sender's own side, paying or receiving, uses their Default Account unless `from:` or `into:` names another. Income goes into the sender's Default Account unless the command names another. A User with no Account yet has no Default Account. Their own side then uses their Untracked money, and Income gets a problem that asks them to make an Account first. Another Member's side, such as a Payer named with `by:` or the receiver of a Loan or Settlement, goes to that Member's Untracked money. That Member moves it to one of their Accounts by an edit, with `from:` if they paid or `into:` if they received (ADR 0012).
- **Group in a group chat**: always the Group linked to the chat. An `in:` naming another Group is a problem that points to the private chat. A chat with no linked Group gets a reply asking someone to link it.
- **Group in a private chat**: `in:` wins. Without it, the Group is the one of the sender's Groups that holds every Member the command names (`split:`, `by:`, the borrower, or the payee). If no other Member is named, it is the sender's Personal Group. Zero or two or more matching Groups is a problem that lists the candidates.
- **Settlement balance**: without `shared` or `loan`, the bot reads the balances between the two Members and counts only what the payer owes the payee. The receipt always says which balance it used.
  - If the payer owes the payee on one balance, the bot uses it.
  - If the payer owes on both, it is a problem. The reply shows both amounts and asks for `shared` or `loan`.
  - If the payer owes on neither, it is a problem, because the Settlement would make the payee owe the payer, or owe them more. If the payee already owes the payer, the reply shows the command the other way around, such as `/settle 20 me by:@ana`. A Member who means to pay ahead names `shared` or `loan`.

### Chat rules

- `/transfer` and `/income` in a group chat record nothing. The bot replies with an "Open private chat" button.
- A receipt in a group chat leaves out the Account, because other Members never see a Member's Accounts. When the sender is on a side of the money, they get a private line. This covers Loans and Settlements too. The line says "Paid from your Bank" if they paid or lent the money, and "Received into your Bank" if they received it. The Default Account gets "(default)" after its name, as in "Paid from your Cash (default)". When another Member's money moved, that Member gets a Notification that it went to their Untracked money, and it lets them pick an Account. A receipt in the private chat names the Account.
- Command menus differ by chat type. In private chats: `/expense /transfer /income /loan /settle /balance /stats /group /member /category /account /timezone /help /privacy /export /erase`. In group chats: `/expense /loan /settle /balance /stats /group /member /category /help`.

### Edit and Delete

Every receipt has Edit and Delete buttons, and they stay for good. The backend checks the presser's rights and the current revision on every press. A press by someone who may not change the Transaction gets a popup only they see.

- **Edit**: the bot replies with the Transaction written out as a command the User can tap to copy, and asks for a reply with the corrected command.
  - The written-out command gives the same Transaction when it is sent back unchanged. It always includes `by:` and `in:` where the kind has them. A reply without `by:` means the sender, as when recording, so an edit by Ben would make Ben the Payer of Ana's Expense.
  - An edit never moves a Transaction to another Group. `in:` in a reply must name the Transaction's own Group, and any other Group is a problem. A reply without `in:` keeps the Group.
  - The written-out command leaves out `split:` only when the Split is equal between exactly the current Members. If Dan joined Flat 3B after the Expense, the command lists the three old Members, so he doesn't get a Share by accident.
  - The written-out command never includes `from:` or `into:`, so a group chat never sees a Member's Account. A Transfer is the only kind whose written-out command names Accounts, because they are required. A reply that leaves the Account out keeps the Account each Member had, as long as that Member's side is unchanged (as decided in [Who may record, edit, or delete a Transaction](https://github.com/potluck-labs/kitty/issues/22)). A reply that names one changes it, under the same rules as when recording.
  - The written-out command never includes `on:`. A reply without `on:` keeps the date and time. A reply with `on:` re-dates the Transaction in the replier's time zone.
  - The last line of the bot's message is a reference. It holds the Transaction id, the revision, and the message id of the receipt. The bot reads them back from the replied-to message, so it stores nothing between the press and the reply. It reads only the last line, and only in a message it sent itself, because the lines above it can hold a Merchant or a Note that someone typed to look like a reference.
  - The bot's message uses Telegram's ForceReply, set to selective, so the reply box opens for the presser only. A reply to that message is an edit. The same command sent without the reply records a new Transaction.
  - Apart from the Accounts, the date, and the Group it keeps, the reply replaces the whole Transaction as a new revision, sent with `If-Match`. It must be the same kind of Transaction. The reply is a new message, so it has its own `Idempotency-Key`. The bot edits the original receipt to show the new revision.
- **Delete**: the receipt changes in place to "Delete this? Yes / No". Yes changes it to "Deleted: …" with no buttons.

### Examples

Ana is in three Groups: Personal, Flat 3B (with Ben and Cara), and Lisbon trip (with Ben). Her Accounts are Cash, her Default Account, and Bank. A Telegram username is written `@ana`.

**Expense, in the Flat 3B group chat**

| Command | What it records |
|---|---|
| `/expense@kitty_bot 36.90 groceries at:lidl` | Ana paid €36.90 from Cash. The Category is Groceries and the Merchant is Lidl. Ana, Ben, and Cara each have a €12.30 Share. |
| `/expense 36,90 groceries at:lidl` | The same Expense. A decimal comma works, and so does a plain `/expense` when the bot reaches it. |
| `/expense 36.90 groceries at:lidl from:bank` | The same Expense, paid from Bank. The group receipt leaves out the Account, and Ana gets "Paid from your Bank" privately. |
| `/expense 36.90 eat at:Pizza Hut` | "eat" is a prefix that matches only Eating out. The Merchant "Pizza Hut" has a space, which works because a value runs until the next `key:`. |
| `/expense 36.90 groceries by:@ben` | Ana records that Ben paid. The money comes from Ben's Untracked money. Ben gets a Notification and moves it to one of his Accounts by an edit. Only Ben picks his Account. |
| `/expense 8 groceries split:@ben,@cara` | Ana paid €8. Ben and Cara each have a €4 Share, and Ana has none. |
| `/expense 36.90 groceries split:@ana=20,@ben=16.90` | Exact amounts: Ana has €20 and Ben has €16.90. |
| `/expense 50 utilities split:@ana=60%,@ben=40%` | Percentages: Ana has €30 and Ben has €20. |
| `/expense 12 household note:light bulbs for the hall` | An Expense with a Note. |

**Expense, in Ana's private chat**

| Command | Group |
|---|---|
| `/expense 4.50 eating-out` | Personal, because no other Member is named. |
| `/expense 36.90 groceries in:flat3b` | Flat 3B, named with `in:`. |
| `/expense 20 eating-out split:@ana,@cara` | Flat 3B, the only Group Ana shares with Cara. |
| `/expense 20 eating-out split:@ana,@ben` | A problem: Ana shares both Flat 3B and Lisbon trip with Ben. The usage reply lists both Groups. |
| `/expense 20 eating-out split:@ana,@ben in:lisbon` | Lisbon trip. |

**Transfer and Income, in Ana's private chat only**

| Command | What it records |
|---|---|
| `/transfer 200 bank cash` | €200 from Bank to Cash. |
| `/transfer 200 bank cash note:for the market` | The same Transfer, with a Note. |
| `/income 2400 bank note:salary november` | €2,400 into Bank, with the Note "salary november". |
| `/income 50` | €50 into Cash, the Default Account. |

In a group chat, `/transfer` and `/income` record nothing. The bot replies with an "Open private chat" button.

**Loan**

| Command | What it records |
|---|---|
| `/loan 50 @ben` | In the Flat 3B group chat: Ana lent Ben €50 from Cash. The money goes to Ben's Untracked money until he picks an Account. |
| `/loan 50 @ben from:bank` | The same Loan, from Bank. |
| `/loan 50 me by:@ana` | Sent by Ben: Ana lent Ben €50. The money comes from Ana's Untracked money and goes to Ben's Default Account. |
| `/loan 50 me by:@ana into:bank` | The same Loan, into Ben's Bank. |
| `/loan 50 @ben by:@ana in:flat3b into:bank` | Ben's Edit reply on Ana's `/loan 50 @ben`, sent from the Notification in his private chat: the €50 moves from his Untracked money to his Bank. |
| `/loan 50 @cara` | In Ana's private chat: the Loan goes to Flat 3B, the only Group Ana shares with Cara. |
| `/loan 50 @ben in:lisbon` | In Ana's private chat: the Loan goes to Lisbon trip. Without `in:`, it is a problem, because Ana shares two Groups with Ben. |

**Settlement**

| Command | What it records |
|---|---|
| `/settle 23.40 @ana shared` | Sent by Ben: Ben paid Ana €23.40 from his Default Account, against the Shared balance. The money goes to Ana's Untracked money. |
| `/settle 23.40 @ana` | The same, if Ben owes Ana on the Shared balance only. If he owes her on both balances, the bot sends a problem that shows both amounts and asks for `shared` or `loan`. |
| `/settle 50 @ana loan from:bank` | Sent by Ben: Ben paid Ana €50 from Bank, against the Loan balance. The money goes to Ana's Untracked money. |
| `/settle 23.40 me shared by:@ben` | Sent by Ana: Ana records that Ben paid her. The money comes from Ben's Untracked money and goes to Ana's Default Account. |
| `/settle 23.40 me shared by:@ben into:bank` | The same, into Ana's Bank. |
| `/settle 15 @cara shared in:flat3b` | In Ana's private chat: Ana paid Cara €15 in Flat 3B. The money goes to Cara's Untracked money. |

**Usage replies**

| Command | Reply |
|---|---|
| `/expense groceries 8` | The fixed arguments are in the wrong order. The usage reply shows `/expense@kitty_bot <amount> <category> [at:] [by:] [from:] [split:] [in:] [on:] [note:]` and an example with `on:20.11 18:30`. |
| `/expense 1,000 rent` | The amount is ambiguous. The reply says to write `1000`. |
| `/expense 36.90 lunch` | No Category is named "lunch". The reply lists the closest Categories and suggests `/category new lunch`. |
| `/expense 36.90 groceries by:@ben from:bank` | `from:` is allowed only when the sender is the Payer. |
| `/expense 36.90 groceries split:@ana=20,@ben=50%` | Amounts and percentages are mixed. |
| `/expense 36.90 groceries in:lisbon` | Sent in the Flat 3B group chat: this chat records for Flat 3B, so the reply points to the private chat. |
| `/expense 36.90 groceries from:untracked` | Untracked money can't be picked. The reply lists Ana's Accounts. |
| `/income 50 untracked` | Income can't go into Untracked money. |
| `/loan 50 @ben into:bank` | Sent by Ana: `into:` is allowed only when the sender received the money. |
| `/loan 50 jo` | Sent when the Group has Jonas but no "Jo": a prefix never selects a Member. The reply lists the closest Members. |
| `/settle 20 @ana` | Sent by Ben when he owes Ana nothing: the Settlement would make Ana owe Ben, or owe him more. If Ana already owes Ben, the reply shows `/settle 20 me by:@ana`. |
| `/expense 12 groceries when:yesterday` | `when:` is not a key. The reply lists the keys. |

**Dates, in Ana's private chat**

Ana's time zone is Europe/Berlin. It is 20 Nov 2026, 15:00 in Berlin.

| Command | What it records |
|---|---|
| `/expense 12 groceries` | It happened now. The receipt shows 20 Nov 2026. |
| `/expense 12 groceries on:yesterday` | 19 Nov 2026, at 12:00 Berlin time. |
| `/expense 12 groceries on:2026-11-02` | 2 Nov 2026. `on:02.11`, `on:02.11.`, and `on:02/11/2026` record the same date. |
| `/expense 12 groceries on:18.11 18:30` | 18 Nov 2026, at 18:30 Berlin time. |
| `/expense 12 groceries on:25.12` | 25 Dec 2025. The date has no year, and 25 Dec 2026 is in the future, so it takes last year. |
| `/expense 12 groceries on:21.11` | 21 Nov 2025, by the same rule. |
| `/expense 12 groceries on:25.12.2026` | A problem: the date is in the future. |
| `/expense 12 groceries on:20.11 18:00` | A problem: 18:00 today is in the future. |
| `/expense 12 groceries on:11/20` | A problem: there is no month 20. Month-first dates are never accepted. |

**Edit, in the Flat 3B group chat**

1. Ana sends `/expense 36.90 groceries at:lidl from:bank`. The receipt leaves out Bank.
2. Ben taps Edit on the receipt. He may, because he has a Share.
3. The bot replies with `` `/expense 36.90 groceries at:lidl by:@ana in:flat3b` `` for him to copy. There is no `split:`, because Ana, Ben, and Cara share equally and are still all the Members. The last line is the reference to the Transaction, revision 1, and the receipt. The reply box opens for Ben only.
4. Ben replies to that message with `/expense 39.60 groceries at:lidl by:@ana in:flat3b`.
5. The bot saves revision 2 and edits the receipt to show €39.60. Ana is still the Payer, and her side still comes from Bank, because the reply names no `from:`.

If Ben sends the same command without replying, the bot records a second Expense.

## Managing Groups, Members, and Accounts

Decided in [How Members manage Groups and Accounts](https://github.com/potluck-labs/kitty/issues/37). These commands follow the grammar above: fixed arguments, then `key:value` options, and names matched as in "Names".

### Commands

Three commands each take an action word. A command with no action word shows a list.

| Command | What it does | Where |
|---|---|---|
| `/group` | Shows the Group, its Members with the Group owner marked, and its chat. | Both |
| `/group new <name>` | Makes a Group with the sender as its only Member. | Private |
| `/group rename <name>` | Renames the Group. | Both |
| `/group invite` | Shows the Group's Invite code as a join link or a Join button. | Both |
| `/group link` | Sends an "Add to a group chat" button. | Private |
| `/group unlink` | Removes the link between the Group and its chat. | Both |
| `/group invite new` | Rotates the Invite code and shows the new link. The old code stops working at once. | Both |
| `/group leave` | Leaves the Group after a confirm button. Open balances block it. | Both |
| `/group owner <name>` | Hands the Group owner role to another User Member after a confirm button. Group owner only. | Both |
| `/member add <name>` | Adds a Placeholder Member. | Both |
| `/member rename <name> <new name>` | Renames a Placeholder Member. `/member rename me <new name>` renames the sender. | Both |
| `/member remove <name>` | Removes a Placeholder Member that has no Postings. The Group owner may also remove a User Member, whose place goes to a Placeholder Member with the same name. | Both |
| `/member claim <name>` | Issues a single-use Invite code for a Claim of that Placeholder Member. | Both |
| `/account` | Lists the sender's open Accounts with their balances, then the names of any Closed Accounts. | Private |
| `/account new <name> [opening balance]` | Makes an Account. The opening balance defaults to 0. | Private |
| `/account rename <name> <new name>` | Renames an Account. | Private |
| `/account opening <name> <amount>` | Changes the amount of an Account's opening balance. | Private |
| `/account default <name>` | Makes an Account the Default Account. | Private |
| `/account close <name>` | Closes an Account whose balance is zero. | Private |
| `/account reopen <name>` | Reopens a Closed Account. | Private |
| `/account delete <name>` | Deletes an Account whose only Postings are its opening balance. | Private |

- A new name runs to the end of the line or the next `key:`, so `/group new Lisbon trip` works. An existing name is one word, typed as in "Names".
- An opening balance may be zero or below zero, as for a credit card. This is the only amount that may be.
- `/account` in a group chat records nothing. The bot replies with an "Open private chat" button.
- **Which Group**: in a group chat, the command always acts on the linked Group, and `in:` gets the same problem as for recording. In the private chat, `in:` names the Group. Without `in:`, the Group is the sender's only Group besides their Personal Group. If they have none or several, it is a problem that lists them.

### Signing up and the first Account

- At sign-up, Kitty makes the User, their Personal Group, and their Untracked money. It makes no other Account, and it asks no setup questions.
- Until a User makes an Account, they have no Default Account. Their own side of a Transaction uses Untracked money, and the receipt says so. Income gets a problem that asks them to make an Account first.
- A User's first Account becomes their Default Account. Moving earlier payments into it is a normal edit, and ADR 0012's correction keeps its balance right.

### Accounts

- Account names are unique among one User's Accounts, open and closed. A deleted Account's name is free. "untracked" is reserved for Untracked money.
- An Account's opening balance is the sum of its Postings against the Opening balance Ledger account (ADR 0012). `/account new` adds one such Posting, even for 0.
- Postings never change (ADR 0004), and the backend can't update them (ADR 0013). So changing an opening balance adds a Posting that cancels the old amount and a Posting with the new amount. Both use the time the Account was made, so the opening time never moves (ADR 0012).
- Any Account except Untracked money can be the Default Account.
- An Account can be deleted only while it has no Postings except its opening balance Postings. The Default Account and Untracked money can never be deleted.
- Deleting an Account hides it for good. Kitty removes no rows, because Postings are append-only (ADR 0004, ADR 0013). A deleted Account doesn't show in `/account`, can't be named with `from:` or `into:`, and its name is free for a new Account. Deleting is not closing: an Account that has Transactions is closed instead. Erasure removes deleted and Closed Accounts with the rest (ADR 0009).

### Closing an Account

Decided in [Closing an Account that has Transactions](https://github.com/potluck-labs/kitty/issues/44).

- Only the owner closes an Account, with `/account close <name>`. Kitty never closes one on its own.
- The Account balance must be zero. If it isn't, the bot refuses, shows the balance, and replies with the `/transfer` command to run first. Closing never records a Transaction.
- The Default Account can't be closed, and the reply points to `/account default <name>`. If it is the User's only open Account, they make another one first. Untracked money can never be closed.
- A Closed Account can't become the Default Account. `/account default` with it is a problem, and the reply suggests `/account reopen`.
- `/account reopen <name>` brings the Account back exactly as it was.
- A Closed Account keeps its name. `/account new` with that name is a problem, and the reply suggests `/account reopen`. A Closed Account can be renamed.
- `/account delete` on an Account that has Postings beyond its opening balance is a problem, and the reply suggests `/account close`.
- `/account` lists open Accounts with their balances, then one line, such as "Closed: Revolut, Cash", if there are any.
- A new record or an edit that names a Closed Account with `from:` or `into:` is a problem, and the reply suggests `/account reopen`. An edit that names no Account keeps the Closed Account on that side.
- Edits and deletes of old Transactions on a Closed Account still go through, also by other Members, such as the recorder of a Group Expense. Blocking them would tie their rights to an Account they can't see. If an edit or delete moves the balance away from zero, the Closed Account shows again in `/account` and in Account balances, marked closed, until its owner brings it back to zero. The owner gets the edit or delete Notification as a Party, and the bot adds that the Account is closed.
- Its owner sees it as "Revolut (closed)" in receipts, Notifications, and the export. Group receipts already hide Accounts, so other Members see nothing new.
- Account balances skip Closed Accounts at zero. Category totals, per-Member spending, and Shared and Loan balances come from Shares, so closing changes none of them.

### Groups from a group chat

- In a chat with no linked Group, `/start@kitty_bot` makes a Group named after the chat title. Kitty links the chat to it, and the sender becomes its first Member and its Group owner. The bot posts a Join button.
- If the title is "Personal", or has no letters or digits (such as "🏠🏠" or "!!!"), the Group is named "Group chat". The reply asks for a `/group rename`.
- The sender must be a User. Otherwise Kitty makes nothing, and the bot replies with a "Sign up first" button. Messages from anonymous admins are ignored.
- In a chat that is already linked, `/start@kitty_bot` posts the Join button again only when the sender is a Member, because only a Member can read the Invite code. A User who is not a Member gets the "not a Member" problem, which says to ask a Member for the Join button.

### Joining with an Invite code

- Each Group has one Invite code, and many people can use it. A Channel shows it as a link: the Join button and the join link are the deep link `t.me/kitty_bot?start=<code>`.
- The link opens the private chat. A User joins at once. A new person first sees the privacy notice and taps "I agree". The Group gets a Notification.
- An Invite code for a Claim works once and is tied to one Placeholder Member (ADR 0011). `/member claim` always sends it to the sender's private chat. In a group chat, the bot posts "Sent to you privately".
- The Group's Invite code never expires. Any Member rotates it with `/group invite new`, which stops the old code at once and writes no Notification. Leaving doesn't rotate it, and removing a User Member does.
- A Claim code stops working after 7 days. A newer Claim code for the same Placeholder Member cancels the older one. Removing or claiming the Placeholder Member cancels any open code. There is no separate cancel command.
- A Former Member who rejoins with the Invite code gets their old Member back. Their name is checked again for uniqueness, as for a new Member.

### Linking a Group to a group chat

- A chat is linked to at most one Group, and a Group to at most one chat in each Channel. A link to a chat or Group that already has one gets a problem that says to send `/group unlink` first.
- Any Member may link or unlink. Every Member gets a Notification.
- `/group link` sends an "Add to a group chat" button, the deep link `t.me/kitty_bot?startgroup=<code>`. The Member picks a chat, Telegram adds the bot if needed, and the bot gets `/start@kitty_bot <code>` there and links the chat. The code is a Link code, not an Invite code: no one joins a Group with it. It works once, stops working after 1 hour, and a new `/group link` cancels it.
- Removing the bot from the chat removes the link. The Group and its Transactions stay, and each User Member gets a private Notification. If the bot is added again, `/group link` links the Group to the chat.
- A Group's own id never changes. The link stores the Telegram chat id as a value that can change. When a group becomes a supergroup, the bot sends the backend the new chat id. It does this when it sees `migrate_to_chat_id` or `migrate_from_chat_id`, or when a send fails with `migrate_to_chat_id`. After a failed send, it also sends again.

### Group names

- Group names need not be unique. A User who joins a second Group with the same name as one of theirs gets a warning that `in:` matches both, and a pointer to `/group rename`.
- Any Member may rename a Group. Every Member gets a Notification.
- A Group name doesn't follow the chat title after the Group is made.
- "Personal" is reserved for Personal Groups. A Personal Group can't be renamed, has no Invite codes or Placeholder Members, and can't be linked to a chat.

### Member names

- A name belongs to the Member, so one User can be "Ben" in one Group and "Dad" in another.
- A User who joins is named after their Telegram first name. Later changes in Telegram don't change it.
- At sign-up, a User's Member in their Personal Group is named after their Telegram first name in the same way.
- Names are unique among a Group's current Members. If the first name is taken, Kitty adds the first letter of the last name, as in "Ben N.". If that is taken too, or there is no last name, Kitty adds a number, as in "Ben 2". The bot tells the new Member how to rename.
- `me` and names starting with `@` are reserved.
- Only a User renames their own Member. Any Member renames a Placeholder Member (ADR 0011).
- After a Claim, the Member keeps the Placeholder Member's name until its User renames it.
- A former Member's name is free for others to use.

### Leaving a Group and removing a Member

Decided in [Leaving a Group, removing a Member, and the Invite code lifecycle](https://github.com/potluck-labs/kitty/issues/42). ADR 0015 records the rules.

**Leaving**

- Any User Member leaves any Group except their Personal Group with `/group leave`, in either chat type, after a confirm button.
- Leaving is blocked while the leaver has a nonzero Shared balance or Loan balance with any Member, Placeholder Members included. The bot lists the balances and points to `/settle`. Erasure is the exit that is never blocked.
- A Settlement with a Former Member is never allowed. Under the block, leaving never leaves an open balance behind.
- The bot can't remove the leaver from a linked chat, because it is never an admin (ADR 0008). Their commands there get the "not a Member" problem.

**The Group owner**

- Each Group has exactly one Group owner, a User Member. It starts as the User who made the Group, with `/group new` or `/start@kitty_bot`. A Placeholder Member is never Group owner.
- Only the Group owner removes a User Member. Only the Group owner hands the role to another current User Member, with `/group owner <name>` after a confirm button.
- The Group owner can't remove themselves, and leaves instead. When the Group owner leaves or is erased, the role passes to the remaining User Member who joined first.
- Everything else stays open to any Member: removing a Placeholder Member with no Postings, renames, `/group invite new`, `/member claim`, and linking or unlinking a chat.

**Removing a User Member**

- `/member remove <name>` on a User Member hands their place in this Group to a new Placeholder Member with the same name. The confirm button says so. All their Postings in this Group move to the placeholder's Book, and their payments move to its Untracked money. Removal works whatever the balances are.
- This fixes a wrong Claim. The claimed Member becomes a Placeholder Member again, and the right person can claim it. It also keeps a vanished debtor's balances in the Group, where others can settle them.
- The removed User's Account balances change, because their Postings in this Group leave their Accounts.
- Removal rotates the Invite code, so the removed person can't rejoin with a link they already have.
- The removed User gets one Notification when it happens, and none after that.

**Transactions with a Former Member**

- An edit or delete is allowed only if the Former Member's Postings stay exactly the same. The Category, Merchant, Note, date, and Shares between current Members can change. Anything else is a problem.

**When the last User leaves**

- The Group ends. Kitty deletes its Placeholder Members and their Books, and no User's balance changes, because the leave block means all those balances are zero. It cancels the Invite code and any Claim codes, and removes the chat link after a last message to the chat.
- A later `/start@kitty_bot` in that chat makes a new Group.
- The Transactions and Categories that a Former Member's Book still has Postings on stay. Nobody can see or join the ended Group.

### Examples

Ana, Ben, and Cara are Users. Dad is a Placeholder Member.

**Signing up**

| Step | What happens |
|---|---|
| Ana starts the bot and taps "I agree" | Kitty makes her User, her Personal Group, and her Untracked money. She has no Default Account yet. |
| `/expense 4.50 eating-out` | Recorded in Personal, from Untracked money. The receipt says: "From Untracked money. Add your Accounts with `/account new`." |
| `/income 2400` | A problem: "Make an Account first." |
| `/account new bank 150` | Bank opens at €150. It is her first Account, so it becomes her Default Account. |
| Ana edits that Expense to `from:bank` | Bank still shows €150. The Expense happened before Bank opened, so Kitty adds a correction (ADR 0012). |
| `/expense 3 eating-out` | From Bank, her Default Account. |

**Accounts, in Ana's private chat**

| Command | What happens |
|---|---|
| `/account` | Lists her Accounts with their balances, and marks Bank as the Default Account. |
| `/account new cash` | Cash opens at 0. |
| `/account new visa -320` | Visa opens at −€320, a credit card debt. |
| `/account opening cash 40` | Cash's opening balance becomes €40. Kitty adds a Posting that cancels the €0 and a Posting of €40, both at the time Cash opened. |
| `/account rename visa credit-card` | Visa becomes "Credit card". |
| `/account default cash` | Cash becomes the Default Account. |
| `/account default untracked` | A problem: Untracked money can't be the Default Account. |
| `/account new Bank` | A problem: Ana already has an Account named Bank. |
| `/account new untracked` | A problem: the name is reserved. |
| `/account delete credit-card` | Deleted, because it has only its opening balance. Its Postings stay, but it no longer shows in `/account`. |
| `/expense 12 eating-out from:credit-card` | A problem: Ana has no Account named Credit card. |
| `/account new credit-card` | Allowed, because the deleted Account's name is free. |
| `/account delete bank` | A problem: Bank has Transactions. The reply suggests `/account close bank`. |
| `/account delete cash` | A problem: Cash is the Default Account. |
| `/account` in a group chat | Records nothing. The bot replies with an "Open private chat" button. |

**Closing an Account, in Ana's private chat**

Ana has Bank, her Default Account, and Revolut, which holds €40.

| Command | What happens |
|---|---|
| `/account close revolut` | A problem: Revolut holds €40. The reply offers `/transfer 40 revolut bank`. |
| `/transfer 40 revolut bank`, then `/account close revolut` | Closed. `/account` now ends with "Closed: Revolut". |
| `/account close bank` | A problem: Bank is the Default Account. The reply points to `/account default <name>`. |
| `/account close untracked` | A problem: Untracked money can never be closed. |
| `/expense 12 groceries from:revolut` | A problem: Revolut is closed. The reply suggests `/account reopen revolut`. |
| `/account new revolut` | A problem: a Closed Account already has that name. The reply suggests `/account reopen revolut`. |
| `/account default revolut` | A problem: Revolut is closed. The reply suggests `/account reopen revolut`. |
| Ben edits an old Flat 3B Expense that Ana paid from Revolut, changing the amount | The edit goes through, and Revolut keeps Ana's side. Revolut is no longer at zero, so it shows again in `/account`, marked closed. Ana's Notification says the Account is closed. |
| `/account reopen revolut` | Revolut is open again, exactly as it was. |

**A Group from a group chat**

| Step | What happens |
|---|---|
| Ana adds the bot to the chat "Flat 3B" and sends `/start@kitty_bot` | Kitty makes Flat 3B and links the chat. Ana is its first Member. The bot posts "Flat 3B is ready" with a Join button. |
| Ben taps Join | His private chat opens, and he joins at once. The group chat gets "Ben joined Flat 3B". |
| Cara taps Join | She is new to Kitty. She sees the privacy notice, taps "I agree", and joins. |
| Ben taps Join again | "You are already in Flat 3B." |
| A Member sends `/start@kitty_bot` again | The bot posts the Join button again, with the same Invite code. |
| Dan, who is not a User, sends `/start@kitty_bot` in a new chat | Kitty makes nothing. The bot replies with a "Sign up first" button. |
| An anonymous admin sends `/start@kitty_bot` | Ignored. |
| Ana sends `/start@kitty_bot` in a chat titled "🏠🏠" | Kitty makes a Group named "Group chat". The reply asks for a `/group rename`. |
| `/group` in the Flat 3B chat | Lists Ana, Ben, and Cara, with Ana marked as Group owner, because she made the Group. |

**A Group from the private chat**

| Step | What happens |
|---|---|
| `/group new Lisbon trip` | Kitty makes Lisbon trip with Ana as its only Member. The bot replies with a join link to share and an "Add to a group chat" button. |
| Ben taps the join link Ana sent him | He joins Lisbon trip. |
| `/group invite` | If Lisbon trip is Ana's only Group besides Personal, the bot shows its join link. If she is also in Flat 3B, it is a problem that lists both, and she sends `/group invite in:lisbon`. |

**Linking a Group to a chat**

| Step | What happens |
|---|---|
| `/group link in:lisbon` | The bot replies with an "Add to a group chat" button. The button works once, for 1 hour. |
| Ana taps it and picks the chat "Portugal 🇵🇹" | The chat now records for Lisbon trip. Every Member gets a Notification. |
| Ben taps a forwarded copy of the same button | A problem: the button has already been used. |
| Ana links Lisbon trip to a second chat | A problem: Lisbon trip already has a chat. Send `/group unlink` first. |
| Ana links Flat 3B to "Portugal 🇵🇹" | A problem: this chat already records for Lisbon trip. |
| Cara removes the bot from "Flat 3B", then adds it again | The link is gone, and each User Member hears about it privately. `/group link` links Flat 3B to the chat again. `/start@kitty_bot` there would make a new Group. |
| `/group unlink` in the "Flat 3B" chat | The link is removed. Flat 3B and its Transactions stay. |

**When Telegram changes the chat id**

| Step | What happens |
|---|---|
| The chat "Flat 3B" becomes a supergroup | The bot sends the new chat id to the backend, which updates the link. Flat 3B's own id doesn't change. |
| Someone taps Edit on an old receipt | It works as before. |
| A send to the old chat id fails | The bot updates the link and sends again. |

**Group names**

| Step | What happens |
|---|---|
| `/group rename Flat 3C` in the Flat 3B chat | Renamed. Every Member gets a Notification. |
| Someone changes the chat title to "Flat 3C 🎄" | The Group name stays "Flat 3C". |
| Ana, already in "Flat", joins Ben's new Group "Flat" | The join works. The bot warns: "You now have two Groups named Flat, so `in:flat` matches both. Rename one with `/group rename`." |
| `/expense 20 groceries in:flat` in Ana's private chat | A problem: two Groups match. The reply lists both. |
| `/group new Personal` | A problem: "Personal" is reserved. |
| `/group rename Home in:personal` | A problem: a Personal Group can't be renamed. |
| `/group invite in:personal` | A problem: no one can join a Personal Group. |
| `/group link in:personal` | A problem: a Personal Group can't have a chat. |

**Member names**

| Step | What happens |
|---|---|
| Ben Kowalski joins Flat 3B | His Member name is "Ben". |
| Ben Novak joins | His Member name is "Ben N.". The bot tells him: "Change it with `/member rename me <name>`." |
| A third Ben, with no last name, joins | His Member name is "Ben 2". |
| Ben Novak sends `/member rename me Benny` | He is "Benny" in Flat 3B. His names in other Groups don't change. |
| Cara sends `/member rename me Ben` | A problem: Flat 3B already has a Ben. |
| Cara sends `/member rename ben Bob` | A problem: only Ben may rename Ben. |
| Ben changes his Telegram name to "Benji" | His Member name stays "Ben". |
| `/member rename me @cara` or `/member rename me me` | A problem: these names are reserved. |

**Placeholder Members, in the Lisbon trip chat**

| Command | What happens |
|---|---|
| `/member add Dad` | Dad is added as a Placeholder Member. |
| `/expense 60 eating-out by:dad` | Dad paid, from his own Untracked money. |
| `/member rename dad Father` | Renamed. Any Member may do this. |
| `/member remove father` | A problem: Father has Postings. |
| `/member claim father` | The bot sends Ana a single-use Invite code in her private chat and posts "Sent to you privately". Dad joins with it and becomes that Member. Every Member gets a Notification, and the Member stays "Father" until Dad renames it. |
| `/member add Dad in:personal` | A problem: a Personal Group has no Placeholder Members. |
| `/member claim father` again, 3 days later | The bot sends a new Claim code. The first one stops working. |
| Dad taps a Claim code 8 days after it was sent | A problem: the code has expired. The bot asks him to get a new one from a Member. |

**Leaving and removing, in the Flat 3B chat**

Ana made Flat 3B, so she is its Group owner. Ben and Cara are Users. Cara owes Ben €12.

| Step | What happens |
|---|---|
| Cara sends `/group leave` | A problem: the bot lists Cara's balance with Ben and points to `/settle`. |
| Cara sends `/settle 12 @ben shared`, then `/group leave`, and taps the confirm button | Cara leaves. The chat gets a Notification. Her Book keeps her Postings. |
| Ben sends `/settle 5 @cara` | A problem: Cara is no longer a Member. |
| Ben edits an old Expense that Cara shared, changing the amount | A problem: the edit would change a Former Member's Share. |
| Ben edits the same Expense, changing only the Category | Saved. Cara's Postings stay the same. |
| Cara taps the Join button again | She gets her old Member "Cara" back. |
| Ben sends `/member remove cara` | A problem: only the Group owner removes a User Member. |
| Ana sends `/member remove cara` and taps the confirm button | Cara's place goes to a new Placeholder Member named "Cara", with her Postings and balances. The Invite code changes, so the old Join button stops working. Cara gets one Notification. |
| Ana sends `/member remove ana` | A problem: the Group owner leaves instead of removing themselves. |
| Ana sends `/group owner ben` and taps the confirm button | Ben is now the Group owner. The chat gets a Notification. |
| Ana sends `/group invite new` | Any Member may do this. The bot shows the new link, and the old one stops working. |
| Ana leaves. Ben settles with the Placeholder Member Cara and leaves last. | Flat 3B ends. The chat gets a last message, and the link is removed. The Placeholder Member Cara and its Book are deleted. |
| Someone sends `/start@kitty_bot` in that chat | Kitty makes a new Group. |

## Categories

Decided in [Who owns Categories and how Members manage them](https://github.com/potluck-labs/kitty/issues/41). These commands follow the grammar above: fixed arguments, then `key:value` options, and names matched as in "Names".

### Who owns them

- Every Group owns its own Categories, and that includes Personal Groups. Flat 3B's "Groceries" and Lisbon trip's "Groceries" are two Categories.
- A new Group starts with these 11, in this order: Groceries, Eating out, Household, Rent, Utilities, Transport, Travel, Entertainment, Shopping, Gifts, Other. They are stored in English, and the bot shows them as stored.
- No default Category names health, religion, or donations (GDPR Art. 9). A Group may make such a Category itself, by `/category new` or by a rename.
- Any Member may add, rename, or delete a Category. A Placeholder Member can't, and a User who has left the Group is no longer a Member.
- A rename sends every Member a Notification with the old and the new name, as `/group rename` does. A rename changes the label on the Expenses of all Members, and it isn't a revision, so the history of a Transaction doesn't show it. The Notification is how Members learn about it. Adding or deleting a Category sends no Notification, because no Expense changes.

### Commands

| Command | What it does | Where |
|---|---|---|
| `/category` | Lists the Group's Categories. | Both |
| `/category new <name>` | Adds a Category. | Both |
| `/category rename <name> <new name>` | Renames a Category. | Both |
| `/category delete <name>` | Deletes a Category that no Expense has ever used. | Both |

- The Group is chosen as for `/group`: in a group chat, the linked Group. In the private chat, `in:` or the sender's only Group besides their Personal Group. `/category in:personal` reaches the Personal Group.
- A new name runs to the end of the line or the next `key:`, so `/category new Climbing gear` works. An existing name is one word, typed as in "Names".

### Rules

- Two Categories in one Group can't have the same normalized name. The normalized name is the letters and digits only, ignoring case and accents, as in "Names". Prefixes don't count. So a Group can't have both "Eating out" and "eating-out", but it can have both "Eat" and "Eating out".
- A rename doesn't compare a Category with itself, so "Groceries" can become "groceries". A name has at least one letter or digit and at most 32 characters. No name is reserved.
- Renaming a Category relabels every Expense in it, because an Expense points to the Category, not to its name.
- A Category can be deleted only while no Posting in any revision uses it. Postings never change (ADR 0004), so an old revision keeps its Category. This means that a deleted Expense, or an Expense edited to another Category, still blocks the delete. A Category that has been used is renamed instead.
- The problem reply for a blocked delete says that old revisions and deleted Expenses count, and it suggests a rename.
- A Group always keeps at least one Category, so the last one can't be deleted. "Other" is an ordinary Category.
- When a recording command names an unknown Category, the usage reply lists the closest Categories and suggests `/category new <name>`. The bot still never makes a Category on the spot.
- In the private chat, the suggestion also has `in:<group>` for the Group that the command was going to. So the suggested command adds the Category to that Group and not to another one. In a group chat, the suggestion has no `in:`, because the chat's Group is the only choice.

### Category totals across Groups

- The personal view of Category totals adds up Categories that have the same normalized name. So Flat 3B's "Groceries" and Lisbon trip's "groceries" are one row. "Food" stays its own row, and so do "Eat" and "Eating out".
- A row has the name, the amount, and the ids of the Categories behind it. Its name is the name of the Category with the largest amount in the row. If two Categories have the same amount, the row uses the name of the Category that was made first.
- With a Group filter, every row is one Category.

### Examples

Ana is in Personal, Flat 3B (with Ben and Cara), and Lisbon trip (with Ben).

| Command | What happens |
|---|---|
| `/category` in the Flat 3B chat | Lists Flat 3B's Categories, starting with the 11 defaults. |
| `/category new Climbing gear` in the Flat 3B chat | Flat 3B gets the Category "Climbing gear". Lisbon trip doesn't. |
| `/category new climbing-gear` in the Flat 3B chat | A problem: Flat 3B already has "Climbing gear". |
| `/category new Climbing gear in:lisbon` in Ana's private chat | Lisbon trip gets its own "Climbing gear". |
| `/category rename groceries GROCERIES` in the Flat 3B chat | Renamed. The new name doesn't conflict with the Category itself. Every Member gets a Notification. |
| `/category rename eating-out Restaurants` in the Flat 3B chat | Every Flat 3B Expense in Eating out now shows Restaurants. Every Flat 3B Member gets a Notification: "Ana renamed Eating out to Restaurants." Lisbon trip's Eating out doesn't change. |
| `/category delete rent` in the Flat 3B chat | Deleted, because no Expense has ever used it. |
| `/category delete groceries` in the Flat 3B chat | A problem: Groceries has been used. The reply says that old revisions and deleted Expenses count, and suggests a rename. |
| `/category delete transport` in the Flat 3B chat, after its only Transport Expense was edited to Travel | A problem: an old revision of that Expense still uses Transport. |
| `/expense 36.90 lunch` in the Flat 3B chat | A problem: no Category is named "lunch". The reply lists the closest ones and suggests `/category new lunch`. |
| `/expense 4.50 pharmacy` in Ana's private chat | A problem: no Category is named "pharmacy". The Expense was going to Personal, so the reply suggests `/category new pharmacy in:personal`. |
| `/category new Pharmacy in:personal` in Ana's private chat | Ana's Personal Group gets "Pharmacy". It is her own choice, not a default. |
| `/stats` in Ana's private chat | Groceries from Personal, Flat 3B, and Lisbon trip is one row. Flat 3B's Restaurants and Lisbon trip's Eating out are two rows. |

A separate case, in a Group whose only Category is Other:

| Command | What happens |
|---|---|
| `/category delete other` | A problem: a Group keeps at least one Category. |

## Balances

Decided in [Milestone 4: Shared money](https://github.com/potluck-labs/kitty/issues/75). `/balance` shows who owes whom. It follows the grammar above and records nothing.

| Command | What it shows | Where |
|---|---|---|
| `/balance` | Every pair with an open balance in the Group linked to the chat. | Group |
| `/balance` | The sender's open balances in every Group, then their Account balances. | Private |
| `/balance in:<group>` | Every pair with an open balance in that Group, as in a group chat. | Private |

- The view of a Group has one line for each open balance of each pair. A Shared balance reads "Ben owes Ana €12.30". A Loan balance gets its own line, "Ben owes Ana €50.00 in Loans", so that a Member knows which balance to settle.
- The sender's own view writes each line from their side with the Group's name, such as "Ben owes you €12.30" in Flat 3B. Balances in two Groups are never added up. The Account balances after them look as in `/account`, but without its "Closed:" line, because Account balances skip Closed Accounts at zero.
- When no balance is open, the reply says "Everyone is settled." in place of the balance lines.
- `/balance` takes no other argument. Anything else is a problem.
- In a group chat, the Group is always the linked one, as for recording. The reply never shows an Account.

### Examples

Ana is in Personal, Flat 3B (with Ben and Cara), and Lisbon trip (with Ben). In Flat 3B, Ben owes Ana €12.30 and another €50 from a Loan, and Cara owes Ben €4. In Lisbon trip, Ana owes Ben €20.

| Command | What happens |
|---|---|
| `/balance` in the Flat 3B chat | Three lines: "Ben owes Ana €12.30", "Ben owes Ana €50.00 in Loans", and "Cara owes Ben €4.00". |
| `/balance` in Ana's private chat | For Flat 3B, "Ben owes you €12.30" and "Ben owes you €50.00 in Loans". For Lisbon trip, "You owe Ben €20.00". Then her Accounts with their balances. The balance between Cara and Ben isn't Ana's, so it isn't there. |
| `/balance in:flat3b` in Ana's private chat | The same three lines as in the Flat 3B chat, and no Accounts. |
| `/balance in:lisbon` in the Flat 3B chat | A problem: this chat is for Flat 3B, so the reply points to the private chat. |
| `/balance @ben` | A problem: `/balance` takes no Member. |
| `/balance` in the Flat 3B chat, after everyone has paid | "Everyone is settled." |

## Dates and time zones

Decided in [Dates and time zones for Transactions and statistics](https://github.com/potluck-labs/kitty/issues/43). The Transaction date is fixed when it is written (ADR 0014). How `on:` sets it is in "Dates" above.

### `/timezone`

- Each User has a time zone. The default is `Europe/Berlin`, and sign-up asks nothing.
- `/timezone` works in the private chat only, and it is in the private chat menu.
- `/timezone` on its own shows the current zone and its local time now.
- `/timezone lisbon` matches the city part or the full IANA name, such as `Europe/Lisbon`, with the matching rule in "Names". A unique prefix works. Zero matches, or two or more, is a problem that lists the candidates.
- Any zone in the world is allowed. UTC offsets are refused, because they don't follow summer time. Picking a zone from a shared location is not in the MVP.
- The reply says that only Transactions recorded from now on use the new zone. Earlier Transaction dates don't change.

### `/stats` months

- A month runs from the 1st, inclusive, to the 1st of the next month, exclusive, compared against the Transaction date.
- The default is the current month: today's month in the time zone of whoever sent `/stats` or tapped the button.
- Step-back buttons carry their month in `callback_data`, such as `2026-10`, so a tap shows the same month for anyone. There is no stepping forward past the current month.
- Balances have no period, so time zones don't change them.

### Examples

Ana lives in Berlin and Ben in Lisbon. Both are in Flat 3B.

| Step | What happens |
|---|---|
| Ana sends `/timezone` | The bot shows Europe/Berlin and the time there now. |
| Ben sends `/timezone lisbon` | His zone becomes Europe/Lisbon. The reply says that only Transactions recorded from now on use it. |
| Ben sends `/timezone +01:00` | A problem: UTC offsets don't follow summer time. The reply asks for a city. |
| Ben sends `/timezone san` | A problem: several zones match, such as America/Santiago and America/Santo_Domingo. The reply lists them. |
| On 30 Nov at 23:30 Lisbon time, Ben sends `/expense 20 groceries` in the Flat 3B chat | The Transaction date is 30 Nov 2026, from Ben's zone, although it is already 1 Dec in Berlin. |
| On 1 Dec, Ana sends `/stats` | It shows December. Ben's Expense counts toward November, for Ana and for Ben. |
| Ana taps the step-back button | It shows November 2026. Ben would see the same month if he tapped it. |
| Ben moves to Berlin and sends `/timezone berlin` | His Expense stays on 30 Nov. |

## Later: line, then card

- The User types what they know, in any order, for example `37 lidl`.
- The bot replies with one draft card, which it edits in place. The card has buttons for each field that is missing or ambiguous.
- Nothing is saved until the User taps Save.
- The draft lives in aiogram's FSM storage in Redis, and its `Idempotency-Key` is a UUID created when the draft starts, as ADR 0005 already allows.

## Rules for the MVP bot

These rules keep the switch to "line, then card" a change inside `kitty-telegram-bot`.

1. The backend never parses text. The bot sends only complete domain requests, as ADR 0005 requires, so both variants send the same requests.
2. Recording runs in three steps, each in its own module.
   - The parser turns text into a draft. The draft holds the fields it found and a list of problems.
   - The resolver looks up names and fills in defaults.
   - The request builder turns a complete draft into the backend request.

   Commands and "line, then card" share all three steps. Only the reply to a draft with problems differs: commands send a usage reply, and the card shows buttons.
3. A problem is data, not text. Examples are a missing amount, an unknown Category "lunch", or "ben" matching Members in two Groups. Each problem carries its kind, the input that caused it, and the candidates the bot found.
4. The resolver returns every candidate for a name, not the first match. Commands treat zero or two or more candidates as a problem. The card shows them as buttons.
5. The draft is one typed model, such as a Pydantic model, that can be serialized. Commands build it and throw it away. The card stores it in Redis under the same shape.
6. One formatter per kind writes the receipt. The card uses the same formatter with a "not saved yet" line and buttons.
7. Every valid command stays valid after the switch. The new parser accepts each MVP command and turns it into the same draft, so people who learned the commands don't relearn anything.
8. Command words are plain words, not symbols. Words the new parser reads, such as `from`, `in`, `at`, and `for`, are not reused with another meaning.

## What the switch adds

- In the bot: the card renderer, button handlers, drafts in Redis with a time limit, and a check on every button press that the presser owns the draft.
- In the bot: a deep link that carries a draft id, so a Transfer or Income typed in a group can open as a card in the private chat. The id must fit the 64-character start parameter.
- In groups: plain lines reach the bot only with a command prefix such as `/k 37 lidl`, or in a group that has made the bot an admin. Privacy mode stays on in BotFather (ADR 0008), so neither route needs the bot re-added. The switch picks the prefix alone, or the prefix with admin as an opt-in per group. With admin, normal chat that mentions money, such as "pizza was 36 lol", can open a card nobody asked for. Before relying on admin, test with the test bot whether a group that removes the bot as admin stops sending plain lines right away. The Telegram docs don't say.
- In the backend, optional and additive within `/v1`: a dry-run call that returns the exact Shares. A preview can't show them otherwise, because the backend picks at random who gets a leftover cent.

## Not part of the switch

The prototype also showed editing a recorded line by editing your own Telegram message. This needs the backend to store a link from a Telegram message to a Transaction. Neither the MVP nor "line, then card" includes it.
