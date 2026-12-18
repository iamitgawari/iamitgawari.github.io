# Amit Gawari — Portfolio

Personal portfolio site of **Amit Gawari**, Senior Software Engineer in Test (SDET) & Team Lead, Pune, India.

Live at **https://iamitgawari.github.io**

## About

A single-page static site (plain HTML + CSS, no build step) covering:

- Professional summary and highlights
- Technical skills: AI agent & LLM quality, AI platforms (Strands, Amazon Bedrock, AgentCore), test automation, performance, quality engineering practice, CI/CD and leadership
- Experience: Mastercard, Talentica Software, Emtec Technologies
- Education, certifications and languages
- Contact links and a downloadable résumé (`resume/Amit_Gawari_SDET_Resume.pdf`)

## Run locally

Open `index.html` in any browser.

## Résumé PDF

The PDF is generated from `resume/resume.html`. When you change content in `index.html`, make the same change in `resume/resume.html`, then rebuild the PDF with headless Chrome:

```sh
"/c/Program Files/Google/Chrome/Application/chrome.exe" --headless=new --no-pdf-header-footer \
  --print-to-pdf="C:/Users/Admin/iamitgawari.github.io/resume/Amit_Gawari_SDET_Resume.pdf" \
  "file:///C:/Users/Admin/iamitgawari.github.io/resume/resume.html"
```

## Deploy

Hosted with GitHub Pages from the `main` branch (root folder). Any push to `main` updates the live site within a minute or two.

## Contact

- Email: iamit.gawari@gmail.com
- LinkedIn: [linkedin.com/in/amitgawari](https://linkedin.com/in/amitgawari)
- GitHub: [github.com/iamitgawari](https://github.com/iamitgawari)
