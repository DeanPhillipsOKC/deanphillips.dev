# Post ideas

The owner and the `blog-update` routine both add here. When an idea becomes a draft, move it to
"Drafted" with the slug. Write a post only when the real material exists (the issue shipped and
has results).

## Waiting for material

- **When the agent's own safety check blocks the reviewer** (RepBunny #1020, #1022, #1024): the
  review agent passed clean PRs, then its session's permission check refused the merge call as
  "merge without review" (part 5, part 7, and PR #1007 and #1018 on 2026-11-05, which the owner
  merged by hand). The fix sends tier 1 and 2 through GitHub auto-merge like tier 3, so no session
  calls merge. Could be a short governance part or a section in the going-public post. Wait until
  a week of tier 1 and 2 merges have gone through the new path with no hand merges. As of
  2026-11-15 nothing has merged in the public code repo since Nov 10 (the open issues are
  all needs-review or waiting on the owner), so there's no week of merges to point to yet.
  Still true on 2026-11-22: no commits to repbunny-code since Nov 10 (`4dd5901`).
  On 2026-11-22 the new path finally ran. repbunny-code PRs #14 and #16 (tier 1 and 2) and #17
  (tier 3, owner-approved) all merged through the builder bot's auto-merge with no hand merge. That's
  one day and three merges, not a week, so keep waiting. Still nothing since (checked 2026-11-29).
  Checked 2026-12-06: the only merges since were six Dependabot PRs (#20 to #25, Dec 1 to 4). The
  builder bot merged #21, the owner's account merged #20, #24, and #25, and #22 and #23 closed
  unmerged. That's not a clean week on the new path, so keep waiting.
  Checked 2026-12-13: nothing merged in repbunny-code since Dec 4 (`main` still at `8797b72`), and
  PRs #18, #19, #26, and #27 are open. Keep waiting.
  Checked 2026-12-20: still nothing merged since Dec 4 (`main` at `8797b72`). PRs #19, #26, #27, and
  #28 are open. Keep waiting.
  Checked 2026-12-27: still nothing merged since Dec 4 (`main` at `8797b72`), and the same four PRs
  are open. Keep waiting.
- **Claude writes a neural network's weights by hand** (experiment, not started; from TLDR AI,
  2026-11-18): two articles show frontier models reading and writing network weights directly, with no
  training. Fable 5.2 hand-built an image classifier the way 1990s researchers did, and GPT-6 Astra
  worked out what a network was for from its raw weights. Small weekend version: have Claude write
  the weights of a tiny network for a toy problem (XOR, a small digit set), check it against a trained
  one, and write up how it went about it. Material exists only once the experiment has been run.

## AI, plainly (series queue)

Explainers for people who use AI but haven't looked under the hood, developers included. Keep the
visuals plain and readable for someone who hasn't read anything yet (see the 3D note under the
inference post). Owner's ideas, 2026-11-24. Suggested order:

- **Tools** (promised at the end of part 0): why a model that can only guess words can still search
  the web, read files, and run code. The model writes a request, a regular program does the work, and
  the result is pasted into the conversation. Search tools are also where "find the nearest match in a
  big space of numbers" really happens (retrieval), so the owner's original picture of inference
  belongs here.
- **The agentic loop**: the inference loop wrapped in a bigger loop of think, use a tool, read the
  result, repeat, until the job is done. Can link the Gesso agent-loop post as a real example.
- **The math of training, with nothing past arithmetic**: a weight as "how much one thing pushes
  another", slope as "how far up for each step over" (no formulas or symbols), and training as
  nudging a line, guess by guess, until it fits the dots. Builds on the DialDemo, where each dial is a
  slope. Can end on why training a big model takes weeks on thousands of chips.
