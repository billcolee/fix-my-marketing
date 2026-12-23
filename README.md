# Fix My Marketing

**Five marketing books, turned into six free Claude commands for founders.**

Tell Claude what you sell and where you're stuck. It works through your problem using the methods in five well-known marketing books, and gives you something you can use today.

### [⬇ Download it free](https://github.com/billcolee/fix-my-marketing/releases/latest/download/fix-my-marketing.zip)

## What it fixes

| If you're saying... | Use | The book behind it |
|---|---|---|
| "Nobody gets what we do" | `positioning` | *Obviously Awesome*, April Dunford |
| "Our posts and ads get ignored" | `attention` | *Breakthrough Advertising*, Eugene Schwartz |
| "People watch, but nobody gets in touch" | `leads` | *Scientific Advertising*, Claude Hopkins |
| "They say it's too expensive" | `offers` | *$100M Offers*, Alex Hormozi |
| "They say they'll think about it" | `trust` | *Influence*, Robert Cialdini |
| "I don't know where to start" | `full-plan` | All five, in order |

## Add it to Claude

1. **[Download the zip](https://github.com/billcolee/fix-my-marketing/releases/latest/download/fix-my-marketing.zip).** Don't unzip it. If your Mac unzips it for you, right-click the folder and choose **Compress**.
2. In Claude on the web or desktop, click **Plugins** in the sidebar. If you don't see it, look in **Settings** or **Customize**.
3. Click **Add**, then **Upload plugin**, and choose the zip.
4. Start a new chat and type `/`. You'll see the commands in the list.

On a Team or Enterprise plan, an owner may need to allow uploads first. Menus change, so if yours looks different, check [Claude's help page on plugins](https://support.claude.com/en/articles/13837440-use-plugins-in-claude).

<details>
<summary><b>Using Claude Code?</b></summary>

Run these in your terminal:

```bash
claude plugin marketplace add billcolee/fix-my-marketing
claude plugin install fix-my-marketing@fix-my-marketing
```

</details>

## How to use it

Type `/`, pick a command, then say what you need. The full names look like this:

```text
/fix-my-marketing:positioning We do payroll for cafés and always get compared on price. Our headline is "Quality solutions for growing businesses".
```

```text
/fix-my-marketing:attention Give me 5 hooks and a 30-second Reel for my dog grooming van. Mostly nervous dogs, £45 a visit.
```

```text
/fix-my-marketing:leads What could I give away that only people who need a new kitchen would want?
```

```text
/fix-my-marketing:offers People say my £75 meal prep is too expensive. Here's what they get: [paste it].
```

```text
/fix-my-marketing:trust Write a message to people who asked the price and disappeared.
```

```text
/fix-my-marketing:full-plan I sell [what] to [who] for [price]. Before they go quiet, people say [what they say]. Do it all in one go.
```

You can also just say **"Use Fix My Marketing"** and describe the problem. Add "take me through it step by step" if you'd like it to ask you questions first.

You'll get better answers if you say:
- what you sell, who buys it, and the price
- what your best customers were doing before you
- what people say just before they go quiet

## What it won't do

- **Make things up.** If a fact, review, or number is missing, it leaves a labeled gap and tells you who to ask
- **Fake urgency.** No countdowns that reset, and no "only 3 left" unless there are only three left
- **Promise results.** It gives you a stronger starting point. Check every claim, and any rules for your industry, before you publish

## What's inside

Only text files. There's no code to run, and nothing in it connects to the internet. You can read every file in the [`plugins`](plugins) folder before you install it.

## Credits and license

Built on the ideas in the five books above. Free to use under the [MIT License](LICENSE). Some parts are based on open-source work, and the license files cover those too. More in [CREDITS.md](CREDITS.md).

This is an independent project. None of the authors or publishers has endorsed it, and the books aren't included. If one of them helps you, buy it.

Made by [billcolee](https://github.com/billcolee).
