# Lesson 3: Preparing a Release

## Goal
We’ll create a release branch, fix a bug, and release version 1.0 to main.

## Step 1: Create a Release Branch
Switch to develop:

```txt
git checkout develop
```

Create a release branch:

```txt
git checkout -b release/1.0
```

This branch is for stabilizing the code—no new features, only bugfixes.

## Step 2: Fix a Bug
The `Change Header Color` button isn’t working. Let’s introduce the bug by editing script.js:

```js
document.getElementById("wrongBtn").addEventListener("click", () => {  
    document.querySelector("header").style.backgroundColor = "#ddd";  
});
```

Test it—the button doesn’t work. Fix it:

```js
document.getElementById("colorBtn").addEventListener("click", () => {  
    document.querySelector("header").style.backgroundColor = "#ddd";  
});
```

Test again—it works! Commit the fix:

```txt
git add script.js  
git commit -m "Fix button color change bug"
```

## Step 3: Merge into main and develop
Merge into main:

```txt
git checkout main  
git merge release/1.0
```

Tag the release:

```txt
git tag 1.0
```

Merge back into develop:

```txt
git checkout develop  
git merge release/1.0
```

## Step 4: Push to Remote
Push everything:

```txt
git push origin main  
git push origin develop  
git push origin --tags
```

## Intentional Mistake: Forgetting the Tag
If we forget to tag, it’s hard to know which commit is version 1.0. Let’s add the tag now:

```txt
git checkout main  
git tag 1.0  
git push origin --tags
```

## Why This Matters
The release branch ensures stability for production. Merging into both main and develop keeps the branches in sync.

## Reflection
- Why is tagging important for releases?
- What happens if we don’t merge the release branch into develop?