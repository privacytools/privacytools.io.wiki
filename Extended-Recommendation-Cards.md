Now that recommendations are on their own pages, we can expand on the information we provide for each section. The first phase of this expansion in our information are extended recommendation cards: Essentially a larger version of our product cards on each page that include additional information like pros and cons

To get started with extended recommendations, add the following code to the [front matter](https://jekyllrb.com/docs/front-matter/) of the page:

```
use-extended-cards: true
```

The new cards are backwards-compatible with the old ones, which means the information on the classic single-page layout site will not be affected, but we can still keep it up to date. Pretty neat!

Old cards looked like this:

```
  {% include card.html color="primary"
  title="Njalla - Domain Registration"
  image="/assets/img/provider/Njalla.png"
  url="https://njal.la/"
  tor="http://njalladnspotetti.onion"
  description="Njalla only needs your email or jabber address in order to register a domain name for you. Created by people from The Pirate Bay and IPredator VPN. Accepted Payments: Bitcoin, Litecoin, Monero, DASH, Bitcoin Cash and PayPal. A privacy-aware domain registration service."
  %}
```

New ones use the same layout, with additional variables:

```
{% include card.html color="success"
title="Tor Browser"
image="/assets/img/tools/Tor-Browser.png"
url="https://www.torproject.org/"
tor="http://expyuzz4wqqyqhjn.onion"
pros="Pro 1, E2EE, Cool Things"
comments="Another Thing"
cons="This is a bad one, So is this!"
github="commit"
github-id="c87ed1814a36a1b0a850be51931388746d42416d"
footer='OS: Windows, macOS, Linux, <a href="https://mike.tig.as/onionbrowser/">iOS</a>, <a href="https://www.torproject.org/docs/android.html.en">Android</a>, <a href="https://github.com/torbsd/openbsd-ports">OpenBSD.</a>'
description="Tor Browser is your choice if you need an extra layer of anonymity. It's a modified version of Firefox, it comes with pre-installed privacy add-ons, encryption and an advanced proxy."
%}
```
**Original Variables**
- `title`
- `labels`
- `image`
- `url`
- `tor`
- `footer`
- `description`

**New Additional Variables**
- `pros`: A comma-separated list of pros. Keep these pretty short, they'll be in a condensed list.
- `comments`: A comma-separated list of comments. These should be used for things that people may want to know about, but aren't necessarily a feature or drawback. For example, Qt vs GTK, or Chromium vs Gecko.
- `cons`: A comma-separated list of cons. Anything that may potentially reduce privacy should be listed.
- **GitHub**: We're adding a link to the relevant GitHub discussion or commit in the footer for transparency, so people can see exactly when and why a tool was added to the site.
   - `github`: `issue`, `pull`, or `commit` (in that order of preference if multiple apply)
   - `github-id`: either an issue/PR number (`101`) or a commit hash (7+ characters, `c87ed18`).