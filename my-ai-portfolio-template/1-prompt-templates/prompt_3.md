# Prompt 03: <short title>

**Task:** Weak prompt vs strong prompt

## Weak prompt (before)
```
write an email to customer saying that their order is delayed
```

## Improved prompt (after)
```
ROLE: Act as a senior customer support agent.
TASK: write an apology email informing a customer that their order has been delayed.
CONTEXT:  The customer ordered a smartphone (Order #4839) expected today, but a supply issue, delayed by 3 business days.
INSTRUCTIONS / CONSTRAINTS: Acknowledge the inconvinence, provide the new estimated delivery window , and offer a 15% discount.
FORMAT / AUDIENCE / TONE: Standard email format with a clear subject line. Audience is a frustrated retail shopper . Tone should shold be empathetic, professional and reassuring.
```

## Scores (1 to 5)
| Tool | Version | Relevance | Format | Tone | Accuracy |
|------|---------|-----------|--------|------|----------|
| ChatGPT | before |  3|  3| 5 | 5 |
| ChatGPT | after | 5 |5  | 5 |  5|
| Gemini | before |  3| 3 |4 | 4 |
| Gemini | after | 4 | 5 | 5|  5|
| Claude | before | 3 | 4 |  4| 4 |
| Claude | after |  5|  5| 5 | 5 |
| Copilot | before | 5 |  4| 3 | 3|
| Copilot | after |  5|  5| 5 |  5|

## Failure observed
the weak prompt produced a generic email that lack order details
## Change made
I restructured the prompt using a cler framework
## Result after change
Improved 

## Honest conclusion
its gives a clear structured email, however human review is essential
