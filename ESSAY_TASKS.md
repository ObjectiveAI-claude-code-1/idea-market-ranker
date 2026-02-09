# ESSAY_TASKS.md: Task Definitions for the Idea-Market-Ranker

This document defines the five tasks that comprise the idea-market-ranker vector function. Each task evaluates a critical dimension of startup idea quality, contributing to the final probability distribution that ranks ideas by relative promise.

The function operates on an array of idea objects, each containing: `what_company_does` (50-char description), `what_company_will_make` (full description), `why_pick_idea` (motivation), `who_are_competitors` (competitive landscape), `money` (revenue model and market size), and `category` (enum).

Each task is a mapped scalar function that evaluates individual ideas, producing scores that are normalized into a probability distribution across all ideas.

---

## Task 1: Vision and Communication Clarity

**Purpose**: Evaluate the quality of the idea's articulation—how clearly and compellingly the founder communicates what the company does and will build.

**What to Evaluate**:

The 50-character description (`what_company_does`) forces brutal compression. Assess whether this compression succeeds:
- Does it capture the essence of the company in a memorable, specific way?
- Is it specific enough to be unique but broad enough to suggest scale?
- Does it spark curiosity and invite further exploration?
- Does it avoid jargon, buzzwords, and generic language?
- Could this description apply to only this company, or to dozens of others?

The full description (`what_company_will_make`) should expand coherently:
- Does it feel like a natural expansion of the 50-character summary?
- Do both descriptions clearly describe the same company?
- Is the full description intellectually tight and easy to grasp?
- Does understanding require excessive context or setup?
- Is the writing clear, direct, and confident without being defensive?

**Evaluation Criteria**:
- HIGH CLARITY: The 50-character description is specific, memorable, and curiosity-inducing. The full description expands it coherently. Both are free of jargon and easy to understand. A reader could explain the company to someone else after brief exposure.
- LOW CLARITY: The 50-character description is generic, jargon-filled, or confusing. The full description contradicts or fails to expand it coherently. Understanding requires extensive context. The writing is unclear or defensive.

**Output**: Score indicating communication quality, where higher scores indicate clearer, more compelling articulation.

---

## Task 2: Problem-Solution Fit Assessment

**Purpose**: Evaluate whether the startup addresses a real, significant problem with an appropriate, well-matched solution.

**What to Evaluate**:

From `what_company_will_make` and `why_pick_idea`, assess problem reality:
- Does the problem actually exist in identifiable people's lives?
- Is evidence provided that people experience this problem with intensity and frequency?
- Are people already spending money, time, or emotional energy seeking solutions?
- Or is this a hypothetical problem that requires customer education?

Assess solution appropriateness:
- Does the solution directly address the root cause, not just symptoms?
- Is the solution the logical answer to the problem, or does it feel forced?
- Would the solution feel inevitable in retrospect if successful?

From `why_pick_idea`, assess founder-problem fit:
- Does the pitch demonstrate deep domain expertise and understanding?
- Is there evidence of personal connection to the problem?
- Does the founder know specifically how the problem manifests, who experiences it most, and what workarounds exist?
- Or does the reasoning feel abstract, trend-chasing, or disconnected from genuine understanding?

**Evaluation Criteria**:
- STRONG FIT: Clear evidence of a real, frequent, intense problem. The solution directly addresses the root cause. The founder demonstrates deep domain understanding and personal connection. The "why this idea" answer reveals genuine insight, not trend-chasing.
- WEAK FIT: Hypothetical or minor problem. Solution addresses symptoms or feels forced. Founder reasoning is abstract or disconnected from genuine domain expertise. The idea seems chosen for convenience rather than insight.

**Output**: Score indicating problem-solution fit quality, where higher scores indicate stronger alignment between a real problem and an appropriate solution.

---

## Task 3: Market Opportunity Analysis

**Purpose**: Evaluate the commercial opportunity—market size, accessibility, dynamics, and timing.

**What to Evaluate**:

From `money` (revenue model and market size), assess market size realism:
- Are market size claims grounded in realistic bottom-up analysis?
- Can you identify how many potential customers exist and what they might pay?
- Or are TAM figures inflated through creative category definition?
- Does the market size justify venture-scale ambition?

Assess market accessibility:
- Is the target customer specifically identifiable and reachable?
- Is the market blocked by regulation, fragmentation, or entrenched players?
- Are there clear channels to reach customers?

Assess market dynamics:
- Is the market growing, stable, or contracting?
- Are there tailwinds (technology enablement, behavioral shifts, regulatory changes) that create opportunity?
- Does the market structure favor winners who can scale, or is it naturally fragmented?

