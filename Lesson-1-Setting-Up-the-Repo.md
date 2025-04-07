# Lesson 1: Setting Up the Repo and Understanding Basic Git Commands

## Goal
We’re going to initialize a Git repo, create main and develop branches, add the initial website code, and push everything to a remote repository. This sets the foundation for our project.

## Step 1: Initialize the Repo
Let’s start by creating a new folder called portfolio on your computer and opening it in your terminal. Type this command:

![image](https://github.com/user-attachments/assets/8ddd5eb7-6795-4caa-a321-4d6e1b755adc)

![image](https://github.com/user-attachments/assets/688411b6-ac0f-4be7-af30-fcd56e656fec)

![image](https://github.com/user-attachments/assets/dfd33729-d969-44be-a447-45c769d4158a)

```txt
git init
```

You should see output like this:

`Initialized empty Git repository in /path/to/project/.git/`

![image](https://github.com/user-attachments/assets/15d73e9c-857d-4ebc-8bc2-f06201ada310)

This command sets up a new Git repository—it’s like telling Git, “Hey, I want you to track changes in this project.” Check that it worked by typing `ls -a` on linux or `dir .` in windows—you should see a .git folder. Optionally you can also confirm that the .git folder exists using your operating system's file explorer, you might just need to enable hidden files and folders.

![image](https://github.com/user-attachments/assets/8a99e280-dfb0-4c5b-bf2e-80b82daa20e8)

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
![image](https://github.com/user-attachments/assets/09faa712-403e-42ab-baea-a4634de3c07c)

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
![image](https://github.com/user-attachments/assets/cf18831a-dabd-463a-92fa-ce3864dab31a)

- **script.js**:

```js
document.getElementById("colorBtn").addEventListener("click", () => {  
    document.querySelector("header").style.backgroundColor = "#ddd";  
});
```
![image](https://github.com/user-attachments/assets/9a3d6414-b644-4c2f-b36d-41fcd83a920f)

Save these files, then open index.html in your browser. You should see a simple page with a header, a `Home` link, and a button. Click the button—the header background should change color.

![image](https://github.com/user-attachments/assets/24d37482-902d-4c04-944a-b1af92d622bf)
![image](https://github.com/user-attachments/assets/d6b905d3-bf65-4ce8-882d-397b67ce9ad4)

Now, let’s tell Git to track these files. Type:

```txt
git add .
```
![image](https://github.com/user-attachments/assets/3c30d33b-e69f-4d00-ac8e-b08c45a40472)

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
![image](https://github.com/user-attachments/assets/ca103be2-2156-4bd3-9ea3-ec3ba0f899b6)

## Step 3: Create the main Branch
Git might have named your branch main already. Let’s make sure by typing:

```txt
git branch -M main
```
![image](https://github.com/user-attachments/assets/fe9b51e8-013e-4cd0-8239-1c79ea181e28)

This ensures your branch is named main, which is our production branch—only stable, released code goes here.

## Step 4: Create the develop Branch
Now, create a develop branch by typing:

```txt
git checkout -b develop
```

You’ll see:

`Switched to a new branch 'develop'`

![image](https://github.com/user-attachments/assets/2d7ff1de-a8ce-4481-83a1-25891213bc67)

This branch is where we’ll do most of our work. Type
```txt
git branch
```
to see your branches—you’ll see main and develop, with a star next to develop.

![image](https://github.com/user-attachments/assets/40d1e1e2-d7ca-4fae-9979-7d233031978d)

## Step 5: Push to a Remote Repo
Let’s push our work to GitHub. Replace <repo-url> with your GitHub repo URL (e.g., https://github.com/sponge/portfolio.git). Type:

![image](https://github.com/user-attachments/assets/5a3f8bcc-a50a-4ec2-946e-780b41cd72e9)
![image](https://github.com/user-attachments/assets/50f398b2-a7ae-47c2-99ec-9228bc40905a)
![image](https://github.com/user-attachments/assets/71430d78-1d1b-4207-9265-6e58cb3741a2)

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
![image](https://github.com/user-attachments/assets/8450fcec-fa6c-4cc9-b90b-34e40da86880)

Check GitHub—you should see both branches there.

![image](https://github.com/user-attachments/assets/28b7dc98-5106-4dd2-b06e-c4ed8c0c4f2c)

## Intentional Mistake: Let’s Make a Mistake
Try typing just ```test
git add
``` without the dot. You’ll see an error like:

**error: pathspec 'file' did not match any file(s) known to git**

![image](https://github.com/user-attachments/assets/3c5cdbbf-4b70-4a4f-b0b0-8f2393c5909e)

This happens because `git add` needs to know what to stage. Fix it by running:
```txt
git add .
```
![image](https://github.com/user-attachments/assets/4be61fc6-4838-434b-a959-160bba7d1839)

(There is nothing to commit, so there will be no output in the terminal)

## Why This Matters
Setting up main and develop establishes the Gitflow foundation. main is for production, and develop is for integrating new features.

## Reflection
- What does having two branches (main and develop) help us achieve?
- How does pushing to a remote repo help our team collaborate?