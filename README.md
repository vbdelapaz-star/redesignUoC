# Redesign a Unit of Competency — TVET Curriculum Innovation Studio

A clean, GitHub-Pages-deployable workshop web application designed for **TVET Curriculum Redesign** grounded in:
- **Design Thinking** (*Empathize, Define, Ideate, Prototype, Test*)
- **Backward Design** (*Learning Outcomes -> Assessment Alignment -> Activity Flow*)
- **TESDA Training Regulations (TR) & Trainers Methodology (TM) Level II**

## Package Contents
- `index.html`: Self-contained single-page application (HTML5, Tailwind CSS, Vanilla JS, PDF.js, html2pdf.js, SheetJS) with zero pre-populated program data.
- `README.md`: Architecture and GitHub Pages deployment guide.

## Key Capabilities
1. **Mandatory PDF Ingestion Entry Gate (`PDF.js`)**: Starts at the upload screen so facilitators or participants can ingest any One-Page Program Problem Statement PDF (or initialize a blank manual canvas).
2. **Complete CRUD Across All Panels**: Create, Read, Update, and Delete Problem Briefs, Learner Empathy Personas, Breakout Teams, Storyboard Cards, Learning Outcomes, Activity Steps, Assessment Mappings, Users, and System Admin vocabularies.
3. **AI Co-Evaluator + Mandatory Human QA Sign-Off**: Includes an offline deterministic TVET Rubric Engine plus optional Google Gemini API integration, strictly gated behind a 6-point Lead QA Assessor verification checklist and digital sign-off.
4. **Local Device Persistence**: Zero backend required—all data auto-saves to `localStorage` with JSON backup and restore.
5. **Multi-Format Blueprint Export**: View, print (`@media print` A4 formatting), or export the **Redesigned Unit of Competency Blueprint** to `.pdf`, `.doc`, and `.xlsx`.

## Deploying on GitHub Pages
1. Create a new GitHub repository and upload `index.html` and `README.md` to the root directory.
2. Navigate to **Settings -> Pages**.
3. Under **Build and deployment**, select **Deploy from a branch** -> `main` / `/(root)` and click **Save**.
4. Open your live `https://<username>.github.io/<repo-name>/` URL and upload your Program Problem Statement PDF to start the workshop.
