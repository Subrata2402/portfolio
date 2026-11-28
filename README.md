# Portfolio Website

Personal portfolio web application built with React and Vite to showcase projects, skills, certificates, resume, and contact information. Deployed on Firebase Hosting with automated CI/CD via GitHub Actions.

**Live Site:** https://subrata.clipboux.online

## Tech Stack

- **Frontend:** React 18, Vite 5, React Router DOM v6
- **Styling & Icons:** Bootstrap 5, custom CSS, React Icons
- **Hosting & CI/CD:** Firebase Hosting (`portfolio-das`), GitHub Actions

## Pages & Routes

| Route | Component | Description |
| --- | --- | --- |
| `/` | `src/portfolio/Home.jsx` | Landing page & introduction |
| `/about` | `src/portfolio/About.jsx` | Background and overview |
| `/skills` | `src/portfolio/Skills.jsx` | Technical skills |
| `/projects` | `src/portfolio/Projects.jsx` | Featured projects |
| `/certificates` | `src/pages/Certificates.jsx` | Certifications |
| `/resume` | `src/portfolio/Resume.jsx` | Resume view |
| `/contact` | `src/portfolio/Contact.jsx` | Contact details |

## Project Structure

```text
.
├── .github/
│   └── workflows/
│       └── firebase-hosting.yml   # GitHub Actions CI/CD workflow
├── public/                        # Static assets
├── src/
│   ├── pages/                     # Certificates, Navbar, Footer
│   ├── portfolio/                 # Home, About, Skills, Projects, Resume, Contact
│   ├── utils/
│   │   └── projects.js            # Project data
│   ├── App.jsx                    # Router configuration
│   ├── Layout.jsx                 # Shared page layout
│   └── main.jsx                   # Application entry point
├── .firebaserc                    # Firebase project alias (portfolio-das)
├── firebase.json                  # Firebase Hosting configuration (dist/ + SPA rewrite)
└── package.json
```

## Local Development

### Prerequisites

- Node.js (v20 or v22 recommended)
- npm

### Setup & Scripts

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production (outputs to dist/)
npm run build

# Preview production build locally
npm run preview

# Run ESLint
npm run lint
```

## Deployment & CI/CD

### Automated Deployment (GitHub Actions)

Configured in [`.github/workflows/firebase-hosting.yml`](.github/workflows/firebase-hosting.yml):

- **Live Deploy (`deploy_live`):** Runs on pushes to `main` or `master`, or when manually triggered via `workflow_dispatch`. Builds the app (`npm ci` && `npm run build`) and deploys to the `live` Firebase Hosting channel.
- **PR Preview (`deploy_preview`):** Runs on pull requests targeting `main` or `master` from this repository. Builds the app and deploys a temporary Firebase Hosting preview channel, posting the preview URL on the PR.

#### Required GitHub Secret

Add the following secret under **GitHub → Settings → Secrets and variables → Actions**:

- `FIREBASE_SERVICE_ACCOUNT_PORTFOLIO_DAS` — Firebase service account JSON for the `portfolio-das` project (generated from **Firebase Console → Project Settings → Service accounts** or via `npx firebase-tools init hosting:github`).

### Manual Deployment

```bash
npm run build
npx firebase-tools deploy --only hosting
```
