Here's an example of how to set up a github action to automatically update the HTML file. It will only happen when the two conditions are met:

- ACL file is valid and passes the deploy step to Tailscale
- The newly generated HTML file differs from what is in the repo

When that happens it will automatically push a new commit with the newly generated HTML network map.

To set this up, copy and paste this into your ".github/workflows" directory of your project.

https://github.com/SimplyMinimal/tailscale-network-topology-mapper/blob/main/.github/workflows/tailscale.yml