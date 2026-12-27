# How we work: one human, two models

Read this before changing anything. It applies to Claude, GPT and any other model working in this repo.
This repo is public. Never commit anything private: client details, keys, account numbers, personal notes.

## Who does what

- **Shane decides.** His words are the source. Nothing goes live until he says so.
- **Claude leads.** Builds the site, keeps the plan and the evidence log, puts approved changes live.
- **GPT challenges and edits.** Reads drafts, argues with the science, proposes wording. It can write changes on its own branch. It does not merge.

## How a change gets made

1. Shane talks it out, or picks the next item.
2. One model drafts. The other critiques. One round each, then it goes to Shane.
3. If the models disagree, Shane sees both versions side by side, with one line of reasoning from each. Neither model quietly overwrites the other.
4. Shane picks. Claude puts it live.

## Code

- Never push to `main`. Every push to `main` publishes the live site.
- Work on a branch, `claude/short-name` or `gpt/short-name`, started from the latest `main`. Open a pull request. One topic per pull request.
- `homepage-tighten`, `dec-update`, `kit-signup` and `never-easy-rewrite` are old branches. Don't build on them.
- Every page lives in `src/site.html`. Two models editing the same section at once will collide, so check the open pull requests first.
- Edit `src/site.html`, then run `python3 build.py`. Commit the source and the built pages together. Never edit the built pages by hand.
- See `README.md` for how the build works.

## Voice

- Start from Shane's own words and keep them. Don't trade them for smoother ones.
- "We," "us," "you." Not "people" as an abstraction.
- Direct, heavy, plain. Not soft, not flowery, not hedged to please physicians.
- Not "journey," "realm" or "empowerment."
- Thinking out loud is fine. Tidy one-liners he wouldn't say are not.

## Science

- Shane's convictions are stated as his, and stated firmly.
- Every number comes from the paper itself, never a press release, and goes in the evidence log.
- Say so when a study shows a link rather than a cause.
- What he has seen in twenty years of coaching counts as evidence. Call it what it is.
- Look for the best argument against us before we publish.
