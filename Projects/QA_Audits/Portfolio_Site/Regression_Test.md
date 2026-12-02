# Website Regression Test

- **Website / release:** Portfolio Website / v2.5
- **Change being tested:** Reformatted entire website
- **Date / tester:** 12/01/26 / PAul Matasovsky
- **Browsers / devices:** Chrome, Firefox / Laptop, iPhone
- **Environment:** Production

**Result values:** Pass · Fail · Blocked · N/A

## Navigation and Content

| ID | Check | Result | Bug ID |
|---|---|---|---|
| REG-01 | Main menu, footer menu, and breadcrumbs work on every page. | Pass | |
| REG-02 | Internal links do not lead to 404 pages. | Pass | |
| REG-03 | External links open the right destination. | Pass | |
| REG-04 | Site search returns relevant results, if the site has search. | N/A | |
| REG-05 | Page titles and headings match the page content. | Pass | |
| REG-06 | Images, downloads, and embedded media load. | Pass | |
| REG-07 | A made-up URL shows the site's 404 page. | Pass | |

## Forms

| ID | Check | Result | Bug ID |
|---|---|---|---|
| REG-08 | Required fields show a clear error when left empty. | Pass | |
| REG-09 | Invalid input (such as a bad email address) is rejected with a clear message. | Pass | |
| REG-10 | A valid submission shows a confirmation. | Pass | |
| REG-11 | The submission arrives at its destination (such as an inbox), not in spam. | Pass | |

## Accounts and Access (sites with sign-in)

| ID | Check | Result | Bug ID |
|---|---|---|---|
| REG-12 | Sign in, sign out, and password reset work. | N/A | |
| REG-13 | Protected pages require sign-in. | N/A | |
| REG-14 | Each user role sees only what it should. | N/A | |

## Layout and Compatibility

| ID | Check | Result | Bug ID |
|---|---|---|---|
| REG-15 | Layout, fonts, colors, buttons, and icons match the design. | Pass | |
| REG-16 | Pages work at phone, tablet, and desktop widths. | Pass | |
| REG-17 | Touch controls and mobile forms work. | Pass | |
| REG-18 | Each supported browser shows the same behavior. | Pass | |

## Accessibility

See [Free Tools](https://github.com/PaulMatasovsky/qa-toolkit/blob/main/Reference/Free-Tools.md) for checkers that help with these items.

| ID | Check | Result | Bug ID |
|---|---|---|---|
| REG-19 | All controls can be reached and used with the keyboard alone. | Pass | |
| REG-20 | A visible focus outline shows on links, buttons, and form fields. | Fail | BUG-001 |
| REG-21 | Text meets WCAG AA contrast: 4.5:1 for normal text, 3:1 for large text. | Fail | BUG-002 |
| REG-22 | Meaningful images have alt text. Decorative images have empty alt text. | Pass | |
| REG-23 | Each page has one main heading, and heading levels do not skip. | Pass | |
| REG-24 | Form fields have visible labels. | Pass | |
| REG-25 | Content still works with the browser zoomed to 200%. | Pass | |

## Performance and Technical

| ID | Check | Result | Bug ID |
|---|---|---|---|
| REG-26 | Main pages load in a reasonable time on a mobile connection. | Pass | |
| REG-27 | The browser console shows no new errors, and no requests fail. | Pass | |
| REG-28 | Every page uses HTTPS with no mixed-content warnings. | Pass | |

## Content Management Systems (WordPress and similar)

| ID | Check | Result | Bug ID |
|---|---|---|---|
| REG-29 | Changes appear for signed-out visitors after the site and browser caches are cleared. | N/A | |
| REG-30 | Theme templates (header, footer, blog posts, 404 page) display correctly. | Pass | |
| REG-31 | Plugins still work after theme or plugin updates. | Pass | |
| REG-32 | Page titles and meta descriptions are set on main pages. | Pass | |
| REG-33 | Unpublished drafts and test pages are not visible to the public. | Pass | |

## Result

- **Overall status:** Fail
- **Sections or items skipped, and why:**
- **Retest needed:** REG-20 and REG-21 were retested on 12/02/26 after the fixes. Both pass.
- **Notes:** BUG-001 logged from REG-20 and BUG-002 from REG-21. Both are fixed.
