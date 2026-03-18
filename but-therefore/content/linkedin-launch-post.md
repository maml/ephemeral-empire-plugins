# LinkedIn Launch Post — but/therefore plugin

## Beat Map (structural backbone)

1. I want to create compelling content
2. → (but) Most of what I produce reads like a changelog — "we did this, then this, then this"
3. → (therefore) I studied how successful storytellers solve this
4. → (but) Even knowing the rule, I couldn't enforce it consistently across everything I write
5. → (therefore) I built a plugin that validates every piece of content against it before it ships
6. → (but) I didn't want it just for myself
7. → (therefore) I published it to a public marketplace

Score: 6/6 causal. No "and then" connections.

---

## The Post

I want to create compelling content.

But most of what I write reads like a list of things that happened — "we built this, we added that, we shipped the other thing." Technically accurate. Totally forgettable.

So I went looking for how the best storytellers in the world solve this. I found Trey Parker and Matt Stone — the creators of South Park — explaining the single rule they use to write every episode:

**Between every beat of your story, the connection should be "but" or "therefore" — never "and then."**

"And then" is a sequence. "But" introduces conflict. "Therefore" introduces consequence. One is a changelog. The other is a story.

The moment I heard it, I could see it everywhere. Every flat blog post, every boring case study, every LinkedIn post that dies at 3 likes — they're all "and then" stories. And the ones that land? But and therefore, all the way down.

But knowing the rule and actually following it are two different things. When you're deep in writing — drafting copy, structuring a case study, outlining a video — you don't stop to map the causal chain between every beat. You just... write. And it drifts back to "and then."

So I built a tool that enforces it for me.

It's a Claude Code plugin called **but-therefore**. It does one thing: takes any content, extracts the story beats, maps the connections between them, and flags every "and then" that should be a "but" or "therefore." It works as a standalone validator, a rewriter, or an upstream constraint that other content tools check against before shipping.

Here's the part I didn't expect: the best way to test a storytelling tool is to use it on the story of building it. This post was validated by the plugin before I published it. Every beat either complicates or resolves the previous one. No "and then" connections survived.

It's open source and free. If you use Claude Code, you can add it right now:

`/plugin marketplace add maml/ephemeral-empire-plugins`

Then use `/but-therefore` on anything you're writing. It'll tell you where your story has momentum and where it's flatlined.

---

*Built with Claude Code. Storytelling framework by Trey Parker & Matt Stone (NYU, 2014).*
