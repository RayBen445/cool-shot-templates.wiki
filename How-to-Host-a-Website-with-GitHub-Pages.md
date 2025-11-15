# How to Host a Website with GitHub Pages

GitHub Pages is a free service from GitHub that allows you to host a static website (like our HTML/CSS Portfolio Template) directly from your repository.

Here are the complete steps to get your site live.

## Step 1: Go to Repository Settings

In the repository you want to host (e.g., your new portfolio repository, **not** the template hub), click on the **"Settings"** tab.



## Step 2: Navigate to "Pages"

In the settings menu on the left, click on the **"Pages"** tab.

## Step 3: Configure the Source

This is the most important step.
1.  Under "Build and deployment," make sure the "Source" is set to **"Deploy from a branch"**.
2.  Under "Branch," select your main branch (it's usually named `main` or `master`).
3.  Leave the folder as **`/root`**.
4.  Click **"Save"**.



## Step 4: Wait for Deployment

After you click "Save," GitHub will start a "GitHub Action" to build and deploy your site. This usually takes 1-2 minutes.

You can see the progress on your repository's "Actions" tab.

## Step 5: Visit Your Live Site!

Once the deployment is complete (the "Action" shows a green checkmark), go back to **"Settings"** -> **"Pages"**.

At the top of the page, you will see a green box that says:
**"Your site is live at: https://username.github.io/repository-name/"**

Click that link to see your new website! Any time you push new code to your `main` branch, GitHub Pages will automatically re-deploy the site with your changes.
