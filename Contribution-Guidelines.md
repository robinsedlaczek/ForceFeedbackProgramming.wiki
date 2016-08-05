We would love to see contributions from you! If you want to help us, please feel free. But there are several issues that you should keep in mind when contributing to Force Feedback Programming. Please follow the contribution guidelines that are defined below.

## 1. Commit Messages

Please format commit messages as follows. As the .NET team does, we like to point to this [blog post](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html) about commit messages as well.

```
Summarize change in 50 characters or less

Provide more detail after the first line. Leave one blank line below the
summary and wrap all lines at 72 characters or less.

If the change fixes an issue, leave another blank line after the final
paragraph and indicate which issue is fixed in the specific format
below.

Fix #42
```

Also do your best to factor commits appropriately, i.e not too large with unrelated things in the same commit, and not too small with the same small change applied N times in N different commits. If there was some accidental reformatting or whitespace changes during the course of your commits, please rebase them away before submitting the PR.