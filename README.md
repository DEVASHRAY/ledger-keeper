# ledger-keeper

A small bill-payment backend, built to learn how a real multi-service system is
put together: from one Java service on a laptop to the same system running in
the cloud.

Companies submit bills, the right people approve them, payments are recorded,
and reports come out.

**Status:** week 1. The workbench is set up. No services exist yet.

## Services (planned)

| Service    | What it is for                                      |
|------------|-----------------------------------------------------|
| `platform` | Companies (tenants), their branches and settings    |
| `identity` | Users and vendors, and how they sign in             |
| `bills`    | Bills, approvals and attachments                    |
| `workflow` | Runs approval workflows step by step                |
| `notify`   | Email, one-time codes and webhooks to partners      |
| `ai-inbox` | Turns invoices received by email into draft bills   |
| `reports`  | Scheduled reports and bulk imports                  |

## How a request will travel

```
frontend -> API gateway -> authorizer -> load balancer -> service -> database
```

## Planned stack

Java 25, Spring Boot, Gradle, MySQL, Docker, Kubernetes, Terraform, AWS.

## Setting up on a new machine

```sh
brew install direnv gitleaks
direnv allow                          # loads the safety fence in .envrc
git config core.hooksPath .githooks   # turns on the secret check before commits
```

## Rules of this repository

- No secrets, ever. Three checks enforce it: `.gitignore`, a Gitleaks
  pre-commit hook, and GitHub push protection.
- Commands run from this folder use a dummy AWS profile and an empty cluster
  list (see `.envrc`), so they cannot touch a real account by accident.
- This is a learning project. It is not meant for production use.
