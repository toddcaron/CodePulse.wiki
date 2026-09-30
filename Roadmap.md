# Features To-Do

## Feature Parity Skill
* Analyzes codebases either within project, within repo or across repos to find feature parity.
* Skill should try to find matches via both static code analysis and testing if applicable.

## Feature Parity Finder Skill
* Smaller, more specifically scoped version of the Feature Parity skill. Allows user to define a specific feature to find in target codebases.
* This means user can define what the feature is through words/prompts OR point to the source app/code that contains that feature and requests that it find it in the target codebases.

**Note:** Investigate whether these skills could be executed via MCP across ADO repos. Removing the need for the user to download projects in mono repo, etc.

# Improvements To-Do
## Token optimization
* Can we leverage Caveman-type token optimization but build it into CodePulse?
* How to handle very large contexts (code bases)? Should it break out work to sub agents? Generate reports in separate parts?

## Grading Weights
* Adjust grading weights after removing MFA
* Fine-tune grading weights based on most important areas (TBD)