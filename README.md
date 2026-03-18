# Learnable Task2

## Version Control
Version control is a system used to help developers track changes being made in their code over time, keep history of the changes, can revert to pervious versions if something breaks, and collaborate with others without overwriting each other's work.

---

## Git vs GitHub

| Git | GitHub |
|-----|--------|
| A version control system | A platform for hosting Git respositories online |
| Works locally | Works online |
| Helps track changes in code | Helps with collaboration, sharing and backups |

---

## GitHub Alternatives

Here are 3 common alternatives to GitHub:
- GitLab
- Bitbucket
- SourceForge

---

## Git fetch vs Git pull

### `git fetch`
- Downloads changes from the remote repo and does not chage your working file

---

### `git pull`
- Downloads changes and merge them into your current branch

---

## Git Rebase
Rebase moves your branch to a new base, which helps to keep your project history clean and liner.

### Command:
```bash
git rebase main
```

---

## Git Cherry-pick
This lets you take a specific commit from one branch and apply it  to another branch. 

### Command:
```bash
git cherry-pick <commit-hash>
```