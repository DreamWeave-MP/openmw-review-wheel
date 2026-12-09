+++
title = "OpenMW review wheel"
description = "Picks a Maintainer and a Developer for every new OpenMW merge request, assigns them on GitLab and pings them on Discord."

[taxonomies]
tags = ["Tool", "OpenMW", "Discord", "GitLab"]
+++

An automated Wheel of Pain for OpenMW. When a merge request opens on `gitlab.com/OpenMW/openmw`,
`openmw-review-wheel` spins over the people holding the reviewer role on Discord, assigns one
Maintainer and one Developer on GitLab, and pings them in the review channel. A winner who can't
review it presses a button and the wheel spins again. Once a week it also spins for a few MRs that
have gone quiet.

<!-- more -->

Download the Linux executable from the release below, put a `wheel.toml` beside it and run:

```sh
openmw-review-wheel --config wheel.toml --check
openmw-review-wheel --config wheel.toml
```

Setup, tokens, configuration and privacy are in the repository's README.
