# Contributing

Project-specific contribution instructions take precedence over these common guidelines. Read the project's README and documentation before making changes.

## Issues and pull requests

- Search existing issues and pull requests before opening a new one. Use issues for ongoing investigations, decisions worth retaining, or work spanning multiple pull requests. A self-contained pull request does not require a separate issue.
- Explain the reason for a change, its scope, related issues or documentation, and verification results in the pull request. When opening or updating a pull request, review the full diff against the base branch and keep its title, description, acceptance criteria, and verification results aligned with the overall change.
- Group related changes within a reviewable scope. Separate changes when their responsibilities, risks, rollback requirements, urgency, or review scope differ.
- Open a pull request when the changes and essential checks are ready. Use a draft when early feedback is useful.
- Explain why generated files are tracked and how to regenerate them. Describe the need and impact of changes involving external communication, analytics, deployment, permissions, or persistent data.

## Review and merge

- Apply the same standards to human-authored and automatically generated changes. Address related feedback in the existing pull request where practical; consolidate related follow-up work.
- Request a fresh review after material updates to a ready pull request when the latest changes have not been reviewed. Avoid duplicate requests while a review is in progress. Reply with changes and relevant verification results, resolve addressed threads, and leave pending decisions open.
- Evaluate feedback against concrete failure conditions, user impact, requirements, and overall complexity. Prefer fixes that address the underlying issue without unnecessary complexity.
- Before merging, check documentation consistency, relevant verification results, and outstanding review findings. Match verification effort to the risk of the change.

For support, see [SUPPORT.md](https://github.com/1008k/.github/blob/main/SUPPORT.md). Report vulnerabilities privately according to the [security policy](https://github.com/1008k/.github/blob/main/SECURITY.md).
