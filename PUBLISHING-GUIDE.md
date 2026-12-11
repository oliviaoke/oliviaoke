# Publish your GitHub profile README

GitHub displays a profile README when a public repository has the exact same name as your
username and contains a `README.md` in its root.

For this profile, create a **public repository named `oliviaoke`**.

1. Open https://github.com/new
2. Repository name: `oliviaoke`
3. Set visibility to **Public**.
4. Add a README file (or create the repository without one and upload this file).
5. Copy the contents of `profile-readme/README.md` into the new repository's root `README.md`.
6. Replace `Add your LinkedIn profile URL` with the correct public LinkedIn URL.
7. Save/commit the changes.

Do not create a repository called `oliviaoke-profile`; the repository name must exactly match
the GitHub username.

## Update the existing data-governance repository

The existing repository already has the intended folders (`data/`, `documentation/`,
`scripts/`, and `examples/`). Keep those folders intact. If the GitHub web page appears to
show files flattened at the root, open the repository's **Code** tab and verify the folder
view before changing anything.

To update the repository with the supplied project copy:

1. Open https://github.com/oliviaoke/enterprise-data-governance-framework
2. Choose **Add file → Upload files**.
3. Upload the contents of the `enterprise-data-governance-framework` folder, preserving
   its subfolders.
4. Commit with a message such as `Improve project documentation and structure`.

Avoid uploading the outer `olivia-github-portfolio-pack` folder itself. Upload the contents
of the inner project folder so that `README.md`, `data/`, `documentation/`, `scripts/`,
`examples/`, `.gitignore` and `LICENSE` sit at the repository root.

## Final checks

- Confirm the repository is Public.
- Confirm the README renders correctly.
- Open `data/` and `documentation/` to confirm the CSV and Markdown files are in the right places.
- Run the Python validation script locally:
  `python scripts/validate_registers.py`
- Pin the data-governance repository on the GitHub profile.
