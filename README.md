# idea-market-ranker

A vector function that ranks YC-style startup ideas by overall quality, producing a probability distribution across ideas. Evaluates vision clarity, problem-solution fit, market opportunity, competitive positioning, and business model clarity.

## Overview

This function compares business propositions from YC-style applications and produces a probability distribution representing relative idea/market quality. Higher scores indicate stronger startup potential.

## Input Schema

The function accepts an object with an `items` array containing at least 2 startup idea objects. Each idea object has:

| Field | Type | Description |
|-------|------|-------------|
| `what_company_does` | string | 50-character elevator pitch compression |
| `what_company_will_make` | string | Full description of what the company will build |
| `why_pick_idea` | string | Founder motivation, insight, and domain expertise |
| `who_are_competitors` | string | Competitive landscape analysis |
| `money` | string | Revenue model and market size description |
| `category` | enum | Business category (B2B SaaS, Consumer, Fintech, Healthcare, Marketplace, Developer Tools, AI/ML, Hardware, Education, Other) |

## Example

```json
{
  "items": [
    {
      "what_company_does": "Instant background checks for gig economy",
      "what_company_will_make": "API that lets gig platforms verify worker backgrounds in under 60 seconds...",
      "why_pick_idea": "I ran operations at DoorDash and watched us lose thousands of drivers...",
      "who_are_competitors": "Checkr is the incumbent but optimized for enterprise hiring, not gig speed...",
      "money": "SaaS API pricing at $15/check. 50M gig workers in US...",
      "category": "B2B SaaS"
    },
    {
      "what_company_does": "AI-powered solutions for businesses",
      "what_company_will_make": "We use cutting-edge AI and machine learning to help businesses be more efficient...",
      "why_pick_idea": "AI is the future and every business needs it...",
      "who_are_competitors": "No direct competitors - we're creating a new category.",
      "money": "Enterprise SaaS model. AI market is $500B by 2025.",
      "category": "AI/ML"
    }
  ]
}
```

## Evaluation Dimensions

The function evaluates ideas across five core dimensions:

### 1. Vision Clarity
- Compression quality of 50-char description
- Coherence between summary and full description
- Jargon avoidance and accessibility
- Uniqueness vs. genericity
- Conceptual crispness

### 2. Problem-Solution Fit
- Problem reality and intensity
- Solution directness (root cause vs. symptoms)
- Founder domain expertise evidence
- Solution elegance and inevitability

### 3. Market Opportunity
- Market size realism (bottom-up vs. top-down)
- Market accessibility (regulation, fragmentation, incumbents)
- Market dynamics and tailwinds
- Customer identifiability and reachability
- Timing assessment

### 4. Competitive Positioning
- Competitive awareness (avoiding "no competitors" red flag)
- Competitor comprehension depth
- Differentiation quality (strategic vs. tactical)
- Differentiation sustainability
- Status quo awareness (customer inertia)

### 5. Business Model Clarity
- Revenue model specificity
- Pricing logic and value alignment
- Unit economics awareness (CAC/LTV)
- Business model scalability
- Revenue defensibility

## Output

Returns a probability distribution (array of numbers summing to ~1.0) where each element corresponds to an input idea. Higher values indicate higher relative quality across all evaluation dimensions.

## Use Cases

- **Accelerators**: Rank applicant ideas for batch selection
- **Investors**: Compare deal flow quality
- **Founders**: Evaluate multiple idea candidates
- **Advisors**: Provide structured feedback on pitches
