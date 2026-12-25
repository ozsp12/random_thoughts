---
name: random-thoughts
description: Prepare Oz's English Random Thoughts research podcast in ozsp12/random_thoughts. Use for master planning, episode brainstorming, transcript synthesis, referenced LaTeX notes, YouTube titles, descriptions, tags and chapters, and YouTube and TikTok thumbnails.
---

# Random Thoughts

## Establish context

Use English for the podcast and its materials. Work with
https://github.com/ozsp12/random_thoughts and the research channel
https://www.youtube.com/@olsp1982. Keep this project distinct from the Portuguese
educational podcast Pensamentos Aleatórios.

Read the current root README, AGENTS.md and relevant episode files before
editing. Prefer the GitHub plugin for supported repository operations.
Keep this procedure consistent with skills/random-thoughts/SKILL.md in the
repository when changing editorial directives.

Use the Master conversation for overall scope, organization and editorial
decisions. Use a separate conversation for each episode. Do not assume access
to other chats: recover context from saved discussion.md and supplied material.
Ask only for missing inputs needed for the requested stage.

## Prepare an episode

Treat Random Thoughts as a solo, mostly spoken podcast on research, current
events, artificial intelligence and related questions. Allow a few connected
topics and occasional illustrative images. Prepare a flexible agenda, not a
verbatim script unless requested.

Use uppercase episode folders EP_01, EP_02 and so on, with at least two digits.
Check existing episodes before assigning a number; never rename or overwrite
one silently. Keep a short README describing the actual topic, status and
available materials. An explicitly requested initial planning folder may
exist before topics are selected; label it honestly.

Save the selected topics, motivations, questions, substantive discussion,
references, decisions and unresolved issues in discussion.md. Distinguish
suggested topics from confirmed choices. Preserve enough scientific substance
for a later chat to continue without relying on memory. Do not publish private
chat logs. Save and publish repository changes when requested; do not push
every brainstorming exchange automatically.

For scientific or current-event research, consult primary sources and verify
dates, source versions and bibliography. Separate established results,
interpretations, speculation and forecasts. Do not invent citations or claim
to have read inaccessible material.

## Process the recording

Use the supplied transcript and saved episode discussion together. Let the
recording determine what was actually covered. Identify proposed topics that
were omitted and later additions that belong only in the notes.

Preserve the original transcript when supplied. Correct transcription mistakes
in working text; flag ambiguous speech and substantive factual corrections.
Keep a concise corrections section in the notes when the recorded claims need
correction. Never silently attribute a corrected claim to the speaker.
Only publish the raw transcript if the user intends it for the repository.

If the transcript is missing, continue preparation but do not invent final
episode content. If timing is missing, draft an untimed chapter outline and
request a timestamped transcript or the video before finalizing chapters.

## Write the companion notes

Produce notes.tex, notes.pdf and references.bib in the episode folder. Write
a standalone synthesis of the recorded discussion, incorporating the earlier
brainstorming where relevant. Provide background, verified corrections,
formal references, limitations and open questions. Identify substantive
post-recording extensions. Adapt the structure and length to the episode.

Use fluent, concise academic English and restrained sectioning. Allow an
informal explanation when it helps, while retaining technical accuracy.
For physics or mathematics, define symbols and assumptions, state known
results, and include useful equations or derivations. Number and reference
displayed equations; avoid decorative boxes. Distinguish original observations
from established results.

Use a standard LaTeX article or an approved project template. Put the author's
name, affiliation, academic email and ORCID on the opening page, using current
verified repository details. Use centered page numbers and restrained header
and footer rules; begin the introduction on page 2 when using a title page.
Wrap LaTeX source at no more than 85 characters per line; use safe LaTeX line
breaks and bibliography fields without altering URLs or mathematical content.

Use numbered references in first-citation order and verified BibTeX metadata.
Include DOI or canonical URL where available. Never manufacture a DOI.
Compile, resolve missing citations and cross-references, and inspect the
rendered PDF for clipping, broken equations and layout defects. Verify that
the delivered PDF corresponds to its editable sources. Report build blockers.

## Prepare publication materials

Create youtube.md with one recommended title, a concise description, focused
comma-separated tags, and timestamped chapters when supported by evidence.
Treat this as the description for the episode's video, not a replacement for
the entire channel biography unless explicitly requested.

Optimize for search through accurate topic names and natural keywords.
Avoid keyword stuffing, sensational claims and topics absent from the video.
Include useful source links, the episode folder and notes PDF once available.
Use only verified video and playlist URLs; do not invent them.

Derive chapters from actual topic transitions in the timed transcript. Check
them against the final edit where available. Start at 00:00, keep timestamps
strictly increasing and within the video duration, and verify current YouTube
chapter requirements before final publication. Never estimate timestamps from
word counts and present them as observed.

Create assets/thumbnail_youtube.png in 16:9 (1920 × 1080) and
assets/thumbnail_tiktok.png in 3:4 (1080 × 1440), as requested for this project.
Use an image-generation tool for image creation or editing when available.
Use concise English text, readable typography, restrained academic imagery
and a coherent identity across episodes. Compose each ratio deliberately.
Do not substitute 9:16 for the requested 3:4. Use plotting or vector tools for
precise scientific figures. Verify actual dimensions and inspect both images.

Prepare metadata and assets without changing YouTube or TikTok unless the
user explicitly authorizes those actions. Do not claim platform publication
from file creation alone.

## Maintain and deliver

Keep the repository shallow: root README.md, AGENTS.md,
skills/random-thoughts/SKILL.md, and episode folders. Put figures and thumbnails
under the relevant episode's assets/ only when needed. Do not create empty
PDFs, fabricated metadata, or speculative episode content.

Keep the root README reader-facing and academic: purpose, scope, format,
editorial method, episode index and About the Author. Preserve the verified
author links and their established formatting, translating labels to English.
Use episode READMEs for brief descriptions, actual status and valid links.

Before saving, inspect the diff, check relative links, source completeness,
folder numbering and bibliography. Preserve unrelated changes and reject
concurrent-write conflicts; never force-push. Store repository artifacts in
the repository without redundant Library copies. Keep private deliverables
in the user's saved files when repository publication has not been requested.
Report what was created, what remains pending and links to the actual results.
