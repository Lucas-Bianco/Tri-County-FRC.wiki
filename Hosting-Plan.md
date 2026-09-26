# Hosting Plan

How the site is hosted, step by step, so it survives graduations.

| Step | What | Why / how | Cost | Who | Status | Notes |
|---|---|---|---|---|---|---|
| 1 | GitHub repository | Source + history in one place; git history is the backup | Free | Lucas | Done |  |
| 2 | GitHub Pages deploy (one workflow) | Free hosting with HTTPS. Keep ONLY 'Deploy static content'; remove the Jekyll workflow so two deploys don't race | Free | Lucas | In progress | Tracker SET-06 |
| 3 | Confirm the live URL works | https://lucas-bianco.github.io/Tri-County-FRC/ — check every page and a phone | Free | Lucas | Not started |  |
| 4 | Relative links everywhere | href="about.html", never "/about.html" — works on github.io AND a custom domain with no edits | Free | Web team | In progress |  |
| 5 | Move repo into a GitHub Organization | Multiple owners (incl. a mentor) so access survives graduation. Transfer keeps history | Free | Lucas + advisor | Not started | Settings → Transfer |
| 6 | Branch protection on main | Changes go through a pull request with one review | Free | Org owner | Not started |  |
| 7 | Automated checks | GitHub Action: HTML validator + broken-link checker on every push | Free | Web team | Not started |  |
| 8 | Register tricountyrobotics.org | Cloudflare Registrar or Porkbun (~$10–12/yr). Register with a TEAM email, auto-renew ON, prepay 5 years (~$50). Buy .com too and redirect | ~$12/yr | Advisor | Not started | Never a personal Gmail — whoever owns the inbox owns the site |
| 9 | DNS records | 4 A records → 185.199.108.153 / .109.153 / .110.153 / .111.153; CNAME www → lucas-bianco.github.io (org name after transfer) | Free | Advisor | Not started |  |
| 10 | Custom domain in Pages settings + Enforce HTTPS | Creates a CNAME file; tick HTTPS once the certificate is issued (usually < 1 hour) | Free | Web lead | Not started |  |
| 11 | Update absolute URLs | Canonical, og:url/og:image, sitemap, robots.txt, 404 fallback links → new domain | Free | Web lead | Not started |  |
| 12 | Team email at the domain | Cloudflare Email Routing (free) forwards sponsors@ / mentors@ / info@ to the team Gmail | Free | Advisor | Not started |  |
| 13 | Google Search Console + sitemap | So the site shows up when people search the team | Free | Web lead | Not started |  |
| 14 | Privacy-friendly analytics (optional) | Cloudflare Web Analytics or GoatCounter — no cookie banner needed | Free | Web lead | Not started |  |
| 15 | Record all logins where the school keeps them | Registrar, GitHub org, Google accounts, Cloudflare — in the team handbook, owned by the advisor | Free | Advisor | Not started | The #1 way team sites die is a graduate taking the login |
| 16 | Yearly hand-off check (every June) | Confirm 2+ owners, domain renewal date, next year's web lead named | Free | Advisor | Not started |  |
| — | Don't: host on the school district CMS | You lose the URL, the design, and the ability to hand it off | — | — | Won't do |  |
| — | Don't: Wix / Squarespace | Monthly cost, builder badge, can't be versioned or reviewed | — | — | Won't do |  |
