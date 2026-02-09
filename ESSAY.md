# The Idea-Market-Ranker: A Philosophy of Evaluating Startup Applications

## Introduction

The idea-market-ranker is a vector function designed to evaluate and rank startup ideas from YC-style applications, producing a probability distribution that represents relative quality across submitted ideas. This function addresses a fundamental challenge in startup evaluation: how do we systematically compare business propositions when each represents a unique vision, market opportunity, and execution hypothesis?

Unlike simple scoring systems that assign arbitrary points, this function embraces the inherently comparative nature of startup evaluation. In the real world, investors don't assess ideas in isolation—they compare them against alternatives, evaluating relative promise across a portfolio of possibilities. The probability distribution output captures this reality: every idea exists in relationship to others, and the function's purpose is to surface those with the highest relative potential.

## The Input Structure: Anatomy of a Startup Pitch

The function accepts an array of structured idea objects, each containing six key components that mirror the YC application format:

### what_company_does (50 characters)
This tightly constrained field forces brutal clarity. In fifty characters, founders must capture the essence of their company. This constraint is not arbitrary—it simulates the elevator pitch, the cocktail party explanation, the memorable hook that determines whether someone's interest continues or evaporates. The quality of this compression reveals much: Does the founder understand their business well enough to distill it? Does the description spark curiosity? Does it communicate value without jargon?

### what_company_will_make
The full description expands on the compressed pitch, providing the complete picture of what the company builds. Here we evaluate coherence: does the expanded description align with the 50-character summary, or do they describe seemingly different companies? Great founders maintain conceptual integrity across scales of explanation.

### why_pick_idea
This field reveals the founder's motivation and insight. Why this idea? Why now? Why them? The best answers demonstrate deep domain expertise, personal connection to the problem, or a unique insight that makes the opportunity visible to them before others. Poor answers reveal ideas chosen for superficial reasons—chasing trends, convenient technology, or abstract market reasoning disconnected from genuine understanding.

### who_are_competitors
Competitor analysis reveals strategic sophistication. Naïve founders claim "no competitors," blind to the reality that customers always have alternatives—even if that alternative is doing nothing. Sophisticated founders acknowledge the competitive landscape while articulating meaningful differentiation. They understand not just who competes but why alternatives fail to fully satisfy customer needs.

### money (revenue model and market size)
The business model field tests commercial thinking. Does the founder understand how value converts to revenue? Are market size claims grounded in realistic bottom-up analysis, or inflated top-down fantasies? The best responses demonstrate clear paths from customer pain to payment, with honest assessments of market opportunity.

### category
The category enum provides context for evaluation, allowing comparison within and across domains while acknowledging that different categories may have different success patterns.

## The Five Dimensions of Evaluation

The function evaluates ideas across five core dimensions, each representing a critical lens through which startup potential must be assessed:

### 1. Clarity of Vision

Vision clarity is the foundation of everything else. A startup without clear vision is a ship without a compass—it may move, but without direction. This dimension evaluates:

**Compression Quality**: Does the 50-character description succeed in capturing the essence? Great compression reveals deep understanding. If a founder cannot explain their company in fifty characters, they likely cannot explain it in five minutes. The best descriptions are specific enough to be unique but broad enough to suggest scale.

**Coherence Across Scales**: Does the full description feel like a natural expansion of the summary, or do they seem to describe different companies? Incoherence here suggests the founder themselves may not fully understand what they're building.

**Conceptual Crispness**: Is the idea intellectually tight? Can readers grasp it quickly, or does understanding require extensive context? Ideas that require extensive setup often struggle in the market, where attention is scarce and patience is limited.

**Jargon Avoidance**: Does the description communicate clearly, or does it hide behind buzzwords and technical terminology? Jargon often masks unclear thinking—if an idea cannot be explained simply, it may not be understood simply.

**Uniqueness vs. Genericity**: Does the description feel specific to this company, or could it apply to dozens of others? Generic descriptions suggest generic thinking.

### 2. Problem-Solution Fit

This dimension evaluates whether the proposed solution actually addresses a real problem in a meaningful way:

**Problem Reality**: Does the problem actually exist in identifiable people's lives, or is it hypothetical? The best problems are those where people are already spending money, time, or emotional energy seeking solutions. Problems that require customer education are exponentially harder.

**Problem Intensity**: How painful is the problem? Daily acute pain commands attention and budget. Occasional mild inconvenience does not. A vitamin is nice to have; a painkiller is essential.

**Problem Frequency**: How often does the problem occur? Infrequent problems, even intense ones, create challenging unit economics. The best problems are both frequent and intense.

