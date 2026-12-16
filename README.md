# Basic HTML Website

A single-page, HTML-only website built as an adapted version of the [roadmap.sh Basic HTML Website project](https://roadmap.sh/projects/basic-html-website).

This project serves as **Part 1 of the Personal Portfolio Website project**, focusing on semantic HTML, content organization, accessibility, and document structure rather than visual design.

The original multi-page architecture has been intentionally replaced with a single-page architecture due to the limited amount of content.

CSS and JavaScript will not be added at this stage.

## Project Phases

| Phase | Project | Focus |
|---|---|---|
| Part 1 | Basic HTML Website | HTML structure and semantics |
| Part 2 | Personal Portfolio Website | CSS, styling, and responsive design |

Both phases will be developed within the same repository.

## Key Requirements

- Create a single HTML page containing the following sections:
  - Home
  - Projects
  - Articles
  - Contact
- Implement same-page navigation using anchor links and section IDs.
- Use appropriate semantic HTML elements.
- Add a meaningful page title and relevant SEO meta tags.
- Maintain a logical heading hierarchy.
- Structure the content to make future CSS styling straightforward.
- Create an accessible contact form with name, email, and message fields.
- Use only browser-default styling.

## Submission Checklist

- [x] The project contains an `index.html` file.
- [ ] All required content sections are included.
- [x] Navigation links correctly lead to their corresponding sections.
- [ ] The HTML uses a semantically correct document structure.
- [x] The document includes a meaningful title and relevant meta tags.
- [ ] The document follows a logical heading hierarchy.
- [ ] The contact form includes appropriate labels, input types, and validation attributes.
- [ ] The HTML passes markup validation.
- [ ] The structure is suitable for future responsive CSS styling.
- [x] No CSS or JavaScript is included.

## Project Structure

```text
basic-html-website/
├── assets/
│   ├── LICENSE.md
│   └── Virgil.woff2
├── index.html
└── README.md
```

## SEO and Accessibility

The website should include:

- Page title
- Meta description
- Viewport configuration
- Character encoding
- Document language
- Semantic landmarks
- Accessible form labels
- Alternative text for images, if applicable

## AI Usage and Transparency

This project follows a human-in-the-loop development workflow.

AI may assist with:

- Brainstorming and project planning
- Technical explanations
- Code reviews and bug detection
- Feedback and improvement suggestions
- Repository maintenance and Git operations

Independent implementation is preferred to reinforce
practical development skills.

AI-generated implementations require explicit developer
authorization and are disclosed using the `vibe` commit scope.

Example: `feat(vibe): add teacher reviews section`

The developer retains final authority over implementation,
architecture, and design decisions.

## Scope Limitations

The following features are outside the scope of Part 1:

- CSS styling
- Responsive layouts
- Animations
- JavaScript functionality
- Backend development
- Contact form submission processing

Visual design and responsive layouts will be implemented in Part 2.

## Personalization

Replace placeholder content with personal information, including:

- Name or website title
- Professional introduction
- Projects and descriptions
- Articles and summaries
- Education and experience
- Contact information

## Run Locally

Open `index.html` directly in a browser or serve the project folder using a local static server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/`.

## Project References

- [Part 1: Basic HTML Website](https://roadmap.sh/projects/basic-html-website)
- [Part 2: Personal Portfolio Website](https://roadmap.sh/projects/portfolio-website)