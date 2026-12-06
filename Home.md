# AI Product Playbook wiki

Templates for product managers and business analysts who ship AI and LLM features, plus a small npm package for scoring ideas.

## The 4-step flow

| # | Step | Template | Output |
|---|---|---|---|
| 1 | Decide what to build | [Prioritisation scorecard](https://github.com/Sarang-Shaikh/ai-product-playbook/blob/main/frameworks/prioritisation-scorecard.md) | Ranked ideas with a score |
| 2 | Define it | [LLM feature PRD](https://github.com/Sarang-Shaikh/ai-product-playbook/blob/main/templates/llm-feature-prd.md) | 13-section PRD with budgets and fallbacks |
| 3 | Set the launch gate | [Eval plan](https://github.com/Sarang-Shaikh/ai-product-playbook/blob/main/templates/eval-plan.md) | Golden set, pass bars, regression rule |
| 4 | Own the risk | [AI risk register](https://github.com/Sarang-Shaikh/ai-product-playbook/blob/main/templates/ai-risk-register.md) | 10 scored risks with controls and owners |

## The package

[ai-rice-score](https://github.com/Sarang-Shaikh/ai-product-playbook/blob/main/packages/ai-rice-score/README.md) implements the scorecard formula.

    score = (reach x impact x confidence x dataReadiness) / (effort x errorCost)

It is published to GitHub Packages by the Publish workflow, and its tests are the 4 worked examples in the scorecard: 3,200, 800, 2,000 and 125.

## Principles

1. Deterministic first. Keep the model for language.
2. No eval, no launch.
3. Cost and latency are requirements.
4. Design the failure path.
5. Grounded or flagged.

## FAQ

**Why adjust RICE for AI?** Standard RICE ignores whether the data exists and what a wrong answer costs. Those 2 factors sink more AI features than effort does.

**How big should the first eval set be?** 100 cases. Under 50, a single failure moves the score by 2 points or more.

**Who owns the eval plan?** Product, with engineering and risk signing off.

**Is the worked example real?** No. Offer Assistant and LoyaltyOS are fictional, used so every cell can be filled.

## Related repos

- [ba-systems-toolkit](https://github.com/Sarang-Shaikh/ba-systems-toolkit): 9 eval resources that go deeper than the eval plan
- [case-studies](https://github.com/Sarang-Shaikh/case-studies): where these ideas were applied
