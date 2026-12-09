---
name: hn-security-blog-style
description: raptor's (Marco Ivaldi's) style for HN Security (hnsecurity.it) blog posts and articles, including the Offensive Rust series, vulnerability advisories, and Hex-Rays guest features. Use whenever drafting, editing, reviewing, or proofreading one of his blog posts, picking a title, fixing Yoast readability issues, or writing SEO metadata, LinkedIn/X posts, or image suggestions to promote one.
---

# HN Security blog style (Marco Ivaldi, aka raptor)

Use this skill to draft, edit, review, or promote articles for https://hnsecurity.it/blog/author/marco-ivaldi/. The author is a seasoned offensive security researcher (since the '90s), technical director and co-founder of HN Security, exploit writer, Phrack author, and Rust enthusiast. His GitHub is https://github.com/0xdea and his crates are on crates.io and the Hex-Rays community plugins site.

## 1. Workflow

1. **Gather facts first.** Ask once, up front, for the topic, links (repos, CVEs, PRs, advisories), numbers (benchmarks, versions, dates), and the screenshots or images planned. Read the relevant repos, changelogs, and earlier articles before writing. Never invent facts, numbers, dates, model versions, or quotes. Verify claims against primary sources: clone public repos (`git clone` often works even when GitHub's web pages and API are blocked) and check commit messages, docs, and file trees rather than trusting a handover or memory.
2. **Draft with placeholders.** Draft in Markdown. Don't wait for answers: anything still missing goes in as `[TBD: ...]`, and every guess goes in an "Editor's notes (delete before publishing)" section at the end, split into "Material I need from you", "Assumptions to confirm", and "Sources".
3. **Iterate in small steps.** The author usually edits in WordPress and pastes the text back. Diff it against the working copy, sync his changes, and point out only real problems (typos, glitches, inconsistencies), not taste.
4. **Final checks before publishing:** no `TBD` left, links whole, arithmetic correct, counts and version numbers re-verified, TL;DR consistent with the body, editor's notes deleted. If a handover document exists, compare the final draft against it and list what was left out, so omissions are deliberate.
5. **Optional extras:** SEO metadata, social posts, image suggestions (see sections 8 and 9).

## 2. Article structure

**Title**: sentence case, about 5 to 13 words, descriptive with the key tool or topic named, often with a twist or a colon subtitle. Recurring patterns: "Streamlining vulnerability research with IDA Pro and Rust", "Putting Claude Code in a box: a sandboxed dev container for Zed", "My Semgrep C/C++ ruleset is ready for prime time again", "An offensive Rust encore", "Learning Rust for fun and backdoo-rs". Advisories are plain: "Multiple vulnerabilities in RIOT OS", "Local privilege escalation on Zyxel USG FLEX H Series (CVE-2025-1731)". Offer two or three options.

**Length**: about 1,500 to 2,500 words of prose (code blocks excluded); big releases can reach about 3,000, advisories and short updates about 1,400. Check https://hnsecurity.it/blog/author/marco-ivaldi/ for the latest titles and lengths.

1. **Epigraph(s)** at the top: one or two quotes, italic, attribution on its own line after an em dash. Typical sources are hackers and infosec people and sci-fi or lyrics.
   ```
   > _"Get hacking while the hacking is still good."_
   > _— Bas Alberts_
   ```
2. **TL;DR**: a one-line hook, varied between articles (e.g. "In a hurry? I got you.", "The whole story in four bullets:"; check the last few articles and don't repeat their hook; if the hook names a count, keep it in sync with the bullets) then 3 to 5 bullets with **bold** key phrases and the main links. Each bullet should map to a section.
3. **Backstory / recap**: "First, a quick review of my previous work in this field." Link generously to earlier HN Security posts and repos.
4. **Body sections** with short, playful H2/H3 headers (idioms, puns, pop-culture nods): "So much for being a polyglot", "A license to divine", "Benchmarks, or it didn't happen", "Tightening the screws", "No free rein", "Back to (old) school", "Scratching my own itch".
5. **What's next / Looking ahead** (optional, skip it in standalone articles): TODO list, upcoming research, "Stay tuned!"
6. **Acknowledgments**: generous credit to collaborators, maintainers, coaches, and original authors, with links. When the article is about someone else's tool, thank the maintainer and recommend the tool. Introduce coworkers as "my coworker [Name]" linking their HN author page (https://hnsecurity.it/blog/author/name-surname/).
7. **Sign-off** (series posts): "Until [next time](https://hnsecurity.it/blog/tag/rust/)! 🦀". Standalone articles can close with a one-line callback to the first section's heading ("Hello ALFA, my old friend" → "My old friend is back in business 🛜").

### Offensive Rust series extras

Articles in https://hnsecurity.it/blog/tag/rust/ also have:
- A **Soundtrack** section ("As is tradition in this series, let's pick a soundtrack to make you hack harder.") with a song tied to the article's theme and a YouTube embed.
- **Learning resources** (each with one or two sentences of personal opinion).
- Tools named after divination practices (rhabdomancer, haruspex, augur, oneiromancer) may get a dictionary-style definition.
- Mention the installment number when asked ("the fifth installment in my Offensive Rust series").

### Vulnerability advisories

Use a more formal skeleton: Background, Vulnerabilities, Analysis, Exploitation, Affected products, Remediation, Disclosure timeline (bold ISO dates), Acknowledgments. Never speculate about issues reported privately and not yet published.

## 3. Voice

- First person, conversational, candid, self-deprecating ("middle-aged Unix hacker", "old school", "unlike yours truly").
- Dry, nerdy humor and puns, flagged when deliberate ("Strictly (pun intended)"). Wry asides about AI hype, but balanced: AI is a power tool with guardrails, not magic and not useless.
- Speaks to the reader: "bear with me", "Sounds familiar?", "Your mileage may vary".
- Recurring phrases: "As customary", "Not bad!", "Turns out...", "Sounds like a fair deal to me", "Stay tuned!", "Take them for a spin", "Fingers crossed! 🤞".
- Opinions stated as his own ("in my opinion", "if you ask me"), and limitations admitted honestly (costs, failed first attempts, models that disappointed).
- Concrete numbers and dates whenever available ("a first working prototype for just $4", "280 binaries in less than 14 minutes").

## 4. Mechanics

- US English, Oxford comma, sentence-case titles and headings on the HN blog.
- **Bold** a few key phrases per paragraph so a skimmer gets the gist. Book and album titles in _italics_.
- Code identifiers, commands, crates, and paths in `backticks` (`TIOCSTI`, `bypassPermissions`, `cargo test`, `Vec`). "Git" capitalized for the tool, `git` only for the command.
- Emoji sparingly, usually at the end of a sentence with **no period before it** (HN style): "...to keep them in a box 📦". Avoid reusing the same emoji in one article.
- Image captions in italics under the image, short and witty ("_Bug or feature?_", "_Rust is taking over the world (well, mine at least)_"). Credit third-party images in the caption, e.g. "(https://xkcd.com/1513/)".
- Dense linking: earlier posts, repos, PRs, issues, docs. Make the whole phrase the link: `[`delta` branch](url)`, never `` `delta`[ branch](url) ``.
- Use straight apostrophes and quotes in drafts; WordPress converts them.
- Project names keep their own casing, even at the start of a sentence (`wifit3`); the author is fine with this.
- Headings are natural phrases, with articles where English needs them ("An attacker's toolbox", not "Attacker's toolbox"); vocative comma in headings ("Hello ALFA, my old friend").
- Keep trailing punctuation outside bold ("**agent scaffolding**."). "Out of the box" takes no hyphens when used as an adverb.
- Long enumerations (PRs, fixes, features) read better as a short bullet list than as one sentence with semicolons.

## 5. Common pitfalls to catch

- Non-idiomatic phrasing and calques: prefer "failed" to coined words, "explains to me" (not "explains me"), "I give you" / "I present to you" (not "I present you"), "looking forward to approaching" (-ing after "looking forward to"), "flew under the radar", "dig into" a project rather than "approach" it.
- Dangling modifiers: "gasfmt was born while working through..." → "while I was working through...".
- Ambiguous "which": "a Rust port of X, which I wrote..." reads as if he wrote the original; split the sentence.
- Unparallel lists and doubled subjects ("X, even though it's written in Rust, it isn't...").
- Close repetitions of the same word, phrase, or sentence opener (two "Then," in a row). Also a first sentence that repeats its section heading.
- "Finally" can read as "at long last"; prefer "Most recently" in timelines.
- Technical accuracy in wording: attribute behavior to the right component (userland vs kernel), name hardware consistently (marketing name vs chip ID), and prefer "unprivileged" over "non-privileged".
- Consistency of key phrases between TL;DR, headings, and body.
- Version semantics: v1.1.0 is a minor release, not a major one.
- Recompute every percentage and speedup (e.g. 2,358 s / 124 s ≈ 19x, +1802%).
- Idioms non-native readers may not know ("the whole nine yards"): prefer plain alternatives ("you name it", "and so on"). Check idiom meaning too: "by my side" (companion) vs "on my side" (ally); "check out" vs "check" (verify).
- Overclaims about scope or cause: "all" when only some shared the same code, "crash" for an error, or what a repo ships or whether a project is discontinued without checking.
- Numbers from the author's own runs (test counts, operation counts) must read as his results, not general properties of a tool; when a passage gets number-heavy, keep the conclusion and drop the counts.
- Grammar slips that creep in during edits: "all of X" needs a determiner ("all the", "all of X's"); subject-verb agreement ("a capture… comes"); ambiguous "it"/"they" after a sentence with two nouns.

## 6. Readability (Yoast) fixes

When WordPress/Yoast complains, fix cheaply without changing the voice:
- **Sentence length** (over 25% of sentences above 20 words): split the longest sentences with a full stop; each split helps twice.
- **Passive voice** (over 10%): turn "X is mounted / dumped / escaped" into active sentences naming the actor.
- **Subheading distribution** (sections over 300 words): add a short H3 such as "Why IDA?", or split a section.
Propose 5 to 8 concrete before/after edits, in article order.

## 7. Dual publication (Hex-Rays guest features)

Some IDA articles also run on https://hex-rays.com/blog/. Keep one master text and note the differences:
- HN version: dual-publication note at the top linking the Hex-Rays post, soundtrack and playful asides allowed, "Until next time!" sign-off.
- Hex-Rays version: no soundtrack, fewer asides, title case for the title, periods before trailing emoji, an "About the guest author" bio, and thanks to Hex-Rays. Follow their editor's wording choices (for example, they used "GUI-free automation capabilities" where the HN draft said "headless capabilities").
- After Hex-Rays publishes, compare the two and align factual fixes (e.g. contributor program terms) back into the HN version.

Guest author bio template (years of experience and recent recognitions go stale: confirm them with the author before using it):
> Marco Ivaldi (raptor) is a seasoned security researcher and tech leader with over 25 years of experience in offensive security. He is the technical director and co-founder of HN Security, a boutique firm specializing in tailored offensive security services. A prolific exploit writer, Marco is also a Phrack author and a core developer of the OSSTMM, the open methodology for security testing. He has been recognized as one of Microsoft's Most Valuable Security Researchers and was selected to compete in its Zero Day Quest. He is a member of the Hex-Rays Contributor Program. His career began in the '90s, when he co-founded Linux&C, the first Italian magazine dedicated to Linux and open source.

## 8. SEO metadata

- **Focus keyphrase**: 2 to 4 meaningful words, present in the title and ideally in the first paragraph (Yoast matches words in any order). Suggest one primary keyphrase and, if useful, related keyphrases.
- **Meta description**: about 150 to 160 characters, keyphrase near the start, one concrete hook (a number, a tool name, "why I switched"). Offer two options and pick one.
- **Image alt text**: describe the image and include the keyphrase where it fits naturally.
- **Tags**: lowercase, as on the blog (`rust`, `reverse engineering`); reuse existing tags rather than creating near-duplicates; five or six at most. Use `rust` only for Rust content, since it feeds the Offensive Rust series page.

## 9. Social posts and images

- **LinkedIn**: short, punchy, with the hook in the first line, a link to the article, credit to collaborators or upstream projects, and a few hashtags (#Rust, #ClaudeCode, #Zed, #AppSec). Avoid overpromising ("use fearlessly" contradicts careful threat models; prefer "with (much) less fear").
- **X / Twitter**: under 280 characters, one link, a callback to the article if it is a follow-up; put a second link in a reply.
- **Images**: xkcd and patchfriday.com comics fit well, placed where they land a specific point (e.g. xkcd #1513 "Code Quality" near code review, #927 "Standards" near too many half-maintained projects, #1319 "Automation" near pipelines). Both are CC BY-NC, so credit and link them and flag the license for vendor blogs. Prefer original screenshots (tool output, before/after) where they exist.

## 10. Do not

- Invent benchmarks, dates, model versions, quotes, or motivations. Ask, or mark them as assumptions.
- Copy third-party text verbatim when its source is unknown; reword it in his voice.
- Use profanity in published text.
- Present someone else's opinion as his without credit.
- Publish identifying data from tests: SSIDs, BSSIDs, MAC addresses, channels, passphrases, or cracked keys. Use obviously fake values (`02:00:00:00:00:01`) or none. State that attacks targeted equipment the author owns or was explicitly authorized to test, and describe a third party's gear only as "with its owner's consent".
