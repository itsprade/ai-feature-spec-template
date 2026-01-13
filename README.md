# AI Feature Specification Template

A framework for designing proactive AI features—moving beyond static screens to rule-based, intelligent systems.

## Why This Template?

Traditional design specs describe *what users see*. AI-first products need specs that describe *how the system thinks*—what patterns to detect, when to surface insights, and how to learn from user feedback.

This template helps product designers and teams:

- **Structure thinking** around proactive AI behavior
- **Document decision logic** for developer handoff
- **Define the rules** that govern intelligent systems
- **Bridge the gap** between design intent and implementation

## What's Inside

```
ai-feature-spec-template/
├── README.md                        # You're here
├── ai-feature-spec-template.md      # The main template
└── LICENSE
```

## The Template Structure

The specification template covers 12 key areas:

| Section | Purpose |
|---------|---------|
| **Feature Overview** | What the AI notices and surfaces |
| **Data Inputs** | Sources, metrics, and context signals |
| **Pattern Recognition** | What to detect and how |
| **Trigger Conditions** | When to surface insights |
| **Silence Conditions** | When to stay quiet |
| **Presentation Rules** | How to display based on urgency/confidence |
| **User Controls** | Actions and settings |
| **Transparency** | Explaining AI reasoning |
| **Edge Cases** | Handling unusual scenarios |
| **Success Metrics** | Measuring effectiveness |
| **Example Scenarios** | Concrete walkthroughs |
| **Open Questions** | Unresolved decisions |

## How to Use This Template

### 1. Use This Template
Click the **"Use this template"** button on GitHub to create your own repository.

### 2. Copy the Spec File
Duplicate `ai-feature-spec-template.md` for each AI feature you're designing.

### 3. Fill In the Sections
Work through each section, replacing placeholders with your specific:
- Data sources and metrics
- Pattern detection logic
- Trigger and silence conditions
- Presentation rules
- User controls

### 4. Iterate with Your Team
Use the completed spec as a living document for:
- Design reviews
- Engineering handoff
- Product discussions
- QA testing criteria

## Example: Filling Out a Section

**Before (Template):**
```markdown
| Pattern ID | Description | Detection Logic | Confidence Threshold |
|------------|-------------|-----------------|---------------------|
| `P001` | `[e.g., Productivity decline]` | `[e.g., >25% below 14-day average]` | `[e.g., 0.75]` |
```

**After (Filled In):**
```markdown
| Pattern ID | Description | Detection Logic | Confidence Threshold |
|------------|-------------|-----------------|---------------------|
| P001 | Meeting overload | 4+ meetings before noon | 0.85 |
| P002 | Focus time erosion | <2 hours uninterrupted in 3 consecutive days | 0.80 |
| P003 | Energy mismatch | High-effort tasks scheduled during low-energy periods | 0.70 |
```

## Key Concepts

### Proactive vs. Reactive AI

**Reactive:** User asks a question → AI responds
**Proactive:** AI detects a pattern → surfaces insight without being asked

This template is designed for **proactive** AI features—systems that anticipate user needs.

### The Confidence-Urgency Matrix

The template includes a framework for choosing presentation based on:
- **Confidence:** How certain is the AI about this insight?
- **Urgency:** How time-sensitive is this information?

High confidence + high urgency = prominent display
Low confidence + low urgency = ambient/peripheral display

### Learning from Feedback

Every user interaction teaches the system:
- Dismissals = reduce similar alerts
- Actions taken = reinforce pattern recognition
- "Not relevant" = significant decrease in similar

## Best Practices

1. **Start with the problem** — What user pain does this solve?
2. **Define clear thresholds** — Avoid vague conditions like "when appropriate"
3. **Respect attention** — Every proactive alert has a cost
4. **Build in transparency** — Users should always understand "why am I seeing this?"
5. **Plan for failure** — What happens when data is missing or the AI is wrong?

## When to Use This Template

Use this template when designing:
- Smart notifications and alerts
- Proactive suggestions and recommendations
- Predictive features
- Behavioral insights
- Automated interventions
- Any feature where the AI acts without explicit user request

## Contributing

Found ways to improve the template? Contributions are welcome:
1. Fork the repository
2. Create a feature branch
3. Submit a pull request

## License

This template is available under the MIT License. See [LICENSE](LICENSE) for details.

---

*Designing for AI isn't about predicting every screen—it's about defining the rules that generate the right response at the right time.*
