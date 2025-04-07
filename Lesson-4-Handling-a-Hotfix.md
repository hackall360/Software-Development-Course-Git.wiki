# Lesson 4: Handling a Hotfix

## Goal
We’ll fix a critical bug in production and release version 1.0.1.

## Step 1: Create a Hotfix Branch
Branch from main:

```txt
git checkout main  
git checkout -b hotfix/1.0.1
```

We branch from main because it’s what’s live in production.

## Step 2: Fix the Bug
The header text is unreadable. Edit styles.css:

```css
header {  
    background-color: #000;  
    color: #000;  
}
```

Test it—it’s unreadable. Fix it:

```css
header {  
    background-color: #f0f0f0;  
    color: #000;  
}
```

Test again—it’s readable. Commit:

```txt
git add styles.css  
git commit -m "Fix header color for readability"
```

## Step 3: Merge into main and develop
Merge into main:

```txt
git checkout main  
git merge hotfix/1.0.1  
git tag 1.0.1
```

Merge into develop:

```txt
git checkout develop  
git merge hotfix/1.0.1
```

## Step 4: Push to Remote
Push everything:

```txt
git push origin main  
git push origin develop  
git push origin --tags
```

## Intentional Mistake: Forgetting to Merge into develop
Let’s see what happens if we skip merging into develop. Create a new release branch:

```txt
git checkout develop  
git checkout -b release/1.1
```

Check styles.css—the bug is still there. Fix it by merging the hotfix:

```txt
git checkout develop  
git merge hotfix/1.0.1  
git push origin develop
```

## Why This Matters
Hotfixes ensure quick fixes in production without disrupting ongoing development.

## Reflection
- Why is it important to merge into both main and develop?
- What happens if we only fix the bug in main?