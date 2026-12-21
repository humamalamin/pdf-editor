# 📄 Next.js PDF Editor - Client-Side Only

![PDF Editor Preview](./public/cover.png)

A fast, lightweight, and fully client-side PDF editor built with **Next.js**, **Tailwind CSS**, and **pdf-lib**. 

This application allows anyone to securely open, view, annotate, and sign PDF documents natively in their web browsers. Because the application processes everything on the client side (in your browser's memory), **no files are ever uploaded or saved to external servers**, guaranteeing 100% data privacy and lightning-fast exports.

---

## ✨ Features

- 🔒 **Absolute Privacy (Client-Side Rendering)**: Documents never leave your device.
- 👁️ **Multi-Page Navigation**: Smoothly render and scroll through multi-page PDFs using *PDF.js*.
- 📝 **Multi-line Text Annotations**: Interact directly with the document layout. Press **Enter** to make paragraphs, stretch the textbox, and adjust font sizes dynamically *(from 8px to 72px)*!
- 🔍 **Select, Copy, and Search Text**: PDF text can be selected and copied, and Ctrl+F searches the whole document with highlighted results.
- ⬛ **True Redaction**: Redaction boxes (drawn by hand, or "Redact all" on search results) permanently remove the text, images, and form values underneath: pages with redactions are saved as images, and the old content is dropped from the file.
- 🖊️ **Freehand Pen**: Draw initials, notes, or marks by hand. Strokes are smoothed, can be moved, resized, and recolored, and are saved as vector paths.
- ✍️ **Image Signatures**: Easily upload and position PNG/JPG signatures directly onto specific documents.
- 🚀 **1-Click Export**: Bake elements precisely onto original PDF vectors and download instantly.
- 🖼️ **PDF to JPG/PNG**: Export selected pages as images at 72, 150, or 300 DPI (several pages download as a ZIP).
- 🔢 **Page Numbers**: Number pages in 6 positions with formats like "Page 1 of 10", a custom start number, page ranges (skip the cover), and a live preview. Rotated pages are handled.
- 🌐 **English and Bahasa Indonesia**: Every tool is available in both languages (Indonesian under `/id`, e.g. `/id/kompres-pdf`), with hreflang links and a language switcher.
- 📷 **JPG to PDF**: Combine JPG, PNG, WebP, GIF, or BMP images into one PDF, with reorder, rotate, page size, and margin options.

## 🛠️ Tech Stack

- **Framework**: [Next.js (App Router)](https://nextjs.org/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **PDF Core Generation**: [pdf-lib](https://pdf-lib.js.org/) (Constructing and saving binaries)
- **PDF Rendering**: [pdfjs-dist](https://github.com/mozilla/pdf.js) (Parsing and painting vectors to HTML Canvas)
- **Draggables**: [react-rnd](https://github.com/bokuweb/react-rnd) (Smooth bounding-box element manipulation)

## 💻 Getting Started

Follow these steps to run the application on your local machine:

### 1. Prerequisites
Ensure you have **Node.js** `>=26.12.1 <27` and **pnpm** `12.15.0` installed (run `corepack enable` to set up pnpm).

### 2. Installation
Clone the repository, navigate into the project directory, and install the dependencies:

```bash
git clone https://github.com/humamalamin/pdf-editor.git
cd pdf-editor
pnpm install
```

### 3. Run the Development Server
```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## 🤝 Usage Guide

1. **Upload a PDF:** Drop a PDF into the uploader area on the homepage.
2. **Navigate:** Use the blue pagination controls `( < Hal 1/5 > )` at the top to move between pages.
3. **Add Text:** Click the **Add Text** button. A draggable textbox will appear. Type your desired content, hover over the box to use the `A-` and `A+` buttons to resize, and drag the box to visually fit the document outline.
4. **Sign (Image):** Click **Sign (Image)** and select your digital signature from your local drive. This image will also become draggable and resizable.
5. **Download:** Click **Download** to merge all the annotations exactly where you placed them into a single PDF download. 

## 🙌 Contributing

Contributions are welcome! Please read the [Contributing Guide](CONTRIBUTING.md) before opening an issue or pull request.

## ☕ Support This Project

If this project is useful to you, you can support its development through Trakteer:

[![Support on Trakteer](https://img.shields.io/badge/Support%20on-Trakteer-red?style=for-the-badge)](https://trakteer.id/humamalamin)

Starring the repo ⭐, reporting bugs, and opening pull requests are just as appreciated!

## ⚖️ License
This project is open-source and available under the [MIT License](LICENSE). 
