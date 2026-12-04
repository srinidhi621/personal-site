+++
title = "Weekly Links: 4 December 2026"
date = 2026-12-04T12:00:00+05:30
draft = false
summary = "What the NSA advisory does and doesn’t say, the week’s model releases, and what engineers still own when a model writes the code."
tags = ["links"]
+++

## At a glance

The NSA wants a faster move to post-quantum cryptography. The public record tells us why to take that seriously, but not what was privately disclosed. Meanwhile, Qwen4 and Amazon Ergo shipped downloadable weights at very different scales, MiniMax M4 shipped as a hosted model, and AWS previewed a way to check agent actions outside the model.

## Top Stories

### The NSA’s post-quantum advisory: what do we actually know?
[NSA advisory](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) · [Filippo Valsorda’s reading](https://words.filippo.io/nsa-advisory/)

The NSA told owners and vendors of US national security systems to accelerate their migration. Valsorda reads the choice of permitted fallbacks as a possible warning about widely used 256-bit elliptic curves. That’s an informed reading, not public proof of a practical break.

Two Anthropic links matter here: its [original lattice papers and Lean formalizations](https://github.com/anthropics/formal-math/blob/main/lattices/README.md) and the [joint industry statement on migration](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography). They aren’t the same thing. Independent cryptographers [found no practical threat to the deployed standards from the published lattice result](https://cirg.org/statements/1/), and the NSA hasn’t said which private findings prompted its warning. [Cloudflare moving its own target from 2029 to 2027](https://blog.cloudflare.com/project-quantum-leap/) is a concrete change in plans, not evidence that a cipher has been broken.

### What actually shipped: Qwen4, Ergo, MiniMax M4, and Gemini 4 Live

- **[Qwen4-35B-A3B](https://github.com/huggingface/blog/blob/main/qwen4.md)** ships Apache-2.0 weights, takes text, images, and video, and had llama.cpp and MLX support at launch. The interesting part for local use is that some of it can live on SSD. The 3.8B active parameters per token do **not** make it a 4B model to store or run.
- **[Amazon Ergo](https://www.aboutamazon.com/amazon-ergo)** is the other end of the scale: downloadable weights for a 1.1-trillion-parameter model, also available on Bedrock. AINews surfaced the launch. [Sebastian Raschka](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) puts it in perspective: at launch it matched a closed-model score from 175 days earlier on one index. Amazon’s own long-horizon eval shows a substantial gap to the current closed models it tested.
- **[MiniMax M4](https://www.minimax.io/blog/m4)** is a new multimodal flagship you can use through the API. The weights are **not** out; MiniMax says it plans to release them after safety evaluations.
- **[Gemini 4 Live and Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)** improved something you can feel in conversation. Google says the wait for the first translated audio fell from over three seconds to under two in its testing.

### To avoid being replaced by LLMs, do what they can’t
[Sean Goedecke](https://www.seangoedecke.com/what-llms-cant-do/)

Writing code that passes a test is one job. Deciding what you can promise, making a safe change to an old production system, and answering for it if you’re wrong is another. Goedecke makes that distinction in unusually simple words. His [new essay on disagreeing with AI](https://www.seangoedecke.com/you-have-to-be-disagreeable-to-use-ai-well/) makes it concrete: the model can catch an error and still be dead wrong about what your essay should be about.

### Which Future?
[Michael Nielsen](https://michaelnotebook.com/whichfuture/index.html)

When people say we need to balance the risks and opportunities of new technology, who gets to make that trade-off? Nielsen’s February essay asks which risks markets can handle and which need institutions that can act before anything has gone wrong. The question gets harder when the people who gain aren’t the people who bear the downside.

## Miscellaneous Links

- [AWS Greenlight goes into preview](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/) · Approved rules are checked outside the agent before an action runs. Useful because the model doesn’t get to waive the rule. It still matters whether you wrote the right rule.
- [Astral ty 1.0](https://astral.sh/blog/ty-1.0) · A Python type checker and language server Astral now recommends for production. Astral reports a median 24× speedup in OpenAI’s internal migration. One migration, not a promise for every codebase.
- [Agentic Commerce and Cart Construction](https://stratechery.com/2026/agentic-commerce-and-cart-construction/) · Ben Thompson on the part of shopping worth delegating: figuring out what solves the problem and putting the right things in the cart. You can still click Buy yourself.
- [The Organizational AI Gap](https://www.oneusefulthing.org/p/the-organizational-ai-gap) · Ethan Mollick’s team put Claude in a shared Slack channel without settling what its job on the team was. A smarter model doesn’t make that decision for them.
- [Code-driven AI illustrations](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) · Simon Willison’s kākāpō poster is an SVG. Fix the label without asking the model to redraw the bird.
- [Bob’s Company](https://lucumr.pocoo.org/2026/11/28/bob/) · Armin Ronacher’s parable about a founder who uses AI to shrink his team. The same tools also make it cheaper for someone else to compete with him.
- [How Perplexity defended against an autonomous AI attacker](https://www.perplexity.ai/en-GB/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker) · In the company’s account, AI helped piece together what happened; ordinary access controls prevented a breach. Worth keeping those jobs separate.
- [JellyKit](https://jellykit.site/) · A browser toolbox for merging PDFs, stripping image metadata, and cleaning up JSON. The site says files are processed in the browser.
