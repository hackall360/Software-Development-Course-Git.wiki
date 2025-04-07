# Lesson 5: Intermediate/Advanced Git Commands

## Goal
We’ll learn rebasing, stashing, and cherry-picking to manage complex workflows.

## Step 1: Rebasing a Feature Branch
Create a new feature branch:

```txt
git checkout develop  
git checkout -b feature/add-contact-page
```

Add contact.html:

```html
<!DOCTYPE html>  
<html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Contact Me</title>  
    <link rel="stylesheet" href="styles.css">  
</head>  
<body>  
    <header>  
        <h1>Contact Me</h1>  
        <nav>  
            <a href="index.html">Home</a>  
            <a href="about.html">About</a>  
            <a href="contact.html">Contact</a>  
        </nav>  
    </header>  
    <main>  
        <p>Email me at sponge@example.com!</p>  
    </main>  
</body>  
</html>
```

Update the <nav> in index.html and about.html:

```html
<nav>  
    <a href="index.html">Home</a>  
    <a href="about.html">About</a>  
    <a href="contact.html">Contact</a>  
</nav>
```

Commit:

```txt
git add .  
git commit -m "Add contact page and update nav"
```

On develop, add a footer to index.html:

```txt
git checkout develop
```

Edit index.html:

```html
<footer>  
    <p>© 2025 Sponge</p>  
</footer>
```

Commit:

```txt
git add index.html  
git commit -m "Add footer to index.html"
```

Rebase your feature branch:

```txt
git checkout feature/add-contact-page  
git rebase develop
```

Resolve any conflicts, then:

```txt
git add index.html  
git rebase --continue
```

Merge into develop:

```txt
git checkout develop  
git merge feature/add-contact-page
```

Check the history:

```txt
git log --oneline --graph
```

## Step 2: Stashing Changes
Edit styles.css:

```css
footer {  
    padding: 10px;  
}
```

Try switching branches:

```txt
git checkout main
```

You’ll get an error. Stash your changes:

```txt
git stash
```

Now switch:

```txt
git checkout main  
git checkout develop
```

Bring your changes back:

```txt
git stash pop
```

Commit:

```txt
git add styles.css  
git commit -m "Add padding to footer"
```

## Step 3: Cherry-Picking
Create a new branch:

```txt
git checkout develop  
git checkout -b feature/small-tweak
```

Add a comment to script.js:

```js
// Added a comment for clarity  
document.getElementById("colorBtn").addEventListener("click", () => {  
    document.querySelector("header").style.backgroundColor = "#ddd";  
});
```

Commit:

```txt
git add script.js  
git commit -m "Add comment to script.js"
```

Switch to develop:

```txt
git checkout develop
```

Cherry-pick the commit (replace <commit-hash> with the hash from git log --oneline):

```txt
git cherry-pick <commit-hash>
```

## Why This Matters
Rebasing keeps the commit history clean, stashing lets you pause work, and cherry-picking applies specific changes without merging entire branches.

## Reflection
- When might you use rebasing in a real project?
- How could stashing or cherry-picking help you manage your workflow?