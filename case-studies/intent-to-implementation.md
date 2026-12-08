# Intent to implementation

I built an in-app workflow in [Love Lens](love-lens.md) that turns feature proposals and bug reports into GitHub issues. I use the resulting issue to hand the task to GitHub Copilot's coding agent and start development.

## Implemented workflow

<img src="./intent_to_implementation.svg" alt="Workflow from user intent and in-app proposal through GitHub issue creation, manual agent assignment, implementation, review, and human approval" width="340">

*The figure shows the broader workflow through review and merge. The implementation described below covers the in-app submission, issue creation, and manual agent handoff.*

### Capture the request in the app

Users can submit a proposal or report a problem from within Love Lens. The form captures a title and description, the desired outcome, acceptance criteria, and where in the app the request applies. It also offers an option to attach supporting material. These fields help turn a general request into a task with enough context to start work.

### Create a structured GitHub issue

The app creates the issue directly in GitHub and applies labels. The issue gives the developer and the coding agent a shared reference for what the user asked for, where the change belongs, and what outcome the user expects. The developer can pick up the issue without re-entering the proposal in GitHub.

### Start agent-assisted development

I open the issue in GitHub and manually assign it to the Copilot coding agent. The agent starts development from the issue. This gives me control over which requests start agent work while letting the app handle issue creation.

## Reuse in other applications

I documented the workflow in specification, plan, and task documents so it could be implemented in other applications. A framework-independent integration was a longer-term goal.

## Future automation

A future pipeline could pick up newly created issues and assign eligible tasks to a coding agent. That would automate the handoff I currently perform in GitHub. Eligibility rules and any approval before assignment would be decisions for that future pipeline.
