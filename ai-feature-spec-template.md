# AI Feature Specification Template

> Use this template to document proactive AI features for development handoff. Unlike traditional specs that describe static screens, this captures the *rules* by which the system generates appropriate responses.

---

## 1. Feature Overview

### Feature Name
`[e.g., Productivity Pattern Alert]`

### Purpose
`[One sentence: What user problem does this solve?]`

### Proactive Behavior Summary
`[Describe what the system notices and surfaces without being asked]`

---

## 2. Data Inputs

### Primary Data Sources
| Source | Data Points | Update Frequency |
|--------|-------------|------------------|
| `[e.g., Calendar API]` | `[e.g., meeting count, focus blocks]` | `[e.g., real-time]` |
| `[e.g., Activity tracking]` | `[e.g., app usage, task completion]` | `[e.g., daily aggregation]` |

### Derived Metrics
| Metric | Calculation | Baseline Period |
|--------|-------------|-----------------|
| `[e.g., Productivity score]` | `[e.g., tasks completed / tasks planned]` | `[e.g., 14-day rolling]` |
| `[e.g., Focus time ratio]` | `[e.g., uninterrupted hours / total hours]` | `[e.g., 7-day rolling]` |

### User Context Signals
- [ ] Time of day
- [ ] Day of week
- [ ] Device type
- [ ] Current activity state
- [ ] Recent interaction history
- [ ] Declared availability/focus mode
- [ ] `[Other relevant signals]`

---

## 3. Pattern Recognition

### Patterns to Detect
| Pattern ID | Description | Detection Logic | Confidence Threshold |
|------------|-------------|-----------------|---------------------|
| `P001` | `[e.g., Productivity decline]` | `[e.g., >25% below 14-day average]` | `[e.g., 0.75]` |
| `P002` | `[e.g., Schedule conflict]` | `[e.g., overlap with focus block]` | `[e.g., 0.95]` |

### Pattern Relationships
```
[Describe how patterns combine or relate]
e.g., P001 + low sleep data → higher confidence in "rest needed" insight
```

### Learning Inputs
| User Action | System Learning |
|-------------|-----------------|
| `[e.g., User dismisses alert]` | `[e.g., Lower relevance score for similar alerts]` |
| `[e.g., User acts on suggestion]` | `[e.g., Reinforce pattern recognition]` |
| `[e.g., User disables feature]` | `[e.g., Stop this alert type entirely]` |

---

## 4. Trigger Conditions

### When to Surface
```
IF [pattern detected]
AND [confidence >= threshold]
AND [user state = appropriate]
AND [not recently shown similar]
THEN surface insight
```

### Detailed Conditions
| Condition | Requirement | Rationale |
|-----------|-------------|-----------|
| Pattern confidence | `>= [X]` | `[Why this threshold?]` |
| Time since last similar alert | `>= [X hours/days]` | `[Prevent fatigue]` |
| User availability | `[e.g., not in focus mode]` | `[Respect user state]` |
| Pending alert count | `< [X]` | `[Manage cognitive load]` |
| Time relevance | `[e.g., morning for daily insights]` | `[Optimal timing]` |

### Priority Calculation
```
Priority Score = (Urgency × W1) + (Importance × W2) + (Confidence × W3) - (Interruption Cost × W4)

Where:
- Urgency = [how to calculate]
- Importance = [how to calculate]
- Confidence = [from pattern detection]
- Interruption Cost = [based on user state]
- Weights: W1=[], W2=[], W3=[], W4=[]
```

---

## 5. Silence Conditions

### Do NOT Surface When
| Condition | Rationale |
|-----------|-----------|
| `[e.g., User in declared focus mode]` | `[Respect explicit boundaries]` |
| `[e.g., Outside working hours]` | `[Work-life boundaries]` |
| `[e.g., Similar alert shown in last 4 hours]` | `[Prevent repetition]` |
| `[e.g., User dismissed similar 3+ times]` | `[Learn from feedback]` |

### Override Conditions
`[When should silence rules be broken? e.g., critical urgency]`

---

## 6. Presentation Rules

### Component Selection
| Urgency Level | Confidence | Component Type |
|---------------|------------|----------------|
| Critical | High | `[e.g., Modal interrupt]` |
| High | High | `[e.g., Prominent card]` |
| High | Medium | `[e.g., Card with uncertainty indicator]` |
| Medium | High | `[e.g., Standard notification card]` |
| Low | Any | `[e.g., Ambient/peripheral display]` |

