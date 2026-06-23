# GitHub Pages Deployment Workflow

## Overview

This project demonstrates a CI/CD pipeline using GitHub Actions that automatically deploys a static website to GitHub Pages. Every push to the `main` branch is detected by GitHub Actions, which then builds and publishes the site without any manual steps. The workflow is scoped to only trigger when `index.html` changes, keeping deployments intentional and efficient.

## How It Works

1. Developer pushes a change to `index.html` on the `main` branch
2. GitHub Actions detects the change via the `paths` filter in the workflow trigger
3. The workflow checks out the code, packages it, and deploys it to GitHub Pages
4. The live site updates automatically within seconds — no manual action needed

## Live URL

https://dhruvmojidra619-hub.github.io/gh-deployment-workflow/

## Project URL

https://roadmap.sh/projects/github-actions-deployment-workflow

## Project URL

https://roadmap.sh/projects/github-actions-deployment-workflow
