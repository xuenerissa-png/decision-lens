# Example 3 · Technical Architecture Decision

**Scenario**: A team is choosing between building their own auth system vs. using a third-party provider (Auth0 / Clerk / Supabase Auth).

**User prompt**:
> Review this for us. We're a 3-person team building a B2B SaaS. Trying to decide if we build auth ourselves or use Clerk. Costs are a factor but not the main one.

---

## Output (Full Version · Architecture-Focused Lens)

### 1. Internal Consensus

- For a 3-person B2B team in 2026, **building auth from scratch is almost never the right call** for the launch phase
- Auth is a "looks simple, is actually a swamp" category (password reset edge cases, SSO, MFA, session management, account linking, breach response)
- Cost is the obvious axis; the real axes are **team focus** and **enterprise-readiness lock-in**

### 2. Key Disagreements

**Disagreement A — "Provider lock-in severity"**
- Some argue: Clerk lock-in is real. Migration off auth providers is famously painful. Build flexibility now.
- Others argue: 3-person teams overestimate lock-in cost. By the time you'd want to migrate, you have funding to hire someone to do it.

**Disagreement B — "B2B enterprise requirements"**
- Some argue: B2B means SAML / SCIM / SSO are coming. Clerk handles these — DIY would be a year of work.
- Others argue: Most B2B SaaS in early stage doesn't need enterprise auth for 18+ months. Optimize for now.

### 3. Role Opinions

- **Systems Architect**: Build-your-own auth in 2026 is signaling something — usually "we like control" or "we don't trust vendors." Both are red flags for a 3-person team that should be shipping product.
- **Product Lead**: Every week spent on auth is a week not spent on the actual product differentiation. For B2B, your differentiation is never auth.
- **Business Realist**: Clerk pricing scales with MAU. At >10K MAU, costs become meaningful. But you'll have revenue by then.
- **Risk Reviewer (dissenter)**: The real risk isn't "wrong choice" — it's "treating this as a one-time decision." Pick something, document why, set a trigger to revisit (e.g., "review at $X MRR or Y MAU"). Don't pretend the decision is permanent.
- **Execution PM**: Whichever you pick, **set up the abstraction layer on day 1** so the provider is swappable. 2-day investment, saves months later.
- Marketing, UX, cognitive, data experts have no new input for this question.

### 4. Main Risks

1. **DIY risk**: Auth bugs are security incidents. A single password reset edge case can mean account takeover.
2. **Lock-in risk**: Provider price hike, acquihire, or shutdown forces a painful migration
3. **Hidden enterprise risk**: First enterprise customer asks for SAML 3 months in — DIY means 2 months of work, third-party means flipping a switch
4. **Abstraction tax**: Over-engineering an abstraction layer "in case we switch" can cost more than the migration itself

### 5. Recommendation

**Primary recommendation**: Use a third-party provider (Clerk or equivalent) for launch.

Specifically:
1. **Pick Clerk** if you value developer experience and React-first ecosystem
2. **Pick Supabase Auth** if you're already on Supabase (the integration is the value, not auth itself)
3. **Pick Auth0** if you have enterprise design partners breathing down your neck on day 1

Implement with a **thin wrapper layer** — `lib/auth.ts` that exports your own `signIn / signOut / getUser` functions calling the provider underneath. 2-day investment. Makes provider-swap a localized refactor instead of a codebase-wide rewrite.

**Set a review trigger**: re-evaluate at **$50K MRR or 10K MAU**, whichever comes first. At that scale, the cost-of-build analysis changes.

### 6. Decisions Only You Can Make

1. **Enterprise timeline**: Do you have a B2B deal in pipeline that requires SAML/SCIM in the next 6 months? If yes, that decides the provider (Auth0 or WorkOS), not the build/buy question.
2. **Team's auth muscle**: Has anyone on the team built production auth before? If yes, "DIY for control" becomes more defensible. If no, don't romanticize it.
3. **Data-residency / compliance requirements**: Any customer requirement that prevents third-party auth (e.g., HIPAA strictly self-hosted, certain EU clients)? If yes, the decision is forced — but check before assuming.

### 7. Next Actions

- [ ] (You, this week) Confirm enterprise timeline by asking 3 prospects directly about SSO expectations
- [ ] (You, this week) Check any compliance / data-residency constraints with your top 5 target customers
- [ ] (Tech Lead, week 1) Spike Clerk + Supabase Auth integrations side-by-side (1 day each)
- [ ] (Tech Lead, week 1) Build the `lib/auth.ts` wrapper layer regardless of choice
- [ ] (Team, week 2) Document the decision + review trigger in `docs/decisions/0001-auth-choice.md` for future-you

---

## What This Example Demonstrates

- The framework refused to treat this as a "permanent" decision — risk reviewer insisted on a review trigger
- Execution PM contributed the **abstraction layer** suggestion that protects against the lock-in risk without over-engineering
- Decision questions distinguished between **forced constraints** (compliance) and **judgment calls** (timeline, team capability)
- The recommendation gave specific provider choices conditional on the user's actual situation, not a generic "use Clerk"
