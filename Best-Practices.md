# Best Practices

Check this before starting a task.

## Structure

| Practice | Why | How to check |
|---|---|---|
| Plain HTML + one style.css + small JS. No build step, no framework | Anyone who knows basic HTML can maintain it after you graduate | Can a new student edit a page after reading one file? |
| Every page is complete with JavaScript off | Menus and content never depend on a script loading | Turn JS off in the browser; nav + content still there |
| Nav and footer identical on every page | Visitors trust consistency; one missed copy looks broken | Compare pages side by side / automated check |
| Relative links only (no leading /) | Works on github.io and a custom domain unchanged | Search the code for href="/ |
| Flat file names: lowercase-with-dashes.html | No broken links from capitals or spaces | — |

## CSS

| Practice | Why | How to check |
|---|---|---|
| All styling in style.css — no style="" attributes, no <style> blocks | One place to change anything | Search for style= and <style |
| Use the CSS variables for colours and spacing | Change the brand once, the whole site follows | No raw hex codes outside :root |
| Reuse existing classes before adding new ones | Keeps the stylesheet small and consistent | — |
| Comment each section of style.css | The next person can find things | — |

## Accessibility

| Practice | Why | How to check |
|---|---|---|
| One h1 per page; headings in order (h2, then h3) | Screen readers navigate by headings | HeadingsMap browser extension |
| Text contrast at least 4.5:1; gold never on white | Readable for everyone, outdoors, on cheap screens | WebAIM contrast checker |
| Every image has alt text (decorative: alt="") | Screen readers + broken-image fallback | Validator flags missing alt |
| Visible focus outline; everything reachable by Tab | Keyboard users | Tab through each page |
| Buttons that do things are <button>; links that go places are <a> | Correct behaviour for keyboards and screen readers | — |
| Respect 'reduce motion' | Animations can make some people ill | Turn on reduce motion in OS settings |

## Performance

| Practice | Why | How to check |
|---|---|---|
| Resize images to ≤ 2000px and use WebP (squoosh.app) | Phones on school Wi-Fi | Page loads in < 2 s on a phone |
| Give every image width + height and loading="lazy" below the fold | Stops the page jumping while it loads | — |
| No heavy libraries for small effects | Every script is something to maintain and load | — |

## SEO / sharing

| Practice | Why | How to check |
|---|---|---|
| Unique <title> and meta description on every page | How the page appears in Google | — |
| Open Graph tags + share image | How links look when texted or posted | opengraph.xyz |

## Content

| Practice | Why | How to check |
|---|---|---|
| Never invent a number, date, name, or quote | One false claim cheapens every true one | — |
| Unknown content = visible placeholder, never a guess | Nothing wrong reaches a sponsor | Search for TODO before launch |
| No dollar totals or fundraising goals; spending as % | 'Half funded' makes sponsors think you're fine | — |
| No stat counters or empty awards sections | A '0' advertises what a rookie lacks | — |
| Every date on the site has an owner and a review cadence | Stale dates are the loudest amateur signal | Quarterly date review |
| Never claim the old team's number, record, or awards | We register as a rookie; claiming continuity invites eligibility questions | — |
| Plain words, active voice, no exclamation marks | Reads as a serious program | — |

## Privacy

| Practice | Why | How to check |
|---|---|---|
| Students: first name + last initial only | Minors on a public page; FIRST Youth Protection guidance | — |
| Photos only with a signed media release on file | FIRST Youth Protection + school FERPA policy | Check the release list |
| Forms collect the minimum; owned by a team account | Student data safety; survives graduation | — |
| Never post passwords, Discord invites, or private Drive links publicly | The site is public and indexed | — |

## Workflow

| Practice | Why | How to check |
|---|---|---|
| Make changes on a branch → pull request → one review → merge | Nothing broken goes live unseen | — |
| Small commits with clear messages | Easy to find and undo a mistake | — |
| Update the Tracker and Change Log every session | Everyone knows what's done and what's next | — |
| Check every change on a phone before merging | Most visitors are on phones | — |
