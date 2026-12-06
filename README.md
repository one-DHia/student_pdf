# StudentPDF

**StudentPDF** is a privacy-first Progressive Web App (PWA) for converting, organizing, editing, signing, protecting, and running OCR on PDF documents — **100% locally in the browser** with no account required and no file uploads to a backend server.

## Features

### Create PDFs
- Convert Word (`.docx`), Excel (`.xlsx`, `.csv`), PowerPoint (`.pptx`), images, HTML, and plain text into PDFs.
- Scan physical pages directly with your device's camera (`CameraScanner`) and compile them into a PDF.

### Export from PDFs
- Extract text to Word (`.docx`) or Markdown (`.md`).
- Export page-structured text to Excel (`.xlsx`).
- Export pages as PNG or JPEG images bundled in a ZIP archive.
- Convert PDFs to PowerPoint (`.pptx`) with one rendered slide per page.

### Organize & Edit Pages
- Merge multiple PDFs into a single document.
- Extract page ranges or split every page into a ZIP archive.
- Reorder, rotate, or delete pages visually with `PageGridEditor`.
- Add customizable page numbering.

### Sign, Protect & Optimize
- Draw and place handwritten signatures (`SignaturePad`) and text watermarks.
- Password-protect PDFs or unlock password-protected files.
- Compress PDFs by rasterizing pages to JPEG.
- Attempt recovery/reconstruction of damaged PDFs.
- Run multi-language OCR on images and PDF pages powered by Tesseract.js.

### User Experience
- Dark and light themes, `Cmd+K` / `Ctrl+K` quick tool search, multilingual UI (French, English, Arabic RTL support), responsive mobile dock, and installable PWA via service worker (`public/sw.js`).

## Tech Stack

- **Framework**: React 19 + Vite 5
- **PDF Processing**: `pdf-lib`, `pdfjs-dist`, `@pdfsmaller/pdf-encrypt`
- **OCR**: `tesseract.js`
- **Document Conversions**: `docx`, `mammoth`, `xlsx` (SheetJS)
- **Archives & Downloads**: `jszip`, `file-saver`
- **UI & Icons**: `lucide-react`, `canvas-confetti`

## Project Structure

```text
student_pdf/
├── index.html
├── public/
│   ├── manifest.json            # PWA manifest
│   └── sw.js                    # Service worker for caching
└── src/
    ├── App.jsx                  # Root layout, theme, i18n & keyboard shortcuts
    ├── components/
    │   ├── ToolGrid.jsx         # Tool catalog & category filters
    │   ├── ToolModal.jsx        # File input & tool execution flow
    │   ├── FileDropzone.jsx     # Drag-and-drop file picker
    │   ├── PageGridEditor.jsx   # Visual page reordering & rotation
    │   ├── ResultPreviewer.jsx  # Output preview & download
    │   ├── CameraScanner.jsx    # Device camera document scanner
    │   ├── SignaturePad.jsx     # Handwritten signature canvas
    │   └── PwaInstallPrompt.jsx # Native PWA install banner
    └── utils/
        ├── convertToPdf.js      # Office / image / text → PDF
        ├── convertFromPdf.js    # PDF → DOCX / MD / XLSX / PPTX / Images
        ├── pdfOperations.js     # Merge, split, compress, encrypt, OCR, repair
        ├── pdfHelper.js         # Rendering, thumbnails & size helpers
        └── translations.js      # Multilingual UI strings
```

## Getting Started

### Prerequisites

- Node.js 18+ and npm

### Installation & Development

```bash
git clone https://github.com/one-DHia/student_pdf.git
cd student_pdf
npm ci
npm run dev
```

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the production bundle into `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run `oxlint` (requires `oxlint` installed globally or via `npx`) |

## Privacy & Known Limitations

- **Client-side Processing**: All user documents are processed locally in the browser; no files are uploaded to an application server. External CDNs may be used on first load for fonts, the PDF.js worker, and Tesseract OCR language packs.
- **Compression & Unlocking**: Compression and unlocking rasterize pages as images, so text selection and hyperlinks are not preserved in those modes.
- **Office Conversions**: Document conversions reconstruct simplified text/table layouts and may not preserve complex formatting or embedded styles verbatim.

## Deployment

Configured for static deployment (e.g., Vercel or Netlify) using `npm run build` with `dist/` as the output directory.
