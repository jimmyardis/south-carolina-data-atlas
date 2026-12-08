# Public website publication

The South Carolina Data Atlas is developed in a **private** source repository. This public repository receives an explicitly selected static website build only.

## Hosting

To activate GitHub Pages, open [Settings → Pages](https://github.com/jimmyardis/south-carolina-data-atlas/settings/pages) and set:

- **Build and deployment → Source:** Deploy from a branch
- **Branch:** `main`
- **Folder:** `/(root)`

Once the website files have been published, the public address is:

https://jimmyardis.github.io/south-carolina-data-atlas/

## First publication

The owner must configure one repository secret **in the private source repository**:

`PUBLIC_ATLAS_DEPLOY_TOKEN`

It must be a fine-grained GitHub personal access token scoped **only** to `jimmyardis/south-carolina-data-atlas`, with **Contents: Read and write** and minimal other permissions. Configure expiration and renew it when necessary. Do not paste or commit the token.

Then run the private repository's **Publish public South Carolina Atlas** GitHub Actions workflow manually once. The workflow validates the project, copies only approved HTML and public statistical JSON files, and publishes the static site. Future changes to the approved site assets publish automatically.

## Important boundaries

The public release must not contain private Git history, ingestion scripts, research notebooks, workflows from the source repository, GitHub secrets, or private datasets. Review the public site's statistical caveats before using its analyses in high-stakes decisions.