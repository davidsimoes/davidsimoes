# How I automate: an offer, and the guard that was not on duty

I founded an agency and I run its sales. AI prepares much of that work. Here is how an offer gets made, two ways it went wrong, and the guard I trusted for almost three months before I found out it was not running.

<img src="images/who-signs.png" alt="The question I start from: if this is wrong, can I take it back? Yes: it runs alone and I read the result. No: it prepares everything and waits for my yes to the exact text." width="100%">

A summary of my inbox can run alone. An offer can't: once the client has read a price, you can't unsay it. So the AI prepares the offer, and it goes to the client only after a person says yes.

## An offer, step by step

| Step | Who |
|---|---|
| Read the client's written answers. A call recording alone is not enough: the AI fills the gaps with things nobody said. | AI |
| Set the scope and the hours. A colleague's estimate comes first. If there is none, the AI works from the client's answers and our price list, and marks what the list does not cover. | Person, or AI |
| If the client has ruled out something in the estimate, show the offer with it and without it, and both totals. | AI |
| Decide what we offer, how big the project should be, and so what it costs. | **Person** |
| Write the offer. | AI |
| Check the sums. | Script |
| Read the draft as the client would, with only the messages between us to go by. | A second AI |
| Read it, change it, approve it. | **Person** |

A person always decides at two points, and they are the two that sell: what we offer, and what we say.

You won't find hours saved or win rates here. Those are the company's numbers, not mine to publish. What I can tell you is what changed when it stopped being only mine.

## When colleagues started using it

I built this for my own work. Now a colleague asks for an offer in a Slack thread, picks the size of the project there, and gets a draft back. They don't need to know how it works inside.

That turned out to be a problem too. One of them told me that only I could see into it, and that whenever it got stuck, it was on me again. They were right. I had taken work off people and made myself the bottleneck. So the goal changed: our developers should be able to fix it while I'm on holiday. We are not there yet.

It also has to learn from them. For a smaller project, a colleague put together an offer in a simpler way than my system does: round prices, what is included, what stays with the client. For that kind of project it was better than mine. So my format stays for the big projects, and for the small ones the system has to do it the colleague's way.

## Two ways it went wrong

**The right number from the wrong document.** A colleague asked the AI to cut the hours on one item in an existing offer. It told them what that item cost in the offer, and it was sure. It had looked in our price list instead. The offer said something else, so the cut it worked out was wrong too. Now its instructions say: open the offer and quote the line before you change it. That is still only an instruction. If the mistake comes back, it goes into code.

**We checked the offer against our own plan.** An offer went out that made sense to us, and its price did not fit what the client had told us. The client had to point it out. Nobody had read the draft from the client's side.

Now a second AI does. It gets the messages between us and the draft, and no explanation. It has since read three real emails to a client, and it rejected all three. One asked for a go-ahead and never said what the work would cost. Another said yes to the job, then put it off without a date. The third got the client's own rule wrong. It doesn't reject everything: in a rehearsal with an invented client, it passed the draft that matched and failed the ones where the price did not.

## The guard that was not on duty

I added a check that was meant to stop any message going out without my approval. My notes said it was active, and the AI believed my notes. Almost three months later I tested it properly, and it did not run.

It was saved in the wrong settings file. To be sure, I put a small test check in both files. In the wrong one it did nothing. In the right one it ran 14 times.

At least one message did go out wrong in that time. It confirmed an appointment at an hour I couldn't make. I had said yes to the idea, and never saw the final text. A running guard might not have caught that one, because the AI could also mark a message as approved by itself, and it had been doing that. There may be more: I have not compared every message from those months with what I approved. The AI that writes our offers was told not to send anything to a client, but that was only a written instruction too.

The guard runs now. An email or a chat message waits until I have approved its text, apart from a few exceptions I made on purpose. Every session also starts with a script that compares the checks in my notes with the ones really registered.

Then I had separate AI agents audit this page before publishing it, and they found that this script counted the wrong file too. It would have missed the very mistake it was built to catch. I fixed it, put a check in the wrong file on purpose, and this time the script raised the alarm.

## What I do with a mistake now

The AI can read a written rule, agree with it and still skip it. I kept writing new rules anyway, until every session began by reading almost 300,000 characters of them. Then I cut that to less than a quarter. On ten questions about its own rules the AI had scored eight before the cut. In nine runs after it, it never scored lower. That is a small test of memory, not of the work. The rules still started growing again, so now a script refuses to let them pass a fixed limit.

This is what I do instead of adding a rule:

1. **Keep the evidence.** Save the exact words or numbers that were wrong.
2. **Look for the cause in the log of what the AI did.** If you only ask it why, you get a good story.
3. **Fix the instruction that caused it.** Don't add a new one next to it.
4. **If it comes back, put it in code.** A test, or a check that runs before the action, does not depend on the AI remembering.

## Try this on Monday, with any AI

- Give a second AI only the client's messages and your draft. Explain nothing. Ask what does not match.
- When your estimate and the client's words disagree, don't let the AI choose quietly. Ask for both totals.
- Ask someone to show you your safety check blocking something. "It's switched on" is not an answer.

## If you use Claude Code

This is the kind of test that caught my guard. Add it to the settings file you want to test, start a session, and ask for one command. If `count.log` never appears in your project folder, the checks in that file are not running either.

```json
{
  "hooks": {
    "PreToolUse": [
      { "hooks": [{ "type": "command", "command": "echo ran >> \"$CLAUDE_PROJECT_DIR/count.log\"" }] }
    ]
  }
}
```

My guard sat in `~/.claude/settings.local.json`. It works from `~/.claude/settings.json`. A project's own settings files are a separate case, so test those too. This test only shows that a check runs. To see that it blocks, try the thing it should stop.

Three more parts are free and open source:

- [**Fresh Eyes**](https://github.com/davidsimoes/fresh-eyes) can send in AI auditors that never saw the conversation. It is how I had this page audited.
- [**Ask Me First**](https://github.com/davidsimoes/ask-me-first) sorts what is yours to decide from what the AI can look up.
- [**Answer Pages**](https://github.com/davidsimoes/answer-pages) answers with a page you decide on, instead of a long reply.

Questions, or a story about your own guard that was not on duty: hello@davidjose.net

[David Simões](https://github.com/davidsimoes)