**Solution Directness**: Does the solution address the root cause or merely symptoms? Band-aid solutions face eventual disruption by more fundamental approaches.

**Evidence of Understanding**: Does the pitch demonstrate deep understanding of the problem, or surface-level awareness? Domain expertise shows through specificity—knowing not just that a problem exists but exactly how it manifests, who experiences it most acutely, and what workarounds people currently employ.

**Solution Elegance**: Is the solution the logical answer to the problem, or does it feel forced? The best solutions feel inevitable in retrospect—of course this is how the problem should be solved.

### 3. Market Size and Dynamics

A brilliant solution to a tiny problem is still a small business. This dimension evaluates the commercial opportunity:

**Market Size Realism**: Are market size claims grounded in realistic analysis? TAM (Total Addressable Market) figures are often inflated through creative category definition. The best pitches include bottom-up analysis: how many potential customers exist, what might they pay, and how does that multiply out?

**Market Accessibility**: A large market blocked by regulation, fragmentation, or entrenched players may be less valuable than a smaller market wide open for entry. How accessible is the opportunity?

**Market Trajectory**: Is the market growing, stable, or contracting? Growing markets provide tailwinds; contracting markets create headwinds regardless of solution quality.

**Customer Identifiability**: Can the target customer be specifically identified and reached? "Everyone who uses email" is not a target market. "Marketing directors at mid-size SaaS companies" is a target market.

**Timing Assessment**: Is the market window open? Too early means customer education costs dominate. Too late means competing against entrenched players. The best timing is when infrastructure has matured but dominant players haven't yet emerged.

**Network Effects and Winner-Take-All Dynamics**: Does the market structure favor a single winner, creating opportunity for massive outcome? Or is it naturally fragmented, limiting scale?

### 4. Competitive Understanding

Every company has competitors—even if the competition is customer inertia. This dimension evaluates strategic awareness:

**Acknowledgment of Reality**: Does the pitch acknowledge that alternatives exist? The claim "we have no competitors" is almost always a red flag indicating naïveté or willful blindness.

**Competitor Comprehension**: Does the pitch demonstrate genuine understanding of why competitors exist and what they do well? Competitive intelligence goes beyond listing names to understanding positioning, strengths, and vulnerabilities.

**Differentiation Substance**: Is the claimed differentiation meaningful and sustainable? "Better UX" is weak differentiation—UX can be copied. "Proprietary data from ten years of medical device manufacturing" is strong differentiation—it cannot be easily replicated.

**Strategic vs. Tactical Differentiation**: Does the differentiation address fundamental aspects of value creation (different customer segment, business model, technology approach) or merely surface features? Strategic differentiation creates sustainable advantage; tactical differentiation invites competition.

**Honest Vulnerability Assessment**: Does the pitch acknowledge where competitors are stronger? Mature competitive thinking recognizes that competitors have strengths too, and strategy involves choosing where to compete and where to cede.

**Status Quo Competition**: Does the pitch address competition from inertia—the customer's option to do nothing? Often the biggest competitor is not another company but customer unwillingness to change.

### 5. Business Model Clarity

Ideas alone don't create value—businesses do. This dimension evaluates commercial viability:

**Revenue Model Specificity**: Is the path from customer to cash clearly articulated? Subscription? Transaction fee? Licensing? Advertising? Each model has different implications for customer relationships, growth patterns, and ultimate scale.

**Pricing Logic**: Does the pricing model align with value delivered and customer expectations? Pricing too high blocks adoption; pricing too low leaves money on the table and signals low value.

**Unit Economics Awareness**: Does the pitch show understanding of customer acquisition costs, lifetime value, and the relationship between them? Sustainable businesses require positive unit economics.

**Path to Revenue**: What's the timeline from product to paying customers? Longer timelines require more capital and introduce more risk.

**Scalability**: Does the business model scale? Some models (consulting, services) have inherent limits; others (software, platforms) can grow without proportional cost increases.

**Defensibility of Revenue**: Can revenue be defended, or is it vulnerable to competition, commoditization, or disintermediation? Recurring revenue with high switching costs is more valuable than transactional revenue with low barriers.

## The Philosophy of Relative Evaluation

The idea-market-ranker produces a probability distribution, not a set of absolute scores. This design choice reflects a fundamental truth about startup evaluation: there are no objective standards for "good enough." What matters is relative promise across a set of alternatives.

This comparative approach has several implications:

**Context Sensitivity**: An idea that ranks highly in one set might rank poorly in another. This is not a bug but a feature—evaluation should be contextual, not absolute.

