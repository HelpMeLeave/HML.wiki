## 👩‍💻 Baseline & Dependencies

- [x] Repo initialized
- [x] Next.js configured with App Router
- [x] Tailwind + PostCSS configured
- [x] Prettier + ESLint baseline
- [ ] Content structure plan (MDX routing?)
- [ ] Decide CMS or Markdown content approach

***

## 🎨 Design/UI

### Wireframe & Theme

- [ ] Wireframes (Figma or static MDX page)
- [ ] Define core color palette for both light and dark modes
  - [ ] Light
  - [ ] Dark
  - [ ] Primary
  - [ ] Secondary
  - [ ] Warning
  - [ ] Error
  - [ ] Success

### Layout

- [ ] Define core layout structure
  - [ ] Determine breakpoints for responsive design
- [ ] Create base layout components
  - [ ] `<Header/>`
  - [ ] `<Footer/>`
  - [ ] `<TopNav/>`
  - [ ] `<MobileNav/>`

### Core UI Components

#### Form

- [ ] Input
- [ ] Checkbox
- [ ] Radio
- [ ] Select
- [ ] Toggle

#### General

- [ ] Button
- [ ] Card
- [ ] Modal
- [ ] Tag
- [ ] Tooltip
- [ ] Section
  - [ ] Section Headings/Subheadings

***

## 📝 Documentation

- [ ] Determine accessibility standards (WCAG 2.1 AA baseline)
- [ ] Create accessibility audit parameters and rubric
- [ ] Establish content/design conventions

***

## 🧠 Known API/Server Logic

### Server

- [ ] Update User cookies on `<FavoriteBtn/>` click
- [ ] Update User cookies on `<BookmarkBtn/>` click

### API

- [ ] Base list of country names and 3-letter codes `{"name": "United States", "code": "USA"}`

***

## 🗺️ Feature Roadmap (High-Level)

- [ ] **User Intake Questionnaire**:
  - Collects identity, risk factors, and goals
  - Can be stored locally via cookies
- [ ] **Country Comparison Matrix**:
  - Compares immigration friendliness, rights, safety, healthcare, etc.
  - Use profile indexes from sources like 
- [ ] **Identity-Based Filters**
  - For LGBTQIA+, disabled, BIPOC, and other at-risk groups
- [ ] **Resource Library**
  - Vetted external links for legal aid, mutual aid, therapy, etc.
  - Prioritize official government resources from each country or reputable NGOs
- [ ] **Privacy-First Design**
  - Minimal data storage, no analytics, cookie opt-in, anonymized routing
- [ ] **Offline/Exportable Content**
  - Allow for "survival pack" download or bookmarkable route