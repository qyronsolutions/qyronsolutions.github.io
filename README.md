# QYRON Solutions — public website (static)

Self-contained static copy of the public business site from QYRON Autonomous 1.0.1. Built for GitHub Pages. It does not call the Pi.

## What’s on the page

- Green QYRON Solutions brand (charcoal `#1A1D1F`, emerald `#00B37E`, lime `#B6F35C`, cream `#F4F1EA`)
- Three packages, prices unchanged, shown excluding VAT: Starter £49/mo + VAT and £199 setup + VAT; Business £99/mo + VAT and £399 setup + VAT; Pro £199/mo + VAT and £799 setup + VAT. Note: “All prices exclude VAT at 20%.”
- How it works, a browser-side demo of the four sample receptionists, and a consultation form
- Contact: [qyron.solutionsai@gmail.com](mailto:qyron.solutionsai@gmail.com) · Birmingham, UK · [GitHub](https://github.com/qyronsolutions)

## Enquiry form

`ENQUIRY_EMAIL` and `PRIVACY_EMAIL` are set to `qyron.solutionsai@gmail.com`. `FORM_ENDPOINT` is empty, so the form opens a pre-filled mailto draft to that address (subject and body included).

To use a form service later, set `FORM_ENDPOINT` in `assets/site.js` to a Formspree / Getform / Basin URL.

## Hosting

Intended target: GitHub Pages at `https://qyronsolutions.github.io/` from the public repo `qyronsolutions/qyronsolutions.github.io`.
