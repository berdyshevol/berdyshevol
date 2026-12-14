## CareerBridge: built by an AI software factory with two loops

[**careerbridge-csi5324**](https://github.com/berdyshevol/careerbridge-csi5324) was built by AI agents that ran inside
two feedback loops. Every change had to pass both.

- **Loop 1: make the pull request.** A Claude Code skill takes each change from a Jira ticket, through a plan that a person approves, to code.
  Then the tests must be green, an agent simplifies the change, another agent hunts for defects (up to 3 rounds),
  and the screen is checked against its mockup. A pre-push hook runs every test suite.
- **Loop 2: review the pull request.** Four required CI checks guard `main`, and a Claude reviewer checks each pull request
  against its ticket, the specification, the ADRs and the architecture layers.

[How the factory works →](https://github.com/berdyshevol/careerbridge-csi5324#how-it-was-built)
