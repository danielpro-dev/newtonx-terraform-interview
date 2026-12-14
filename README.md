# NewtonX — Senior DevOps Engineer (Step 3)

Live Terraform exercise repo. Code will be added during the interview call.

**Candidate:** Daniel Kim  
**Repo:** https://github.com/jamilhussainsoftbuilds/newtonx-terraform-interview

## Local setup verified

- Terraform: 1.6+ required (check with `terraform version`)
- Editor: Cursor / VS Code
- No cloud credentials needed for Exercise 1

## Push this repo (before the call)

```bash
cd /Users/macbookpro/Desktop/prep/newtonx-interview
git init
git add .
git commit -m "Initial empty repo for NewtonX Terraform exercise"
gh auth login   # use danieldev-pro / Proton email if prompted
gh repo create newtonx-terraform-interview --public --source=. --remote=origin --push
```

Send the interviewer the GitHub URL, e.g. `https://github.com/danieldev-pro/newtonx-terraform-interview`