### Content Structure
```
[Title]: [What's happening — the insight]
[Context]: [Why this matters / supporting data]
[Actions]: [What user can do]
[Meta]: [Confidence indicator, data sources, "why am I seeing this?"]
```

### Visual Treatment
| Element | Specification |
|---------|---------------|
| Container | `[e.g., elevated card, colored border based on urgency]` |
| Typography | `[e.g., title: 16px semibold, context: 14px regular]` |
| Color | `[e.g., amber for warning, red for critical]` |
| Motion | `[e.g., subtle entrance, pulse if unacknowledged after 30s]` |

---

## 7. User Controls

### Immediate Actions
| Action | Behavior | System Learning |
|--------|----------|-----------------|
| Dismiss | Hide this instance | `[Slight decrease in similar]` |
| Snooze | Hide for [X time] | `[No learning change]` |
| Act | Execute suggested action | `[Reinforce pattern]` |
| "Not relevant" | Hide + feedback | `[Significant decrease]` |
| "Tell me more" | Expand explanation | `[User wants transparency]` |

### Settings
| Setting | Options | Default |
|---------|---------|---------|
| Feature enabled | On / Off | `On` |
| Sensitivity | Low / Medium / High | `Medium` |
| Quiet hours | Time range | `[None]` |
| `[Other controls]` | `[Options]` | `[Default]` |

---

## 8. Transparency & Explanation

### "Why am I seeing this?"
```
[Template for explanation shown when user asks]
e.g., "I noticed your productivity is ~35% lower on days with 4+ meetings
before noon. Today matches that pattern. This insight is based on your
activity data from the last 14 days."
```

### Data Attribution
`[What sources to cite? How to make reasoning inspectable?]`

### Confidence Communication
| Confidence Level | User-Facing Language |
|------------------|---------------------|
| > 0.9 | `[Direct statement]` |
| 0.75 - 0.9 | `[e.g., "likely", "typically"]` |
| 0.6 - 0.75 | `[e.g., "may", "sometimes"]` |
| < 0.6 | `[Don't surface, or heavy hedging]` |

---

## 9. Edge Cases & Fallbacks

### Known Edge Cases
| Scenario | Handling |
|----------|----------|
| `[e.g., New user, no history]` | `[e.g., Don't show until 7 days of data]` |
| `[e.g., Conflicting patterns]` | `[e.g., Defer to higher confidence]` |
| `[e.g., Data source unavailable]` | `[e.g., Graceful degradation, no alert]` |

### Fallback Behavior
`[What happens if the AI system fails? What's the safe default?]`

---

## 10. Success Metrics

### Engagement Metrics
| Metric | Target | Measurement |
|--------|--------|-------------|
| Action rate | `[e.g., >40%]` | `[Actions / impressions]` |
| Dismiss rate | `[e.g., <30%]` | `[Dismisses / impressions]` |
| "Not relevant" rate | `[e.g., <10%]` | `[Negative feedback / impressions]` |

### Outcome Metrics
| Metric | Target | Measurement |
|--------|--------|-------------|
| `[e.g., User productivity]` | `[e.g., +10%]` | `[Before/after comparison]` |
| `[e.g., Meeting conflicts avoided]` | `[e.g., 80%]` | `[Conflicts detected vs resolved]` |

### Trust Metrics
| Metric | Target | Measurement |
|--------|--------|-------------|
| Feature retention | `[e.g., >80% still enabled after 30 days]` | `[Settings tracking]` |
| Explanation requests | `[e.g., declining over time]` | `[Trust building]` |

---

## 11. Example Scenarios

### Scenario 1: `[Name]`
```
Context: [User situation]
Pattern detected: [What system notices]
Trigger evaluation: [Walk through conditions]
Presentation: [What user sees]
User response: [Possible actions]
System learning: [How this feeds back]
```

### Scenario 2: `[Name]`
```
[Repeat structure]
```

---

## 12. Open Questions

- [ ] `[Unresolved design decisions]`
- [ ] `[Areas needing user research]`
- [ ] `[Technical feasibility questions]`

---

## Revision History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | `[Date]` | Initial spec | `[Name]` |

---

*This specification describes a living system, not a static interface. Implementation should include monitoring and iteration based on real user behavior.*