**Distribution Normalization**: The output always sums to approximately 1.0, forcing the evaluator to make meaningful distinctions rather than giving everything high scores. When everything is special, nothing is.

**Honest Uncertainty**: The probability distribution format acknowledges uncertainty. A score of 0.4 versus 0.3 suggests meaningful difference but not certainty—exactly the epistemically appropriate stance when evaluating early-stage ventures.

## The Qualities, Values, and Sentiments Under Evaluation

Beyond the five formal dimensions, the function must detect subtler qualities that separate exceptional ideas from merely good ones:

### Founder-Idea Fit
Does this seem like the right team for this idea? Evidence includes domain expertise, personal connection to the problem, relevant skills, and what might be called "earned secrets"—insights gained through experience that outsiders don't have.

### Intellectual Honesty
Do the founders acknowledge what they don't know? Honest uncertainty about genuine unknowns is preferable to false confidence. The best pitches show awareness of risks and assumptions.

### Insight Depth
Is there a genuine "aha" moment—a non-obvious truth that reframes understanding? Surface-level observations ("people want convenience") are not insights. Deep insights reveal new solution spaces.

### Narrative Coherence
Does the pitch tell a coherent story where each element supports the others? Problem, solution, market, competition, and business model should feel like an integrated whole, not disparate parts assembled into a pitch.

### Ambition Calibration
Is the ambition appropriately sized? Too small and the opportunity is limited; too large and credibility suffers. The best pitches describe big outcomes through credible paths.

### Buzzword Independence
Would the pitch still be compelling if trendy technology references were removed? AI, blockchain, Web3—these are tools, not strategies. The pitch should have substance independent of technological fashion.

### Customer Empathy
Does the pitch demonstrate genuine understanding of customer experience? Can you feel that the founders have lived the problem they're solving, or does it feel like abstract market analysis?

### Defensibility Realism
Are moat claims realistic or aspirational? Network effects, proprietary technology, and regulatory barriers are often claimed but rarely genuine. Healthy skepticism is appropriate.

### Timing Awareness
Does the pitch articulate why now is the right moment? Technology enabling, behavioral shifts, regulatory changes, market events—what has changed to create this opportunity?

### Execution Indicators
Though the pitch focuses on the idea, does it reveal anything about execution capacity? Clear thinking, crisp communication, and realistic planning all suggest execution ability.

## The Five Tasks

To comprehensively evaluate these dimensions, the function employs five tasks that each probe a critical aspect of idea quality:

**Task 1: Vision and Communication Clarity**
Evaluates the 50-character description quality, coherence between summary and full description, and overall communicative effectiveness. Can the idea be understood quickly? Does explanation across scales hold together?

**Task 2: Problem-Solution Fit Assessment**
Examines the reality and intensity of the problem, the directness of the solution, and evidence of domain understanding. Is this a real problem with an appropriate solution, or a solution searching for a problem?

**Task 3: Market Opportunity Analysis**
Evaluates market size claims, growth dynamics, accessibility, customer identifiability, and timing. Is the commercial opportunity real and reachable?

**Task 4: Competitive Positioning Evaluation**
Assesses competitor awareness, differentiation quality, and strategic positioning. Does the pitch demonstrate sophisticated understanding of the competitive landscape?

**Task 5: Business Model and Revenue Clarity**
Examines revenue model specificity, pricing logic, unit economics awareness, and path to sustainable business. Can this idea become a real business?

Each task contributes to the final probability distribution, with the aggregate reflecting holistic evaluation across all critical dimensions.

## Conclusion

The idea-market-ranker embodies a philosophy of rigorous yet humble evaluation. It recognizes that startup success depends on multiple interlocking factors—vision, problem-solution fit, market dynamics, competitive positioning, and business model clarity—and that weakness in any dimension can undermine overall potential.

By producing a probability distribution rather than absolute scores, the function acknowledges the inherent uncertainty in early-stage evaluation while still making meaningful distinctions. The best ideas emerge not because they achieve some absolute threshold but because they demonstrate relative strength across the dimensions that matter.

This function serves those who must make decisions under uncertainty—investors choosing where to allocate capital, accelerators selecting cohorts, and founders comparing their own ideas. In all cases, the goal is the same: to surface the ideas with the highest probability of creating real value in the real world.

The ultimate measure of the idea-market-ranker's success is not whether it predicts outcomes—startup success involves too much execution variance and market randomness for prediction. Rather, success means consistently ranking ideas in ways that reflect genuine quality differences, helping decision-makers allocate their scarce attention to the opportunities most worthy of it.
