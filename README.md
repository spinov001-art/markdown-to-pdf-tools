# Markdown to PDF Tools 📄

> Curated list of tools to convert Markdown to beautiful PDFs

## Tools Comparison

| Tool | Language | Stars | PDF Quality | Tables | Code Highlighting | Custom CSS |
|------|----------|-------|-------------|--------|-------------------|------------|
| [Pandoc](https://pandoc.org/) | Haskell | 35K+ | ⭐⭐⭐⭐⭐ | ✅ | ✅ | ✅ |
| [md-to-pdf](https://github.com/simonhaenisch/md-to-pdf) | Node.js | 1K+ | ⭐⭐⭐⭐ | ✅ | ✅ | ✅ |
| [Weasyprint](https://weasyprint.org/) | Python | 7K+ | ⭐⭐⭐⭐⭐ | ✅ | ✅ | ✅ |
| [Prince](https://www.princexml.com/) | C++ | N/A | ⭐⭐⭐⭐⭐ | ✅ | ✅ | ✅ |
| [Marp](https://marp.app/) | Node.js | 7K+ | ⭐⭐⭐⭐ | ✅ | ✅ | ✅ |
| [Puppeteer](https://pptr.dev/) | Node.js | 90K+ | ⭐⭐⭐⭐ | ✅ | ✅ | ✅ |

## Quick Start

### Pandoc (Most Versatile)
```bash
# Install
brew install pandoc   # macOS
apt install pandoc    # Ubuntu

# Convert
pandoc input.md -o output.pdf
pandoc input.md -o output.pdf --pdf-engine=xelatex  # Better fonts
pandoc input.md -o output.pdf --css=style.css        # Custom styling
```

### md-to-pdf (Simplest)
```bash
npm install -g md-to-pdf
md-to-pdf input.md  # Creates input.pdf
```

### WeasyPrint (Best for Reports)
```bash
pip install weasyprint markdown
python3 -c "
import markdown, weasyprint
html = markdown.markdown(open('input.md').read(), extensions=['tables'])
weasyprint.HTML(string=f'<html><body>{html}</body></html>').write_pdf('output.pdf')
"
```

### Marp (Best for Presentations)
```bash
npm install -g @marp-team/marp-cli
marp input.md --pdf  # Slide-style PDF
```

## Use Cases

- **Technical documentation** → Pandoc + LaTeX
- **Business reports** → WeasyPrint + custom CSS
- **Slide decks** → Marp
- **Invoices** → md-to-pdf + template
- **Books/eBooks** → Pandoc + EPUB/PDF

## Related Resources

- [Email Markdown Templates](https://github.com/spinov001-art/email-markdown-templates) — Markdown email templates
- [Awesome Web Scraping](https://github.com/spinov001-art/awesome-web-scraping) — 100+ scraping tools
- [Awesome Free APIs](https://github.com/spinov001-art/awesome-free-apis) — 200+ free APIs

## License

MIT
