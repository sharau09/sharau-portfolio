# SHARAU — AI / ML Engineer Portfolio

A responsive personal portfolio built with React and Vite to present Sharau Jagtap's AI/ML engineering interests, selected projects, technical skills, education, experience and contact details. The visual direction combines a refined editorial layout with a modern technology-focused identity.

## Portfolio sections
- Profile and professional introduction.
- AI/ML focus areas: machine learning, generative AI and intelligent automation.
- Selected project case studies.
- Technical skills and tools.
- Education, experience and certifications.
- Contact form with optional Firebase / Cloud Firestore delivery.

## Technology
- React 18 and Vite
- Tailwind CSS
- Lucide React icons
- Firebase and Cloud Firestore (optional)
- Netlify deployment configuration

## Local development
```bash
git clone https://github.com/sharau09/sharau-portfolio.git
cd sharau-portfolio
npm install
npm run dev
```
Open the local URL printed by Vite (normally http://localhost:5173).

Build for production:
```bash
npm run build
npm run preview
```

## Contact form configuration
The contact form writes to Firestore only when the Firebase environment variables are configured and the Firestore rules have been published. Copy `.env.example` to `.env` and fill in the `VITE_FIREBASE_*` values from your Firebase project. Do not commit private credentials.

Without Firebase configuration, the browser-only fallback stores a local copy for the visitor; it does **not** deliver the message to Sharau. The interface should direct visitors to the published email link in that case. Test a real Firestore submission before relying on the form as a public contact channel.

## Deploy to Netlify
The repository includes `netlify.toml` and SPA routing configuration. Connect the GitHub repository to Netlify, use `npm run build` as the build command and `dist` as the publish directory. Add Firebase environment variables in Netlify only if Firestore contact delivery is enabled.

## Content accuracy
Keep project descriptions, experience, education, certifications and metrics aligned with verifiable work. Do not publish fabricated performance figures, unverified credentials or claims of production deployment. Replace any placeholder contact links with the intended public links before sharing the portfolio.

## Author
**Sharau Jagtap** · [GitHub](https://github.com/sharau09)