- **The math of inference, and why everyone talks about Nvidia**: a spot on the map is a list of
  numbers. Comparing two spots, or scoring how well a token lines up with where the sentence points,
  is multiplying matching numbers and adding them up. Keep this separate from "find the nearest
  match", which is what search tools do. The punchline is that it's multiplying and adding,
  billions of times per word. Then the bridge: video games need the same thing (moving millions of
  points and coloring millions of pixels with the same multiply-and-add, all at once), so graphics
  chips (GPUs) were built to do thousands of simple sums at the same time. That turned out to be
  exactly what AI needs, which is why Nvidia keeps showing up in the news, the same way part 0
  connects "billions of parameters" to the dials. Check any history before using it (for example,
  the 2012 image model that was trained on two gaming GPUs).
- **Added by the owner, 2026-11-24 ("all")**, with the full suggested order:
  inference (done), text finisher to chatbot, tools, why it forgets, agents, confidently wrong,
  training math, inference math and GPUs, thinking models, then pictures. The series has no
  overview. The owner decided (2026-11-24) that the inference post is part 1, because it's a
  full tutorial and not just an intro. Tools is part 2 and agents is part 3, and the math posts
  come next as parts 4 and 5. Number later posts in the order they're published.
- **How a text finisher becomes a chatbot**: part 0 says a model only continues text, so how does
  it take turns and answer? The hidden script with user and assistant turns, the system prompt, the
  second round of training (examples people write, answers people rate), and the knowledge cutoff.
  Makes "the model writes a request" in the tools post make sense, so it goes right before tools.
  Can fold in "steering the guess" (why examples, context, and roles in a prompt work).
- **Why it forgets, and how "memory" really works**: nothing carries over between messages. It
  rereads the whole conversation each time, up to the size of its window. "Memory" features are a
  tool that pastes notes back in. Explains long chats drifting, long chats costing more, and why
  agents manage what they keep. The owner wants this as one or more posts of its own (2026-11-24),
  so it was cut from the agents post, which now only teases it. Cover the context window,
  summarizing (compaction) and other ways harnesses trim the conversation, and how that makes
  agents forgetful or flaky on long jobs (early details lost, instructions dropped). ContextMeter's
  `grow` state (the notebook filling toward the page limit, then a summary block) was built for
  the agents post and is ready to reuse. The math posts must not explain the context window.
- **Why it's confidently wrong**: a smooth guess can be false, "are you sure?" can flip the answer,
  and what actually helps (search tools, citations, checking work). After tools.
- **"Thinking" models**: the same loop writing scratch work before the answer, not a new kind of
  brain. After the inference math post.
- **Steering the guess**: why examples, context, and roles in a prompt change what comes next.
  Its own post, or a section of the chatbot post.
