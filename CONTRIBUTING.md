# Contributing to Hush Security Skills Library

## When to add a skill

Add a skill when you've solved a non-trivial problem that:
- Took more than 30 minutes to figure out
- Is likely to come up in future projects
- Has specific gotchas that aren't obvious from docs

## How to add a skill

1. Copy `TEMPLATE.md` to the right folder
2. Fill in all sections — especially "Lessons Learned"
3. Test the code snippets actually work
4. Update the index table in `README.md`
5. Submit a PR with title: `skill: add [skill name]`

## Folder guide

| Folder | For |
|---|---|
| `infrastructure/` | AWS, Kubernetes, Docker, CI/CD |
| `backend/` | APIs, databases, auth, AI |
| `integrations/` | Third-party services (Twilio, Stripe, etc.) |
| `frontend/` | React, Next.js, UI patterns |
| `debugging/` | Debugging tools and reference sheets |
| `projects/` | Project-specific architecture notes |

## Skill quality checklist

- [ ] Code snippets are copy-paste ready
- [ ] Lessons learned section has at least 2 gotchas
- [ ] "When NOT to use" section is filled in
- [ ] Tested in at least one real project
- [ ] README index updated
