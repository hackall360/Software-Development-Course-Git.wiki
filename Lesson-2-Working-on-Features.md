# Lesson 2: Working on Features and Merging into Develop

## Goal
We’ll create a feature branch, add an About page (about.html), merge it into develop, and handle a merge conflict.

## Step 1: Create a Feature Branch
Make sure you’re on develop:

```txt
git checkout develop
```

Create a new branch:

```txt
git checkout -b feature/add-about-page
```

You’ll see:

`Switched to a new branch 'feature/add-about-page'`

We branch from develop to keep main stable.

## Step 2: Add the About Page
Create about.html with this code:

```html
<!DOCTYPE html>  
<html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>About Me</title>  
    <link rel="stylesheet" href="styles.css">  
</head>  
<body>  
    <header>  
        <h1>About Me</h1>  
        <nav>  
            <a href="index.html">Home</a>  
            <a href="about.html">About</a>  
        </nav>  
    </header>  
    <main>  
        <p>Hi, I'm Sponge! This is my portfolio.</p>  
    </main>  
</body>  
</html>
```

Update the <nav> in index.html:

```html
<nav>  
    <a href="index.html">Home</a>  
    <a href="about.html">About</a>  
</nav>
```

Test it in your browser—click the `About` link to see the new page. Commit the changes:

```txt
git add .  
git commit -m "Add about page and update nav"
```

## Step 3: Create a Merge Conflict (Intentional Mistake)
Switch to develop:

```txt
git checkout develop
```

Edit index.html to add a ‘Contact’ link:

```html
<nav>  
    <a href="index.html">Home</a>  
    <a href="contact.html">Contact</a>  
</nav>
```

Commit this:

```txt
git add index.html  
git commit -m "Add contact link to nav (for conflict)"
```

## Step 4: Merge into develop
Try merging:

```txt
git merge feature/add-about-page
```

You’ll see a conflict:

`CONFLICT (content): Merge conflict in index.html`

Open index.html—you’ll see conflict markers:

```txt
<nav>  
    <a href="index.html">Home</a>  
<<<<<<< HEAD  
    <a href="contact.html">Contact</a>  
=======  
    <a href="about.html">About</a>  
>>>>>>> feature/add-about-page  
</nav>
```

Resolve it by combining both links:

```html
<nav>  
    <a href="index.html">Home</a>  
    <a href="about.html">About</a>  
    <a href="contact.html">Contact</a>  
</nav>
```

Finish the merge:

```txt
git add index.html  
git commit
```

## Step 5: Push to Remote
Push the updated develop branch:

```txt
git push origin develop
```

## Why This Matters
Feature branches isolate work, preventing unstable code from reaching main. Merging into develop ensures all features are integrated and tested together.

## Reflection
- How did it feel to resolve that merge conflict?
- Why do we use feature branches instead of working directly on develop?