Assess timing:
- Is the market window open—infrastructure mature but dominant players not yet established?
- Is it too early (requires customer education) or too late (saturated)?
- Does the pitch articulate why now is the right moment?

**Evaluation Criteria**:
- STRONG OPPORTUNITY: Realistic, bottom-up market sizing with clear customer identification. Accessible market with identifiable channels. Growing market with favorable timing. Clear tailwinds creating the opportunity now.
- WEAK OPPORTUNITY: Inflated or vague market claims. Inaccessible market due to fragmentation, regulation, or incumbents. Unclear timing or poor market dynamics. Target customer is vague ("everyone") or unreachable.

**Output**: Score indicating market opportunity quality, where higher scores indicate larger, more accessible, better-timed commercial opportunities.

---

## Task 4: Competitive Positioning Evaluation

**Purpose**: Evaluate the founder's understanding of the competitive landscape and the quality of differentiation claimed.

**What to Evaluate**:

From `who_are_competitors`, assess competitive awareness:
- Does the pitch acknowledge that alternatives exist?
- Does it demonstrate genuine understanding of why competitors exist and what they do well?
- Or does it claim "no competitors" (almost always a red flag)?
- Does it address the status quo—the customer's option to do nothing?

Assess differentiation quality:
- Is the claimed differentiation meaningful and sustainable?
- Is it strategic (different customer segment, business model, technology approach) or merely tactical (minor features, UI differences)?
- Would this differentiation matter to customers in their purchase decision?
- Could the differentiation be easily copied, or does it represent genuine structural advantage?

Assess competitive maturity:
- Does the pitch acknowledge where competitors are stronger?
- Does it show understanding of where to compete and where to cede?
- Does it reveal competitive intelligence beyond surface-level name-dropping?

**Evaluation Criteria**:
- STRONG POSITIONING: Demonstrates deep competitive awareness with genuine understanding of alternatives. Differentiation is strategic, meaningful, and sustainable. Acknowledges competitor strengths while articulating clear advantages. Addresses status quo competition.
- WEAK POSITIONING: Claims "no competitors" or lists names without understanding. Differentiation is superficial, tactical, or easily copied. No acknowledgment of competitor strengths. Ignores the option to do nothing.

**Output**: Score indicating competitive positioning quality, where higher scores indicate sophisticated competitive understanding and meaningful differentiation.

---

## Task 5: Business Model and Revenue Clarity

**Purpose**: Evaluate the clarity and viability of the path from idea to sustainable business.

**What to Evaluate**:

From `money` (revenue model and market size), assess revenue model specificity:
- Is the path from customer to cash clearly articulated?
- Is the revenue model specific (subscription, transaction fee, licensing, etc.) or vague?
- Does the pricing approach align with value delivered and customer expectations?

Assess unit economics awareness:
- Does the pitch show understanding of customer acquisition costs and lifetime value?
- Is there a realistic path to positive unit economics?
- How long is the timeline from product to paying customers?

Assess scalability and defensibility:
- Does the business model scale, or does it have inherent limits (consulting, services)?
- Can revenue be defended against competition, commoditization, or disintermediation?
- Does the model create switching costs or recurring revenue?

Assess overall commercial coherence:
- Does the business model reinforce the positioning and value proposition?
- Does monetization approach fit product usage patterns?
- Is there a credible path from current state to sustainable business?

**Evaluation Criteria**:
- STRONG BUSINESS MODEL: Specific, clear revenue model with logical pricing. Evidence of unit economics understanding. Scalable model with defendable revenue streams. Business model coherently reinforces positioning and creates aligned incentives.
- WEAK BUSINESS MODEL: Vague or absent revenue model. No evidence of unit economics thinking. Unscalable model or vulnerable revenue. Business model contradicts positioning or creates misaligned incentives.

**Output**: Score indicating business model clarity and viability, where higher scores indicate clearer, more defensible paths to sustainable revenue.

---

## Integration Notes

Each task produces a score for each idea in the input array. These scores are then normalized into a probability distribution that sums to approximately 1.0, representing the relative quality ranking of ideas.

The final output reflects holistic evaluation across all five dimensions:
1. Vision and Communication Clarity
2. Problem-Solution Fit
3. Market Opportunity
4. Competitive Positioning
5. Business Model Clarity

Ideas that score highly across all dimensions will dominate the probability distribution. Ideas with fatal flaws in any dimension will rank lower, even if strong in others—reflecting the reality that startup success requires strength across multiple interlocking factors.

The comparative nature of the output ensures meaningful discrimination: when one idea is clearly superior, it receives disproportionate probability mass. When ideas are roughly equivalent, probability distributes more evenly. This design forces genuine ranking rather than allowing everything to score "good enough."
