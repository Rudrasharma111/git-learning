# Git Learning Assignment

This repository is created to practice Git and GitHub basics.

## What I Learned
- How to create and clone a GitHub repository
- How to stage and commit files using Git
- How to create and switch branches
- How to create and merge a pull request

## Work Done
- Created a GitHub repository and cloned it locally
- Added and committed a README file
- Created a new branch and made changes
- Pushed changes and merged them using a pull request

## Tools Used
- Git
- GitHub
- Visual Studio Code



# Set Git username
git config --global user.name "Rudra Sharma"

# Set Git email
git config --global user.email "sharmarudra129@gmail.com"


# Clone the GitHub repository to local system
git clone https://github.com/Rudrasharma111/git-learning.git

# Move into the cloned repository folder
cd git-learning


# Create a README file
touch README.md


# Stage the README file
git add README.md

# Commit the staged file
git commit -m "Add README file"


# Push commit to GitHub main branch
git push origin main


# Create a new branch and switch to it
git checkout -b feature-branch


# Switch back to main branch
git checkout main

# Pull latest changes from GitHub
git pull origin main
