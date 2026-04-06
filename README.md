# Solar Sales Gym - D2D Homeowner Simulator

A 24/7 AI-powered roleplay training system for door-to-door solar sales reps.

## Structure

```
personas/          - Homeowner persona profiles (temperament, backstory, triggers)
scenarios/         - 20 scenario scripts with gates, success conditions, scoring
system_prompts/    - Copy-paste system instructions for Custom GPTs / Gemini Gems
playbook/          - Sales methodology reference (NEPQ, NLP frameworks)
feedback/          - Grading rubrics and post-roleplay analysis prompts
```

## Quick Start

1. Copy the system prompt from `system_prompts/solar_gym_v1.md` into a Custom GPT or Gemini Gem
2. Upload files from `playbook/` as the knowledge base
3. Use voice mode for realistic D2D training
4. After each session, paste the feedback prompt from `feedback/grading_rubric.md`

## Scenario Difficulty Progression

| Scenarios 1-5   | Warm leads, mild objections        | Stubbornness 2-4 |
|------------------|-------------------------------------|-------------------|
| Scenarios 6-10   | Common brush-offs, price objections | Stubbornness 4-6  |
| Scenarios 11-15  | Hostile, fatigued, multi-objection  | Stubbornness 6-8  |
| Scenarios 16-20  | Expert-level, rapid-fire combos     | Stubbornness 8-10 |
