# 99 Ways to Comment on LinkedIn — Skill Index

> Produced by book2skill pipeline (RIA-TV++) from Aafiya (2024).  
> 9 methodology skills extracted, verified, and stress-tested.

## Book Summary

**Title**: 99 Ways to Comment on LinkedIn  
**Author**: Aafiya (LinkedIn Ghostwriter & Engagement Strategist)  
**Year**: 2024  
**One-line thesis**: Strategic, templated commenting — not random engagement — is the highest-leverage activity for building a personal brand, authority, and revenue on LinkedIn.

## Skill Map

### Foundation Layer (start here)
| Skill | Purpose | Dependencies |
|---|---|---|
| [engagement-infrastructure](engagement-infrastructure/SKILL.md) | Build categorized engagement list + time-boxed routine | None |
| [comment-formatting](comment-formatting/SKILL.md) | Apply 6-rule formatting protocol to make comments scannable | None |
| [linkedin-comment-strategy](comment-strategy/SKILL.md) | Select the right archetype based on relationship stage and goal | engagement-infrastructure |

### Archetype Layer (master individually)
| Skill | Purpose | Dependencies |
|---|---|---|
| [linkedin-story-comments](story-comments/SKILL.md) | Write personal stories that build trust and drive profile visits | comment-strategy |
| [linkedin-question-comments](question-comments/SKILL.md) | Ask strategic questions for relationship-building and prospect research | comment-strategy |
| [linkedin-hook-crafting](hook-crafting/SKILL.md) | Craft attention-grabbing openers (layer skill — applies to any archetype) | comment-formatting |

### Conversion Layer (only after trust)
| Skill | Purpose | Dependencies |
|---|---|---|
| [linkedin-selling-comments](selling-comments/SKILL.md) | Subtly convert LinkedIn relationships into business | comment-strategy, story-comments, question-comments |

### Composition Layer (endgame)
| Skill | Purpose | Dependencies |
|---|---|---|
| [linkedin-mini-post-comments](mini-post-comments/SKILL.md) | Combine archetypes into standalone content pieces (50× visibility) | story-comments, hook-crafting, comment-strategy |
| [linkedin-visual-comment-system](visual-comment-system/SKILL.md) | Build a pre-produced visual comment production system for differentiation | engagement-infrastructure |

## Reference Graph

```mermaid
graph TD
    infra[engagement-infrastructure] --> strategy[linkedin-comment-strategy]
    fmt[comment-formatting] --> hooks[linkedin-hook-crafting]
    
    strategy --> stories[linkedin-story-comments]
    strategy --> questions[linkedin-question-comments]
    strategy --> selling[linkedin-selling-comments]
    strategy --> mini[linkedin-mini-post-comments]
    
    stories --> selling
    stories --> mini
    questions --> selling
    
    hooks --> stories
    hooks --> mini
    
    infra --> visual[linkedin-visual-comment-system]
    
    selling --> mini
```

## Recommended Learning Sequence

1. **engagement-infrastructure** — Build your list and schedule first. Without this, nothing else works.
2. **comment-formatting** — Apply the 6 rules to every comment you write. This alone will improve results.
3. **linkedin-comment-strategy** — Learn to choose the right archetype for each situation.
4. **linkedin-question-comments** — Lowest barrier to entry; highest authenticity. Start conversations.
5. **linkedin-story-comments** — Build trust and personality through personal narrative.
6. **linkedin-hook-crafting** — Layer hooks onto everything you've learned.
7. **linkedin-selling-comments** — Only after you've built trust with the previous skills.
8. **linkedin-mini-post-comments** — Combine everything into high-impact compositions.
9. **linkedin-visual-comment-system** — Add a visual layer for differentiation (optional, requires design investment).

## Relationship Summary

| Relationship | Skills |
|---|---|
| depends-on (A requires B first) | strategy → infrastructure, selling → strategy/stories, mini → stories/hooks |
| composes-with (use together) | hooks + stories, stories + selling, questions + selling, strategy + all archetypes |
| contrasts-with | N/A (skills are complementary, not alternatives) |

## Pipeline Metadata

- **Candidates extracted (Stage 1)**: 189 (28 frameworks, 94 principles, 32 cases, 19 counter-examples, 16 glossary terms)
- **Passed triple verification (Stage 1.5)**: 9 of 12 themes
- **Rejected**: 3 (one-liner patterns, two-liner patterns, 30-day protocol — common sense or single-appearance)
- **Total skills shipped (Stage 2)**: 9
- **Test coverage (Stage 4)**: 9 × test-prompts.json (60 tests total)

---

*Distilled 2026-05-25. Ready for darwin-skill evolution: `darwin evolve books/99-ways-comment-linkedin/`*
