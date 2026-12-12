
# Privacy Policy — Decision Guard Pro

**Last updated:** December 13, 2026

## 1. Introduction

Decision Guard Pro is an Atlassian Forge application designed to help software teams identify inconsistencies between approved architectural decisions, Jira work items and GitHub implementation evidence.

This policy explains how the application accesses and processes information.

## 2. Information accessed

When users invoke the application, it may access:

- **Jira:** Issue keys, summaries, descriptions and relevant project information.
- **Confluence:** Architecture decision pages, their contents, approval status and version information.
- **GitHub:** Repository metadata, branches, commits, pull requests, changed filenames and source-code patches.

The information accessed depends on the actions requested by the user and the permissions granted to the application.

## 3. How information is used

Information is retrieved to compare implementation proposals and source-code evidence against approved architectural requirements.

The application uses read-only GitHub access for evidence retrieval. It does not modify repositories, commits or pull requests.

## 4. Data storage and retention

The current implementation is designed to retrieve and process information for analysis rather than maintain a separate permanent database of customer information.

Authentication credentials used for GitHub integration are stored as encrypted Forge environment variables.

Atlassian and GitHub may independently process information under their own privacy policies and platform terms.

## 5. Sharing

Decision Guard Pro does not intentionally publish customer issue content, architecture decisions or private source-code evidence publicly.

Users should only connect repositories and grant permissions appropriate for their intended use.

## 6. Security

The application uses Atlassian Forge and a GitHub App integration with read-only repository permissions.

Reasonable safeguards are used to protect integration credentials and limit access to configured repositories.

## 7. Third-party services

The application integrates with:

- Atlassian Jira
- Atlassian Confluence
- Atlassian Forge and Rovo
- GitHub APIs

These platforms process information according to their respective policies.

## 8. Contact

For questions about this privacy policy or Decision Guard Pro, contact the application developer through the GitHub repository:

https://github.com/harishragavvv/decision-guard-pro-privacy

## 9. Policy updates

This policy may be updated when application functionality or data-handling practices change.
