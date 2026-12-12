# SVC LIVE EVENTS website

## Run
Install Node.js, then:

    npm install
    npm run dev      # local preview
    npm run build    # creates dist/ to upload to your host

## Add your details (src/data/site.js)
- WhatsApp number and email.
- Photos: copy into public/images/, then list them, for example
  hero: '/images/hero.jpg'
  services: { 'Engagement Photography': '/images/ring.jpg' }
  portfolio: { 'Royal Weddings': ['/images/r1.jpg', '/images/r2.jpg'] }
- Resize photos to about 2000px wide so pages load quickly.

## Contact form
Create a form at a service such as Formspree and paste its URL into formEndpoint.
Without it, the form opens WhatsApp with the details filled in.

## Testimonials
Replace the placeholders in src/components/Testimonials.jsx with real feedback.
