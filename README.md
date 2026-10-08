# bearandhati-oss.github.io (root site)

Holds only the universal links file for Folkguard's invite links (`/folkguard/join*`). It must be at the root of `bearandhati-oss.github.io`, so it's published to the `bearandhati-oss/bearandhati-oss.github.io` repo, not the `folkguard` repo. `.nojekyll` makes GitHub Pages serve the `.well-known` folder.

If that repo already exists, copy `.well-known/apple-app-site-association` and `.nojekyll` into it instead of replacing it.
