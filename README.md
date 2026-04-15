# CV Generator

Generate beautiful, multi-language PDF resumes/CVs programmatically using React, TypeScript, and react-pdf.

## Features

**Multiple Resume Templates**
- Developer-focused resume (IT/Tech roles)
- General resume (non-IT roles)
- English and Finnish versions included

**Multi-Language Support**
- English
- Finnish
- Easy to add more languages

**Export to PDF**
- Generate multiple PDFs at once
- Professional styling
- Print-ready format

**Fast Setup**
- Simple JSON data format
- No database required
- CLI command to generate

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/LasperKaine/resume-builder.git
cd resume-builder
```

2. **Install dependencies**
```bash
npm install
```

3. **Update your resume data**

Replace the placeholder data in `src/data/` with your own information:
- `resume-en.json` - English developer resume
- `resume-fi.json` - Finnish developer resume
- `resume-general-en.json` - English general resume
- `resume-general-fi.json` - Finnish general resume

### Generate PDFs

Run the generator to create PDF files:

```bash
npm run generate-pdf
```

Your PDFs will be generated in the `dist/` folder:
- `resume-en.pdf`
- `resume-fi.pdf`
- `resume-general-en.pdf`
- `resume-general-fi.pdf`

## JSON Data Structure

Each resume file follows this structure:

```json
{
  "basics": {
    "name": "Your Name",
    "email": "your.email@example.com",
    "phone": "+1 (555) 123-4567",
    "location": "City, Country",
    "summary": "Short professional summary",
    "about": "Longer about section",
    "profiles": [
      {
        "url": "https://github.com/username",
        "label": "GitHub",
        "display": "github.com/username"
      }
    ]
  },
  "work": [
    {
      "name": "Company Name",
      "position": "Job Title",
      "startDate": "1.1.2023",
      "endDate": "Present",
      "summary": "What you did",
      "skills": ["Skill 1", "Skill 2"],
      "color": "#8e44ad"
    }
  ],
  "education": [
    {
      "institution": "School/University",
      "area": "Field of Study",
      "studyType": "Degree Type",
      "startDate": "2020",
      "endDate": "Present",
      "summary": "Description",
      "courses": ["Course 1", "Course 2"]
    }
  ],
  "skills": [
    {
      "name": "Skill Category",
      "keywords": ["Skill 1", "Skill 2", "Skill 3"]
    }
  ],
  "languages": [
    {
      "language": "English",
      "fluency": "Native"
    }
  ]
}
```

## Customization

### Modify Colors
Edit the `color` field in work experience items to change section colors.

### Change Styling
Modify `src/styles/styles.ts` to customize fonts, spacing, and layout.

### Add Languages
1. Create new JSON file in `src/data/resume-[lang].json`
2. Update `src/generate-pdf.ts` to include the new language
3. Add language translations to `src/CV.tsx` if needed

### Create Multiple CV Versions
You can create specialized versions for different job types:
- `resume-designer.json` - For design roles
- `resume-sales.json` - For sales roles
- etc.

Then add them to `generate-pdf.ts`:
```typescript
import resumeDataDesigner from './data/resume-designer.json';

const designerPath = path.join(distPath, 'resume-designer.pdf');
renderToFile(CVDocument({ data: { ...resumeDataDesigner, language: 'en' } }), designerPath)
  .then(() => console.log(`Designer resume generated`))
  .catch((error) => console.error('Error:', error));
```

## Project Structure

```
cv-generator/
├── src/
│   ├── components/
│   │   └── CV.tsx                 # Main CV component
│   ├── styles/
│   │   └── styles.ts              # PDF styling
│   ├── types/
│   │   └── resume.ts              # TypeScript types
│   ├── data/
│   │   ├── resume-en.json         # Example English resume
│   │   ├── resume-fi.json         # Example Finnish resume
│   │   ├── resume-general-en.json # Example general English
│   │   └── resume-general-fi.json # Example general Finnish
│   ├── generate-pdf.ts            # PDF generation script
│   └── CV.tsx
├── dist/                          # Generated PDFs (created after running generate-pdf)
├── package.json
├── tsconfig.json
└── README.md
```

## Development

### Available Scripts

```bash
# Generate PDFs
npm run generate-pdf

# Run TypeScript compiler
npm run build
```

## Technologies Used

- **React** - UI component library
- **TypeScript** - Type-safe JavaScript
- **react-pdf** - PDF generation
- **Node.js** - Runtime environment

## Tips

### Date Format
Use `DD.MM.YYYY` format or `Present` for current positions:
- `"1.1.2023"` - January 1, 2023
- `"Present"` - Current job

### Professional Summaries
- Keep summaries 2-3 sentences
- Focus on achievements and impact
- Use action verbs

### Skills Section
- Group related skills together
- Include 3-8 keywords per category
- Tailor to job descriptions you're applying for

## Troubleshooting

### PDFs not generating?
```bash
# Clear dist folder and try again
rm -rf dist/
npm run generate-pdf
```

### TypeScript errors?
```bash
# Reinstall dependencies
rm -rf node_modules
npm install
npm run generate-pdf
```

## License

MIT License - feel free to use this for personal and commercial projects

## Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest features
- Submit pull requests

## Support

If you find this helpful, please consider:
- Starring the repository
- Sharing it with others
- Leaving feedback

---

**Happy resume building!**