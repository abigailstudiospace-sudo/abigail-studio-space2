# Abigail Studio Space website

A six page static website for Abigail Studio Space.

## Pages

Home, Services, Work, About and team, Process, and Contact.

## Website technology

This is plain HTML, CSS and JavaScript. It has no package installation or build command. The contact form prepares an email on the visitor's device and does not send it automatically.

## Important content notes

The two portfolio examples are fictional studio concepts. They are labelled as concepts and are not client projects. No client testimonials, client results, qualifications or additional staff have been invented.

Before making the site public, add Abigail's WhatsApp number with country code if the WhatsApp contact option is wanted. Add only real client work, approved testimonials, team names and photographs, and verified professional details.

## Publish with GitHub Pages

A GitHub Actions workflow is included at `.github/workflows/deploy.yml`. On every push to the `main` branch it first checks that the six pages and their local links and assets are present. Only if that check passes does it publish the site to GitHub Pages.

1. Create a GitHub account and verify the email address.
2. Install GitHub Desktop from `https://desktop.github.com/` and sign in.
3. Extract this website folder on your computer.
4. In GitHub Desktop, add the extracted folder as a local repository. If it is not a Git repository yet, choose the option to create one in that folder.
5. Review the files, enter a first commit message such as `Add Abigail Studio Space website`, and commit to `main`.
6. Choose **Publish repository**. Use the name `abigail-studio-space`. Select **Public** only if you are comfortable making the website source and its assets publicly viewable. Do not upload passwords, access tokens or private client material.
7. On GitHub, open the repository, choose **Settings**, then **Pages**, and set the publishing source to **GitHub Actions** if it is not already selected.
8. Open the **Actions** tab and wait for **Publish Abigail Studio Space** to finish successfully.
9. Return to **Settings**, then **Pages** to find the published site address. It will usually look like `https://YOUR-USERNAME.github.io/abigail-studio-space/`.

Every later commit pushed to `main` will publish an updated version of the website.
