<div align="center">

<img src="goblin-project-logo.png" alt="Fallzy Company Limited original logo" width="240" />

# Fallzy Company Limited

**Building sustainable businesses for Africa’s future**

A multilingual corporate website and public information experience for Fallzy Company Limited.

<img src="goblin-studio.webp" alt="Goblin Studio" width="38" />

**Built by Goblin Studio** · From idea to production

</div>

---

## Overview

The Fallzy website presents the company’s business sectors, leadership, strategic priorities, project portfolio and public contact routes within a single responsive web experience. It also includes an optional AI-assisted information panel, backed by a server-side request handler.

The company’s original green-and-gold visual identity is retained in this repository.

## Website experience

| Area | Source content |
| --- | --- |
| Corporate introduction | Homepage, company overview, values and differentiators |
| Business areas | Business sector descriptions and exploration |
| People and partnerships | Leadership, strategic alliances and opportunities |
| Projects | Project and capabilities presentation |
| Sustainability | Sustainability information and initiatives |
| Careers and profile | Careers sections and corporate profile presentation |
| Contact | Public contact and enquiry interface |
| Language and discovery | English/Swahili interface behavior, search and navigation |
| AI information panel | Optional server-routed company information assistant |

The repository describes corporate information; published business claims, leadership details, media rights and current contact information must be confirmed by the company before publication.

## Technology

- **Frontend:** HTML, CSS and JavaScript in a single-page application
- **AI endpoint:** Node.js serverless handler
- **External provider:** Gemini, configured server-side when enabled
- **Application structure:** static site with a separate API function

## Repository layout

```text
public/
  index.html        Main responsive website and embedded brand assets
api/
  fallzy-ai.js      Optional company information API handler
docs/
  brand/            Original project logo and Goblin Studio credit
```

## Development

### Static website

No dependency installation is required for a static preview. From the repository root:

```sh
python3 -m http.server 8080 --directory public
```

Open `http://localhost:8080` to review public site sections, responsive layout and language behavior. The optional AI panel requires the API runtime and is not available from Python's static server.

### Optional AI functionality

The API handler expects requests through the application's `/api/fallzy-ai` endpoint. When deploying to a compatible serverless platform, configure these settings in the platform's private environment:

| Setting | Purpose |
| --- | --- |
| `GEMINI_API_KEY` | Server-side provider credential |
| `GEMINI_MODEL` | Optional eligible model override |

Do not expose credentials to browser code or commit them to Git. Confirm provider access, usage limits and costs before enabling paid requests. Avoid using real customer details while testing.

## Quality and deployment

Before release:

- Verify layout and navigation on mobile and desktop.
- Validate both English and Swahili copy against approved company information.
- Confirm that any displayed project photography, profile files and contact links are accurate and authorized.
- Test the optional AI endpoint only in an approved environment.
- Preserve company branding and confirm the intended domain and hosting configuration.

## Project status

The archived source contains the public website and optional AI handler; no live deployment, company claims or provider access are verified by the repository review alone.

---

<div align="center">

<img src="goblin-studio.webp" alt="Goblin Studio logo" width="52" />

**GOBLIN STUDIO** · From idea to production

Corporate websites · Responsive design · Digital experiences

</div>
