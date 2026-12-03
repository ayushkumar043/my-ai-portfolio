# Prompt 01: zero shot vs Few shot

**Task:** Classification - Query , complat or feedback

## Zero shot( before )
```
Classify as complaint , query or a feedback
"My order has not arrived"
```

## Few shot (after)
```
Classify as complaint , query or feedback
"Where is my invoice?"-> query
"Great service , thanks !"-> feedback
"Item arrived broken"-> complaint
```

## Scores (1 to 5)
| Tool | Version | Relevance | Format | Tone | Accuracy |
|------|---------|-----------|--------|------|----------|
| ChatGPT | zero | 5 | 4 | 3 | 5 |
| ChatGPT | after | 5 | 5 | 4 | 5 |
| Gemini | zero | 4 | 5 | 3 | 4 |
| Gemini | after | 4 | 4 | 5 | 4 |
| Claude | zero |  |  |  |  |
| Claude | after |  |  |  |  |
| Copilot | zero |  |  |  |  |
| Copilot | after |  |  |  |  |

## Failure observed

## Change made

## Result after change
Improved / No change / Worse

## Honest conclusion
