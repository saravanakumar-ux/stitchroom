# Stitchroom

**Drop in a photo. Watch it get stitched, thread by thread.**

<a href="https://stitchroom-preview-event.vercel.app/"><img src="https://saravana.dznrfolio.in/github-profile/stitchroom.gif" alt="Stitchroom" width="100%"></a>

**[Try the live demo →](https://stitchroom-preview-event.vercel.app/)**

## The problem

Event experiences often feel digital and disposable. Stitchroom turns any picture into something that feels handmade, which people want to keep and share.

## What it does

- Drop in any image
- Watch it turn into embroidery, stitch by stitch
- Recolor and animate the result

## Run it

The whole playground ships as one self-contained file, [`index.html`](index.html): open it in a modern browser, no install or build step. It is the single-file build of the app, including its stitch library and colour presets.

## How I built it

I design the way I'd brief a team, then let AI do the typing.

1. **Direction first.** Built for interactive event experiences: it had to feel crafted, run on a laptop at a booth, and need no instructions.
2. **Procedural passes.** The stitch canvas first, then image-to-stitch, then recoloring and motion. Each pass is checked in the browser before the next one starts. No one-shot mega prompts.
3. **Decisions saved, not re-explained.** Every choice I approve goes into a saved decisions file and a reusable skill, so the next session starts from them instead of re-deciding. Fewer wasted tokens, and the design direction holds from the first pass to the last.
4. **Verified by running it.** Each pass is checked in the browser with real photos before the next one starts.

---

<sub>Designed and built by [Saravanakumar](https://github.com/saravanakumar-ux), with AI as a building partner. MIT licensed.</sub>
