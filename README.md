# zellingo.app

Forwards every visit to the same path on https://zellingo.de (the main Zellingo address since 25 Dec 2026).
If zellingo.com becomes the main address once its registration hold is lifted, change the target here.
The real site lives in [EXZELLENT/zellingo](https://github.com/EXZELLENT/zellingo).
This repo exists only because a GitHub Pages site can serve a single custom domain.

`index.html` and `404.html` must stay identical: Pages serves `404.html` for any unknown path.

DNS (checkdomain): A @ 185.199.108.153, .109.153, .110.153, .111.153 and CNAME www exzellent.github.io.
