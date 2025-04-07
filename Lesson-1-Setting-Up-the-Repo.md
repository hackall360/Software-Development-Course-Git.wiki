# Lesson 1: Setting Up the Repo and Understanding Basic Git Commands

## Goal
We’re going to initialize a Git repo, create main and develop branches, add the initial website code, and push everything to a remote repository. This sets the foundation for our project.

## Step 1: Initialize the Repo
Let’s start by creating a new folder called portfolio on your computer and opening it in your terminal. Type this command:

```txt
git init
```

You should see output like this:

`Initialized empty Git repository in /path/to/project/.git/`

This command sets up a new Git repository—it’s like telling Git, “Hey, I want you to track changes in this project.” Check that it worked by typing `ls -a` on linux or `dir .` in windows—you should see a .git folder. Optionally you can also confirm that the .git folder exists using your operating system's file explorer, you might just need to enable hidden files and folders.

## Step 2: Create the Initial Files
We need some files for our website. Here’s the code for a simple portfolio site with a homepage, styles, and a button that changes the header color. Create these files in your portfolio folder:

- **index.html**:

```html
<!DOCTYPE html>  
<html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>My Portfolio</title>  
    <link rel="stylesheet" href="styles.css">  
</head>  
<body>  
    <header>  
        <h1>My Portfolio</h1>  
        <nav>  
            <a href="index.html">Home</a>  
        </nav>  
    </header>  
    <main>  
        <p>Welcome to my portfolio!</p>  
        <button id="colorBtn">Change Header Color</button>  
    </main>  
    <script src="script.js"></script>  
</body>  
</html>
```

- **styles.css**:

```css
body {  
    font-family: Arial, sans-serif;  
    margin: 0;  
    padding: 20px;  
}  
header {  
    background-color: #f0f0f0;  
    padding: 10px;  
}  
nav a {  
    margin-right: 10px;  
}
```

- **script.js**:

```js
document.getElementById("colorBtn").addEventListener("click", () => {  
    document.querySelector("header").style.backgroundColor = "#ddd";  
});
```

Save these files, then open index.html in your browser. You should see a simple page with a header, a `Home` link, and a button. Click the button—the header background should change color.

Now, let’s tell Git to track these files. Type:

```txt
git add .
```

This stages all the files. Then type:

```txt
git commit -m "Initial commit: Add basic website files"
```

You’ll see output like:

```txt
[main (root-commit) a1b2c3d] Initial commit: Add basic website files  
 3 files changed, 50 insertions(+)  
 create mode 100644 index.html  
 create mode 100644 styles.css  
 create mode 100644 script.js
```

## Step 3: Create the main Branch
Git might have named your branch main already. Let’s make sure by typing:

```txt
git branch -M main
```

This ensures your branch is named main, which is our production branch—only stable, released code goes here.

## Step 4: Create the develop Branch
Now, create a develop branch by typing:

```txt
git checkout -b develop
```

You’ll see:

`Switched to a new branch 'develop'`

This branch is where we’ll do most of our work. Type
```txt
git branch
```
to see your branches—you’ll see main and develop, with a star next to develop.

## Step 5: Push to a Remote Repo
Let’s push our work to GitHub. Replace <repo-url> with your GitHub repo URL (e.g., https://github.com/sponge/portfolio.git). Type:

```txt
git remote add origin <repo-url>  
git push -u origin main  
git push -u origin develop
```

You’ll see output like:

```txt
To https://github.com/sponge/portfolio.git  
 * [new branch]      main -> main  
Branch 'main' set up to track remote branch 'main' from 'origin'.
```

Check GitHub—you should see both branches there.

## Intentional Mistake: Let’s Make a Mistake
Try typing just `git add` without the dot. You’ll see an error like:

**error: pathspec 'file' did not match any file(s) known to git**

This happens because `git add` needs to know what to stage. Fix it by running:
```txt
git add .
```

## Why This Matters
Setting up main and develop establishes the Gitflow foundation. main is for production, and develop is for integrating new features.

## Reflection
- What does having two branches (main and develop) help us achieve?
- How does pushing to a remote repo help our team collaborate?