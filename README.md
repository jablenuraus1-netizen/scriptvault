# ScriptVault

A responsive static GitHub script catalogue. Connect repositories, sync file trees, search by filename/path/language, inspect source, copy code, download files, and review recent commits.

## Run locally
Open `index.html` in a browser. No package manager, dependencies, build step, or database is required.

## Features
- Multiple public GitHub repositories; optional token for private repositories
- Live GitHub REST API sync and source indexing
- Search by path, repository, or language
- Source viewer, raw GitHub link, copy and download
- Recent commit feed and repository management
- Responsive dark interface

## Private repositories
Use a fine-grained GitHub personal access token with read-only Contents and Metadata permissions for only the repositories you need. The token is stored in browser sessionStorage and sent directly to GitHub over HTTPS. It is not saved in this repository. Avoid using a personal token on shared or untrusted devices. Repository selections are stored in localStorage. Source files remain on GitHub. GitHub API rate limits and recursive tree truncation apply.

## Deploy
Host as a static site on GitHub Pages, Cloudflare Pages, Netlify, or any static web server.
