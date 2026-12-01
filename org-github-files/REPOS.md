# How CIARDI-Tech repos are organized

## Naming
| Kind | Name | Example | Visibility |
|---|---|---|---|
| Our company website | `ciardi-us` | ciardi-us | private |
| Our products (apps we sell as a service) | `ciardi-<product>` | ciardi-screens | private |
| A client's website we build and host | `client-<client>-site` | client-joes-diner-site | private |
| A client's app we build | `client-<client>-<app>` | client-acme-lending-app | private, or in the client's own GitHub |
| Experiments, concepts, throwaway demos | `lab-<name>` | lab-voice-booking | private |
| Org defaults (this repo) | `.github` | .github | **public** |

Lowercase, words separated by dashes. Clients use one short slug everywhere (repo, Firebase project, Drive folder).

## Every repo has
- `README.md` that says what it is, where it's deployed, and how to work on it
- `main` = what's live. Changes go through a branch + pull request.
- Deploys from GitHub Actions; keys only in GitHub secrets, never in code

## Client-owned work
For clients with sensitive data (financial, medical), the client owns the GitHub repo and Firebase project; Ciardi.tech gets added as a collaborator/editor.

## Topics (tags on each repo)
`product`, `client`, `website`, `app`, `internal`, `lab`, plus the stack (`firebase`, `static-site`).

## Finished or paused work
Archive it (Settings → Archive), don't delete. Archived repos are read-only and stay searchable.
