# Secure Portfolio Website

My personal portfolio site, built and deployed with security in mind.

**Live site:** _add your pages.dev link here_

## Security Design
| Choice | Why |
|--------|-----|
| Static HTML/CSS, no JavaScript | Removes the most common attack surface (XSS via scripts) |
| No third-party resources (fonts, analytics, trackers) | Nothing loads from other domains, so the CSP can block everything external |
| Hosted on Cloudflare Pages over HTTPS | Encrypted connections and automatic deploys from this repo |
| Security headers via `_headers` file | Tells browsers to enforce strict protections (below) |
| `security.txt` (RFC 9116) | Standard way for researchers to report security issues |

## Security Headers
| Header | What it does |
|--------|--------------|
| `Content-Security-Policy` | Only allows styles and images from this site; blocks scripts, forms, and framing |
| `Strict-Transport-Security` | Forces browsers to always use HTTPS |
| `X-Content-Type-Options: nosniff` | Stops browsers from guessing file types |
| `X-Frame-Options: DENY` | Prevents the site from being embedded in other pages (clickjacking) |
| `Referrer-Policy` | Limits what URL information is shared with other sites |
| `Permissions-Policy` | Disables camera, microphone, location, and other browser features |
| `Cross-Origin-Opener-Policy` / `Cross-Origin-Resource-Policy` | Isolates the site from other origins |

## Scan Results
_Add screenshots of your securityheaders.com and Mozilla Observatory results here._

## Files
```
index.html                 Main page
style.css                  Styles
404.html                   Not-found page
_headers                   Security headers (read by Cloudflare Pages)
robots.txt                 Search engine rules
.well-known/security.txt   Security contact
```
