# jd-resume-tailor

A Claude skill that tailors a resume to a pasted job description (JD).

It scores existing resume .docx files against the JD, reports the best match and the honest gaps, asks which gap items are actually true, then builds a tuned .docx using only confirmed facts. It checks the result (page count, page images, unconfirmed-term grep, keyword score) before sending it.

## Files
- `SKILL.md`: the skill itself (frontmatter plus instructions).

## Resume kit
The skill works from four markdown files that it creates, after asking first, when they are missing: `candidate-profile.md`, `work-history.md`, `confirmed-experience.md` and `resume-rules.md`. They hold personal career details, so they are never stored in this repo.

## Use
Add `SKILL.md` as a skill in claude.ai (Settings, Skills), or place the folder where your Claude client loads skills. Then paste a JD and ask "which resume for this JD".
