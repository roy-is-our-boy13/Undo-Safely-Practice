# Git Operations: Restore, Unstage, and Revert

These are three important Git operations that help developers manage changes safely and avoid accidentally losing work.

## 1. Throw Away an Uncommitted Change

**Meaning:** Discard changes made to a file that have not been committed yet.

**Example:**
- Edit `index.html`.
- Accidentally change something you didn't intend to change.
- Decide you no longer want those changes.

**Git command:**

```bash
git restore index.html
```

This discards unstaged changes to `index.html` and restores the file to its last committed state.

**When would you use it?**

When you've made a mistake or experimented with code and want to completely discard your changes.

**Warning:** This can permanently delete uncommitted work.

---

## 2. Unstage a File

**Meaning:** Remove a file from Git's staging area without deleting the changes you made to it.

**Example:**
- Edit `index.html`.
- Run `git add index.html`.
- Realize you aren't ready to include that file in your next commit.

**Git command:**

```bash
git restore --staged index.html
```

This removes the file from staging but keeps your actual code changes.

**When would you use it?**

When you've accidentally staged a file or want to exclude it from your next commit while keeping your changes.

---

## 3. Revert a Commit That's Already Pushed

**Meaning:** Create a new commit that reverses the changes introduced by an earlier commit.

**Example:**
- Commit a new feature.
- Push it to GitHub.
- Discover that the feature introduced a bug.
- Need to undo the changes without rewriting Git history.

**Git command:**

```bash
git revert <commit-hash>
```

**Example:**

```bash
git revert a1b2c3d
```

Git creates a new commit that reverses the changes from the specified commit.

**When would you use it?**

When you've already pushed a commit to a shared branch and need to safely undo its changes without deleting or rewriting the existing commit history.

---

## 4. Why We Never Force Push to `develop` or `main`

We never force push to `develop` or `main` because it can overwrite other developers' work and rewrite shared Git history, potentially causing lost commits and disrupting the entire team's workflow.

---

## 5. Quick Comparison

| Git Operation | What Happens? | When to Use It |
|---|---|---|
| `git restore index.html` | Discards uncommitted changes | When you want to throw away your changes. |
| `git restore --staged index.html` | Removes a file from staging | When you want to keep changes but not commit them yet. |
| `git revert <commit-hash>` | Creates a new commit reversing an old commit | When you need to undo something already pushed. |
| `git push --force` | Rewrites remote branch history | Avoid on shared branches like `develop` and `main`. |

---

## 6. Remember It This Way

- **Restore:** Throw away my changes.
- **Unstage:** Keep my changes, but take them out of the next commit.
- **Revert:** Undo something that has already been committed and pushed.
- **Never force push to main/develop:** Protect everyone else's work.

## 7. Important Takeaway

Understanding these Git operations helps developers manage code changes, recover from mistakes, and collaborate safely with other developers.

Always double-check your changes before discarding, staging, committing, or pushing code.