- **How AI makes and edits pictures** (the owner asked for it, 2026-11-25): a different machine from
  next-word guessing, as a contrast. One post, or two if it runs long (making, then editing).
  - Making: most image generators start from pure static and remove a little noise at a time,
    steered by your words, until a picture is left (diffusion). Training is the reverse. Add noise
    to real photos, and learn to guess the noise. A natural visual is a strip of frames going from
    static to a picture.
  - Editing: noise only the part you painted over, and let the rest steer it back (inpainting).
    "Make the sky purple" edits work the same way, steered by the new words.
  - Accuracy: not every generator is diffusion. Some newer ones build an image piece by piece, a
    lot like next-word guessing, so say "most", and check what's current before writing.
  - Optional: how a chatbot "sees" a photo you upload (the image is chopped into patches that
    become tokens, part 1's idea again). It could be its own short post instead.
- **Format idea**: a card-based "AI, plainly" field guide in the style of the OWASP page (one concept
  per card, same parts on every card, each card shareable on its own), with each card linking to the
  post that goes deep. Decide with the owner before building.

## Drafted

- **My AI workday** (owner's idea, 2026-12-15): `ai-workday`, one standalone post (no series; the owner
  asked on 2026-12-16 to fold a three-part draft into one shorter post, cut "What broke", and keep the
  plugin section small and about the always-visible task count). From the owner's reference pack and
  plugin addendum (sent from his work email, not in the repo). Keep the employer, its industry,
  coworkers, vendors, and internal systems out. Sample tasks are invented. No time-saved figure exists,
  so never claim one. Figures as of 2026-12-15 (25 skills, 302 triage items since 2026-10-26).
- **AI, plainly: inference** (owner's idea, 2026-11-23): `ai-plainly`, part 0 of a new `ai-plainly`
  series explaining AI to non-developers with the Feynman technique. Drafted 2026-11-23 and
  published the same day (after an adversarial beginner review, PR #73). Opens with the owner's own first explanation (search the training data as vectors) as the gap
  the technique finds. Interactive pieces: NextWord (the opening animation with probability bars, also recorded as the social
  video `public/video/ai-plainly-reel.mp4` by `scripts/video/next-word-reel.mjs`), StudyVsExam,
  TokenSplit, WordMap, AttentionDemo, BeTheModel, and a GuessCards quiz. All percentages and IDs are
  labeled as made up. Next parts it promises: tools (web search, files, running code), then agents.
  A 3D token cloud with a glowing "thought" point and a blue trail was tried for both the post and the
  reel (PRs #70, #71) and dropped by the owner on 2026-11-23. It looked cool but cluttered, hid the
  picked words, and made inference feel mysterious, which works against a series meant to demystify
  it. Keep this series' visuals plain and readable for someone who hasn't read the post.
- **Going public** (RepBunny #937, #942, #943, #944, #945, #946, #947, #949): the `going-public`
  series, drafted 2026-11-10 with the owner as unlisted drafts. `going-public` (part 0, why the
  code is public and the backlog isn't, the snapshot, the license), `going-public-cutover` (part 1,
  the day of the move and what broke), and `going-public-minutes` (part 2, absorbs the parked
  `ai-governance-bill` material, then per-PR e2e and the lanes choosing where e2e runs). Wait about
  a week before publishing so it can say the first public releases and lane PRs held up. As of 2026-11-15, v1.0.37 and
  v1.0.38 shipped from the public repo and its PRs #6 to #13 merged by Nov 10.
  Nothing merged there again until Nov 22, when PRs #14, #16, and #17 went through auto-merge
  (checked 2026-11-29). A third public release followed, tagged `store/v1.10.0` on Nov 25 (at `8687e63`),
  so the "held up" line now has three releases to point to (store v1.9.1 and v1.9.2 on Nov 9, v1.10.0). On
  publish: an OG image, the homepage's "How I build" testing line and the "RepBunny is the one you
  can try yourself" note (the code is public now). The resume already covers e2e on every pull
  request and the public code (updated 2026-11-10). `ai-governance-bill` stays an unlisted draft.
- **Backups with no servers** (RepBunny #432, #869, #871, #874, #875): `ai-delivery-team-backup`, part 7. Drafted
  2026-11-01 by the routine. The review agent caught the lost-phone overwrite on PR #870, then the
  copy went on by default the same morning. Published 2026-11-02 (PR #35). The overview's
  "seven-part" description is in Freshness PR #41.
- **The adversarial review agent** (RepBunny #374): `ai-delivery-team-review`, part 5. Drafted
  2026-10-18, Publish PR #5.
- **Sprint review videos** (RepBunny #605, #606, #607, #663, #664, #668): `ai-delivery-team-sprint-review`,
  part 6. Drafted 2026-10-19 with the owner, before a review with a "change" or "pull" existed;
  it embeds a sample cut in Jessica's voice (`public/video/sprint-review-sample.mp4`). Freshness:
  once a review sends a change back, add it to the reply section (done in Freshness PR #31,
  the v1.5.0 review that pulled the guided first workout).
- **From self-merged to governed, with a threat model** (RepBunny #689, tracking #688): became the
  `ai-governance` series (`ai-governance`, `ai-governance-threat-model`, `ai-governance-hole`),
  written with the owner and published 2026-10-22.
- **What governance cost in Actions minutes** (RepBunny #904, #905): `ai-governance-bill`, part 3
  of the governance series. Drafted 2026-11-04 with the owner, then **parked by the owner the same
  day** (Publish PR #39 closed): the going-public story is the better frame. Stays an unlisted draft;
  reuse its material there. Freshness: after a full month under
  the guard, update "Two days in" with the month's total and whether the cap of 10 changed.
