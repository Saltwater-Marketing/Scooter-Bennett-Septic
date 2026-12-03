# Scooter Bennett Septic website

Static site built with Eleventy, hosted on Netlify. Domain: scooterbennettseptic.com.

## Pages
Home (/), Services (/services/, one section per service), About (/about/), Service Areas (/service-areas/), Contact (/contact/), plus Thank You, Privacy and 404.

## Where to change things
- Phone, email, hours, FL DOH license number, Facebook, GA4 ID: `src/_data/site.json`
- Header and menu: `src/_includes/header.njk`
- Footer and mobile Call Now bar: `src/_includes/footer.njk` (also holds email, hours and FL DOH license number (set in site.json)). No street address is shown anywhere: this is a service area business.
- Page copy: `src/index.njk`, `src/services.njk`, `src/about.njk`, `src/service-areas.njk`, `src/contact.njk`
- Home page schema and FAQ schema: `src/_includes/schema-home.njk` (keep FAQ text matching the page)
- Images: `src/images/` (WebP)

## Estimate form
Sent through FormSubmit (formsubmit.co), not Netlify Forms, because Netlify form detection is not enabled on this site. Requests are emailed to the "email" address in `src/_data/site.json`. The very first submission sends a one-time "Activate form" email to that inbox; nothing is delivered until someone clicks it. Successful sends go to /thank-you/. Hidden settings (subject line, redirect, spam trap) are at the top of the form in `src/contact.njk`.

## Before launch
All placeholders are filled. No GA4 ID is set (leave "ga4" blank in site.json until there is one). Check site.url in site.json matches the live domain (www or not).

## Deploy
Push to main. Netlify builds with `npm run build` and publishes `_site`.

## Changing a photo
Images are cached by browsers for a year. When you replace a photo, give the new file a new name (e.g. add `-2026` or `-v2`) and update the page that uses it, or phones that already visited will keep showing the old one.
