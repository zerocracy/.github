[![License](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/zerocracy/judges-action/blob/master/LICENSE.txt)
[![Stars](https://img.shields.io/github/stars/zerocracy)](https://github.com/zerocracy)
[![Telegram](https://img.shields.io/badge/Telegram-join-active?logo=telegram)](https://t.me/zerocracy)
[![Zerocracy vitals](https://zerocracy.github.io/judges-action/zerocracy-badge.svg)](https://zerocracy.github.io/judges-action/zerocracy-vitals.html)

[Zerocracy] boosts the productivity of software teams by rewarding and punishing programmers when they deserve it.

First, you get a token at [zerocracy.com][Zerocracy].
In one repository, add the collection and rendering steps from the
[example workflow][judges-action]. The first step collects activity with
`judges-action`. The next uses [pages-action] to turn the factbase into an
HTML report. For example, `foo.fb` produces `pages/foo-vitals.html`.
To publish it, select GitHub Actions as the Pages source and deploy the
generated `pages` directory with a [Pages workflow][publishing].
Here is [our published report][vitals].
You and all your team members will know who contributes how much.
You will be able to reward them based on this information.
You can also let [Zerocracy] distribute money among programmers, according to their contribution.

If you want to discuss, join our [Telegram chat](https://t.me/zerocracy).

[Zerocracy]: https://www.zerocracy.com
[vitals]: https://zerocracy.github.io/judges-action/zerocracy-vitals.html
[how-it-works]: https://www.zerocracy.com/how-it-works
[judges-action]: https://github.com/zerocracy/judges-action
[pages-action]: https://github.com/zerocracy/pages-action
[publishing]: https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages
