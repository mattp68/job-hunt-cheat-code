# Job Hunt Cheat Code — a Claude Skill

Turn a job posting into a **tailored resume** and a **plan to actually land the role** — because applying through job boards alone almost never works.

You give it one thing: a link to a job (or a pasted description). It gives you back three:

1. **An honest fit assessment** — Strong / Moderate / Stretch, the biggest objection an interviewer will raise, and whether that's something resume tailoring can fix or a real gap you should hear about.
2. **A truthfully tailored resume** — reworked and reprioritized for that specific job, as a `.docx`. It never invents experience; every claim traces back to your real resume.
3. **An outreach game plan** — real, verified people to contact, a two-week sequence, and copy-ready messages (LinkedIn notes, DMs, email) — because a resume in a human's hands beats a resume in an ATS pile.

The "cheat code" isn't cheating. It's doing the two things the other 800 applicants won't: telling the truth with precision, and talking to actual humans instead of a submit button.

> Part of the **"30 Days of Claude Skills you'll actually use"** series.

## What's in here

```
job-hunt-cheat-code/
├── SKILL.md                              # the skill itself
├── references/
│   ├── outreach-playbook.md              # the outreach strategy engine
│   ├── baseline-resume.template.md       # ← copy to baseline-resume.md, fill in your resume
│   └── candidate-profile.template.md     # ← copy to candidate-profile.md, fill in your assets
└── examples/
    └── EXAMPLE-filled-profile.md         # a worked (fictional) example
```

## Setup (2 minutes)

This skill is personalized to **you**, so before first use you fill in two files:

1. Copy `references/baseline-resume.template.md` → `references/baseline-resume.md` and paste in your real resume.
2. Copy `references/candidate-profile.template.md` → `references/candidate-profile.md` and fill in the assets a resume usually undersells — audience, side projects, communities, anything that makes you an unusual candidate. See `examples/EXAMPLE-filled-profile.md` for a filled-in sample.

Those two files are yours and personal — they're gitignored by default so you don't accidentally commit your own resume to a public fork. (You can still track them in a private repo if you want; just remove the lines from `.gitignore`.)

## How to use it

Once it's installed as a skill in Claude, just invoke it and drop a link:

```
/job-hunt-cheat-code
https://link-to-the-job-posting
```

It fetches the posting (with fallbacks for login-walled sites like LinkedIn), asks a couple of clarifying questions only if they'd change the positioning, and then produces the fit call, the resume, and the plan.

## Installing as a Claude Skill

Skills are folders with a `SKILL.md`. To use this one, add the `job-hunt-cheat-code/` folder wherever your Claude environment loads skills from. If you have the packaged `.skill` file, you can install that directly instead.

## The two rules it won't break

- **It never fabricates resume content.** Every claim maps to your real record. A resume that wins an interview it can't survive isn't a win.
- **It never invents people.** Every named outreach target is verified by a live search. When it can't verify someone, it hands you the exact searches to run instead of a made-up name.

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, remix it for your own job hunt.

## Credits

Built by Matt Paige ([@mattpaige](https://www.linkedin.com/in/mattpaige/)). The clarifying-question approach was inspired in part by a resume prompt from Sabrina Romanoff.
