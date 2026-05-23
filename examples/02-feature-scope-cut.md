# Example 2 · Feature Scope Decision

**Scenario**: A product team is debating whether to add an in-app community feature to a productivity app before launch.

**User prompt**:
> Multi-role review please. Our investors want us to add a community feature before launch — they think it'll drive retention. The team is split. We have 6 weeks to launch.

---

## Output (Full Version · 7 Sections)

### 1. Internal Consensus

- Community features **do** drive retention when they work, but most fail
- 6 weeks is not enough to build a community feature AND polish the core product
- Investor input is signal, not instruction — they're pattern-matching from other portfolio companies

### 2. Key Disagreements

The most important section. There are two real disagreements:

**Disagreement A — "Now vs. Later"**
- Some argue: build the hooks now, fill in the community feature post-launch. Architecture is easier upfront.
- Others argue: a half-built community feature on launch day is worse than no community feature. Empty rooms repel users.

**Disagreement B — "What investors actually want"**
- Some read it as: "investors literally want a community feature." Build it.
- Others read it as: "investors are signaling concern about retention." Address the underlying concern with whatever lever works best — retention emails, onboarding rewrite, daily-use rituals — not necessarily community.

### 3. Role Opinions

- **Product Lead**: The 6-week budget is for **the one feature that defines this product**. Community is not that feature for a productivity app — focus and individual flow is.
- **UX Expert**: An empty community on launch day creates a "ghost town effect" that's hard to recover from. Worse than not having it.
- **Marketing Expert**: "Community" is a great pitch deck word but a hard launch-day reality. Don't promise what you can't show.
- **Risk Reviewer (dissenter)**: The real risk isn't "we built community wrong" — it's "we cut the wrong corner and our core product is also half-baked." 6 weeks for two big things means both are mediocre.
- **Business Realist**: Investor concern about retention is real and should be addressed — but with a retention solution, not necessarily a community feature.
- Cognitive scientist, architect, picky user representative have no new input for this question.

### 4. Main Risks

1. **Ghost-town risk**: Community on launch day with no users feels broken and damages first impression
2. **Focus dilution**: Both the core product and the community end up at 70% quality instead of one at 100%
3. **Investor misread**: Building literal feature without understanding the underlying concern means you might solve the wrong problem
4. **Post-launch lock-in**: Once a community feature ships, removing it later is politically painful even if data says remove

### 5. Recommendation

**Primary recommendation**: Do not build community for launch. Instead:
1. Address the investor's underlying concern (retention) with a focused **onboarding + first-week-engagement plan** (achievable in 6 weeks alongside polish)
2. Architect a "community-ready" hook (a single shared object in the data model) so adding community in V2 is cheap
3. Have a direct conversation with the investor: "We heard the retention concern. Here's what we're shipping instead, and here's how we'll measure if it works. Community is V2 if these metrics fall short."

**Alternative if rejected**: Build a deliberately tiny community feature (one Slack-style channel, no profiles, no DMs). Launch it 4 weeks after main launch when you have ~500 users, not on day 1.

### 6. Decisions Only You Can Make

1. **Investor relationship tolerance**: Are you comfortable pushing back on this specific investor? If saying "no" damages a critical relationship, the math changes.
2. **Retention metric you'll commit to**: What concrete number must you hit at week 4 / week 8 to prove the "non-community retention plan" worked? Without this, the investor will keep pushing.
3. **V2 timeline reality**: Is "community in V2" a real commitment or a placating phrase? If you have no intent to build it ever, say so now — don't ship false promises.

### 7. Next Actions

- [ ] (Founder, this week) Decide investor pushback comfort level — direct conversation or written memo?
- [ ] (Product Lead, this week) Define week-4 and week-8 retention targets with the team
- [ ] (Tech Lead, this week) Spec the "community-ready hook" in data model — must be <2 days of work
- [ ] (Founder, week 2) Have the investor conversation with the alternative plan in hand
- [ ] (Team, weeks 2-6) Execute the focused retention plan (onboarding + first-week engagement)
- [ ] (Founder, week 8 post-launch) Review retention numbers vs. targets — community decision becomes data-driven

---

## What This Example Demonstrates

- The framework distinguished "literal investor request" from "investor's underlying concern" — surfacing the most important question they hadn't asked
- The recommendation gave a specific alternative path, not just "don't do it"
- Decision questions force the user to think about **relationship tolerance** and **honest commitment** — things they probably hadn't articulated
- Dissenter role identified the second-order risk ("both things end up 70%") that a single-stance answer would miss
