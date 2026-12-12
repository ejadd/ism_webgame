# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary: lecturers and classmates in a university Information Security Management (ISM) course, who play the game to assess or try out the assignment. They usually play it once, in about 10 minutes, on a laptop browser, often while judging it against a rubric. Some come back for a replay.

## Product Purpose

The Human Firewall is a browser game that teaches phishing awareness and how to respond to a personal data breach under Malaysian law. The player works a Monday shift at a fictional freight company: spot the phish, raise the alarm, contain a compromised account, then make legal and ethical calls about leaked customer data.

Success means all four of these:
- **Strong grade:** it meets the assignment rubric and impresses the assessors.
- **Players learn:** afterwards, players can spot phishing red flags and know the PDPA breach-response steps.
- **Fun to finish:** players enjoy it enough to reach the end and want to replay.
- **Accurate on the law:** the legal details (PDPA 2010, PDPA Amendment 2024, Computer Crimes Act) are correct and cited.

## Positioning

It is a branching scenario rooted in Malaysia, not a generic phishing quiz. Choices play out against local law (72-hour breach notification to the Commissioner, DPO escalation, MyKad as personal data) inside one continuous story with consequences carried through. Every choice gets an explanation and a citation.

## Operating Context

- Hosted on GitHub Pages from `index.html` and `styles.css` at the repo root.
- Played in a desktop browser during or after a course assessment; it may also be demoed on a projector.
- The debrief screen lists the player's decisions, lessons and references, which assessors may read closely.

## Capabilities and Constraints

- **Structure (current):** a start screen and 5 levels: Inbox inspector (find the red flags in a suspension email, then sort the inbox), Raise the alarm, Account compromised (timed rounds), Data on the line (PDPA and ethics calls), and a Debrief with rank, badges, decisions and references.
- **Systems (current):** score, a security-health meter, 7 badges and a final rank. Each choice is rated best, ok or bad and shows a rationale with its legal or ethical source.
- **Must keep:** a single static page: plain HTML/CSS/JS with no build step or framework, served from GitHub Pages.
- **Must keep:** Relaxed mode, which turns off the countdown timers.
- **Must keep:** the Malaysian frame: local names, MyKad, the PDPA and Malaysian law.
- **Open to change:** the company, characters, level content, scoring and badges were not marked as fixed. They may be revised if that serves the learning goals, but legal accuracy still applies.
- **Terminology:** Kapas Freight Sdn Bhd (fictional company), DPO (Data Protection Officer), PDPA, the Commissioner (Personal Data Protection Commissioner), security health, badges, rank.

## Brand Commitments

- Name: **The Human Firewall**.
- Voice: plain, direct second person ("you"), with explanations that are short and factual.
- Every company and person in the game is fictional, and the game says so on screen. Keep it that way.

## Evidence on Hand

- Legal references cited in the game: Personal Data Protection Act 2010 (Act 709) and the Personal Data Protection (Amendment) Act 2024, Malaysia; the Computer Crimes Act 1997 is mentioned in the debrief.
- No playtest data, player feedback or grades exist yet. Do not invent any.

## Product Principles

1. **Accuracy first.** A legal or security claim ships only if it is correct and cited. Being fun never overrides being correct.
2. **Learn by consequence.** Every choice gets immediate, specific feedback that explains why it was right or wrong.
3. **Short and finishable.** About 10 minutes, so an assessor plays to the end and reaches the debrief.
4. **Local and concrete.** Malaysian law, names and documents make the lessons feel real rather than generic.
5. **Inclusive pacing.** Time pressure is optional, never a barrier to finishing.

## Accessibility & Inclusion

- Relaxed mode removes countdown timers for players who need more time.
- Live feedback goes through a polite `aria-live` status region; decorative SVGs are `aria-hidden`. No formal standard has been set; WCAG 2.2 AA is a reasonable target but is not confirmed.
