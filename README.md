# Personal Portfolio Website

> **Content note:** Most of the portfolio content in `index.html` is adapted from the roadmap.sh project template and is included for demonstration. The information presented may not be accurate or representative of the developer.

A single-page personal portfolio website developed through two consecutive
[roadmap.sh](https://roadmap.sh/) frontend projects.

The project focuses on progressive development, beginning with semantic HTML
and document structure before introducing CSS, visual design, and responsive
layouts.

The original multi-page architecture has been intentionally replaced with
a single-page architecture due to the limited amount of content.

Both phases are developed within the same repository to preserve development
history and demonstrate the progression from an HTML-only website to a
responsive personal portfolio.

## Project Phases

| Phase | Project | Focus | Status |
|---|---|---|---|
| Part 1 | Basic HTML Website | HTML structure and semantics | Completed |
| Part 2 | Personal Portfolio Website | CSS, styling, and responsive design | In Progress |

- **Part 1 completion date:** December 18, 2026.
- **Part 2 completion date:** Pending.

## Technologies

| Technology | Purpose | Status |
|---|---|---|
| HTML5 | Document structure and content | Implemented |
| CSS3 | Visual design and responsive layouts | Planned |
| Git | Version control | In Use |
| GitHub | Repository hosting and pull requests | In Use |

## Part 1: Basic HTML Website

### Objective

Establish a complete and semantically structured HTML document without
introducing CSS, JavaScript, or backend functionality.

The completed HTML implementation serves as the foundation for Part 2.

### Requirements

- Create a single HTML page containing the following sections:
  - Home
  - Projects
  - Articles
  - Contact
- Implement same-page navigation using anchor links and section IDs.
- Use appropriate semantic HTML elements.
- Add a meaningful page title and relevant SEO meta tags.
- Maintain a logical heading hierarchy.
- Structure content for future CSS styling.
- Create an accessible contact form with name, email, and message fields.
- Use only browser-default styling during Part 1.

### Part 1 Submission Checklist

This checklist records the requirements satisfied at the completion of
Part 1. It represents the completed HTML-only milestone rather than the
requirements of the current development phase.

- [x] The project contains an `index.html` file.
- [x] All required content sections are included.
- [x] Navigation links correctly lead to their corresponding sections.
- [x] The HTML uses a semantically correct document structure.
- [x] The document includes a meaningful title and relevant meta tags.
- [x] The document follows a logical heading hierarchy.
- [x] The contact form includes appropriate labels, input types, and validation attributes.
- [x] The HTML passes markup validation.
- [x] The structure is suitable for future responsive CSS styling.
- [x] No CSS or JavaScript was included during Part 1.

## Part 2: Personal Portfolio Website

### Objective

Transform the completed HTML-only website into a visually organized,
accessible, and responsive personal portfolio using CSS.

Part 2 extends the existing HTML implementation rather than rebuilding
the website from scratch.

### Requirements

- Create and integrate an external CSS stylesheet.
- Preserve the existing single-page architecture.
- Maintain semantic HTML structure.
- Implement a consistent visual design.
- Establish suitable typography and color schemes.
- Integrate the Virgil custom font where appropriate.
- Organize content using CSS layout techniques.
- Implement responsive layouts for different screen sizes.
- Style navigation links and interactive elements.
- Style the contact form.
- Maintain accessibility throughout the styling process.
- Avoid JavaScript and backend functionality during this phase.

### Part 2 Submission Checklist

- [x] An external CSS stylesheet is included.
- [x] The stylesheet is correctly linked to the HTML document.
- [x] A consistent color scheme is implemented.
- [x] Typography is consistent and readable.
- [x] The Virgil custom font is correctly integrated.
- [ ] The header and navigation are styled.
- [ ] The Home section is styled.
- [ ] The Projects section is styled.
- [ ] The Experience and Education sections are styled.
- [ ] The Articles section is styled.
- [ ] The Contact section and form are styled.
- [ ] The Footer is styled.
- [ ] Appropriate CSS layout techniques are implemented.
- [ ] The website supports mobile screen sizes.
- [ ] The website supports tablet screen sizes.
- [ ] The website supports desktop screen sizes.
- [ ] Interactive elements have appropriate visual states.
- [x] Navigation functionality remains intact.
- [ ] Contact form validation remains functional.
- [x] Semantic HTML structure is preserved.
- [ ] Accessibility is verified.
- [ ] HTML passes markup validation.
- [ ] CSS passes stylesheet validation.
- [x] No JavaScript or backend functionality is introduced.
- [ ] The completed website is reviewed against the project requirements.

## Project Structure

Current repository structure at the beginning of Part 2:

```text
Roadmap-Portfolio/
├── assets/
│   ├── LICENSE.md
│   └── Virgil.woff2
├── index.html
├── .gitignore
└── README.md
```

The repository structure may be expanded during Part 2 as new
stylesheets and assets are introduced.

## SEO and Accessibility

SEO and accessibility requirements apply throughout both development phases.

The website should maintain:

- A meaningful page title.
- A relevant meta description.
- Viewport configuration.
- Character encoding.
- Document language.
- Semantic landmarks.
- Logical heading hierarchy.
- Accessible form labels.
- Keyboard-accessible interactive elements.
- Alternative text for images, if applicable.

Part 2 additionally focuses on:

- Readable typography.
- Appropriate color contrast.
- Visible keyboard focus states.
- Responsive content presentation.
- Accessible visual organization.

## AI Usage and Transparency

This project follows a competence-based, human-in-the-loop
development workflow.

AI may assist with:

- Brainstorming and project planning.
- Technical explanations.
- Code reviews and bug detection.
- Feedback and improvement suggestions.
- Quality assurance.
- Checklist verification.
- Repository maintenance and Git operations.

Independent implementation is preferred when acquiring
new technical competencies.

AI-generated implementations require explicit developer
authorization and are categorized into two modes.

### Competence-Based Automation

The `/automate` mode allows AI to implement concepts
for which the developer has demonstrated and approved
competence through previous independent implementations.

- Competencies are documented in a central competence registry.
- Automation is restricted to approved competencies.
- Unverified concepts remain for manual implementation.
- AI-generated code includes disclosure comments referencing
  the relevant competency identifiers.
- Automated implementations use the `automate` commit scope.

Examples:

- `feat(automate): establish global CSS styling`
- `fix(automate): correct flexbox alignment`
- `refactor(automate): consolidate theme variables`

### Vibe Coding

The `/vibe` mode allows explicitly authorized AI-generated
implementations beyond the developer's verified competencies.

- Implementations include source-level AI disclosures.
- Vibe-coded implementations do not automatically establish
  developer competence.
- Implementations use the `vibe` commit scope.

Examples:

- `feat(vibe): add teacher reviews section`
- `fix(vibe): resolve navigation issue`
- `refactor(vibe): restructure layout components`

AI-assisted planning, code reviews, documentation, and Git
operations do not constitute AI-generated implementation.

The developer retains final authority over competency
approval, implementation, architecture, and design decisions.

## Version Control

The project uses Git and GitHub to document development
progress through focused commits, feature branches,
and pull requests.

Commit messages generally follow the Conventional
Commits format.

| Type | Purpose |
|---|---|
| `feat:` | New features |
| `fix:` | Bug fixes |
| `refactor:` | Code restructuring |
| `docs:` | Documentation changes |
| `chore:` | Repository maintenance |
| `style:` | Code formatting changes |
| `test:` | Testing changes |

### AI Implementation Scopes

| Scope | Purpose |
|---|---|
| `automate` | AI implementation within approved competencies |
| `vibe` | AI implementation beyond verified competencies |

Manual and competence-based automated implementations
may coexist within the same development branch.

Separate branches are created according to development
requirements, not solely because AI automation is used.

Source-level disclosure comments and commit scopes
maintain transparency regarding AI contributions.

Development history is preserved across both project phases.

## Scope Limitations

| Feature | Part 1 | Part 2 |
|---|---|---|
| Semantic HTML | Included | Maintained |
| SEO metadata | Included | Maintained |
| Contact form structure | Included | Maintained |
| Native form validation | Included | Maintained |
| CSS styling | Excluded | Included |
| Responsive layouts | Excluded | Included |
| Custom fonts | Prepared | Included |
| CSS animations | Excluded | Optional |
| JavaScript functionality | Excluded | Excluded |
| Backend development | Excluded | Excluded |
| Contact form submission processing | Excluded | Excluded |

Features outside the current development scope may be considered
in future projects.

## Personalization

The project may contain demonstration content adapted from the
roadmap.sh reference template.

Personalization may include:

- Name or website title.
- Professional introduction.
- Projects and descriptions.
- Articles and summaries.
- Education and experience.
- Contact information.
- Social and professional profile links.
- Personal visual design preferences.

Demonstration content should not be interpreted as verified
professional experience, qualifications, or testimonials.

## Run Locally

Open `index.html` directly in a web browser or serve the project
directory using a local static server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/`.

## Project References

- [Part 1: Basic HTML Website](https://roadmap.sh/projects/basic-html-website)
- [Part 2: Personal Portfolio Website](https://roadmap.sh/projects/portfolio-website)