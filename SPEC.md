Create a vector function that ranks startup ideas and market opportunities from YC applications. The function compares business propositions and produces a probability distribution representing relative idea/market quality.

Input schema:
- type: array of idea objects
- minItems: 2
- Each idea object has: what_company_does (string, 50 char description), what_company_will_make (string, full description), why_pick_idea (string), who_are_competitors (string), money (string, revenue model and market size), category (string enum)

This is a vector function that outputs a probability distribution across ideas.

Evaluate ideas across these dimensions:
1. Clarity of Vision - quality of 50-char description and full description coherence
2. Problem-Solution Fit - evidence of domain expertise and problem understanding
3. Market Size and Dynamics - realistic market sizing, growth potential
4. Competitive Understanding - acknowledgment of real competitors, differentiation
5. Business Model Clarity - specificity of revenue model and path to revenue

The function should have 5 tasks. Function tasks may be mapped scalar functions or vector functions, but no mapped vector functions.

IMPORTANT:

if sub-agent function schemas differ from what you expected, try to make it work anyways