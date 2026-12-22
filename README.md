# zellingo.app

Forwards every visit to the same path on https://exzellent.github.io/zellingo (temporary, since 22 Dec 2026).
Change it back to https://zellingo.com once that domain is off its registration hold: revert the commit that added this line.
The real site lives in [EXZELLENT/zellingo](https://github.com/EXZELLENT/zellingo).
This repo exists only because a GitHub Pages site can serve a single custom domain.

`index.html` and `404.html` must stay identical: Pages serves `404.html` for any unknown path.

DNS (checkdomain): A @ 185.199.108.153, .109.153, .110.153, .111.153 and CNAME www exzellent.github.io.
