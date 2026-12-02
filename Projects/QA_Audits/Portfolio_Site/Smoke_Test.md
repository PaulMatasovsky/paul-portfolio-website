# Website Smoke Test

> A quick check that the most important parts of a website work after a deployment or change. It usually takes 10 to 20 minutes on a small site.
> Mark each item **N/A** if it does not apply, and add rows for anything specific to your site. Enter a **Bug ID** for every **Fail**.
> Delete these instruction lines when you use the checklist.

- **Website / release: https://paulmatasovsky.com/ / v2.5**
- **Date / tester: 12/01/2026 / Paul Matasovsky**
- **Browser / device: Firefox, Chrome / Window 11 laptop, iPhone 17**
- **Environment: Production**

**Result values:** *Pass* 

## Pages and Navigation

| ID | Check | Result | Bug ID |
|---|---|---|---|
| SMK-01 | Homepage loads without errors. | Pass | |
| SMK-02 | Header, logo link, and main menu work. | Pass | |
| SMK-03 | Each main page loads. | Pass | |
| SMK-04 | Important internal and external links go to the right place. | Pass | |
| SMK-05 | Footer and contact links work. | Pass | |

## Forms and Content

| ID | Check | Result | Bug ID |
|---|---|---|---|
| SMK-06 | Main forms show errors for missing required fields and submit successfully. | Pass | |
| SMK-07 | Images, downloads (such as PDFs), and embedded content load. | Pass | |
| SMK-08 | No overlapping text, broken layouts, or leftover placeholder text. | Pass | |

## Mobile

| ID | Check | Result | Bug ID |
|---|---|---|---|
| SMK-09 | The mobile menu opens, closes, and its links work. | Pass | |
| SMK-10 | Buttons and forms are usable on a phone-sized screen. | Pass | |

## Accessibility Basics

| ID | Check | Result | Bug ID |
|---|---|---|---|
| SMK-11 | Each page can be navigated with the keyboard alone (Tab, Shift+Tab, Enter). | Pass | |
| SMK-12 | A visible focus outline shows which element is selected. | Fail | Bug001 |
| SMK-13 | Text is readable against its background color. | Pass | |

## Security and Technical

| ID | Check | Result | Bug ID |
|---|---|---|---|
| SMK-14 | The site loads over HTTPS without browser warnings. | Pass | |
| SMK-15 | Admin or private pages are not reachable without signing in. | Pass | |
| SMK-16 | The browser console shows no new errors on main pages. | Pass | |

## Result

- **Overall status:** Fail
- **Items marked N/A or Blocked, and why:** N/A
- **Notes:** SMK-12 failed. Need to add accessability underline or border for keyboard navigation. Fixed (BUG-001) and retested on 12/02/26: Pass.
