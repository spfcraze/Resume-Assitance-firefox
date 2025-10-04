# Resume Assistant for Firefox

> A privacy-focused Firefox extension that streamlines job applications with smart autofill, resume management, and optional AI features.

[![Firefox Add-on](https://img.shields.io/badge/Firefox-Add--on-orange?logo=firefox)](https://addons.mozilla.org/firefox/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Privacy First](https://img.shields.io/badge/Privacy-First-green)](PRIVACY_POLICY.md)

---

## 🚀 Features

### 📄 Resume Management
- **Store unlimited resumes** locally in your browser
- **Upload PDF, DOCX, or TXT files** with automatic parsing
- **Quick preview and switching** between multiple resumes
- **Export resume data** for autofill usage

### ✨ Smart Autofill
- **Automatic form detection** on job application websites
- **Intelligent field mapping** (name, email, phone, experience, etc.)
- **One-click autofill** - no more repetitive typing
- **Visual field highlighting** to preview what will be filled
- **Works on most major job boards** (LinkedIn, Indeed, company sites)

### 📊 Application Tracking
- **Track all job applications** in one organized dashboard
- **Status management**: Applied, Interview, Offer, Rejected
- **Notes and next steps** for each application
- **Search and filter** your applications
- **Never lose track** of where you've applied

### 🤖 Optional AI Features
- **Generate tailored cover letters** from job descriptions
- **AI-powered resume reviews** with improvement suggestions
- **Match score analysis** to optimize your resume
- **Requires explicit consent** and your own OpenRouter API key
- **Completely optional** - extension works fully without AI

---

## 🔒 Privacy First

**Your data stays yours:**
- ✅ All data stored **locally in your browser**
- ✅ **No external servers** or cloud storage
- ✅ **No tracking, analytics, or telemetry**
- ✅ **Works completely offline** (except optional AI features)
- ✅ **Open source** and transparent

**AI Features (Optional):**
- Only activated if you **explicitly consent**
- Requires **your own OpenRouter API key** (you control costs)
- Resume content sent only when **YOU use AI features**
- Can be **disabled anytime** in settings

📖 [Read Full Privacy Policy](PRIVACY_POLICY.md)

---

## 📥 Installation

### From Mozilla Add-ons (Recommended)
1. Visit [Resume Assistant on Firefox Add-ons](https://addons.mozilla.org/firefox/) *(coming soon)*
2. Click **"Add to Firefox"**
3. Grant requested permissions
4. Start using!

### From Source (Development)
1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/resume-assistant-firefox-extension.git
   cd resume-assistant-firefox-extension
   ```

2. Open Firefox and navigate to `about:debugging#/runtime/this-firefox`

3. Click **"Load Temporary Add-on"**

4. Select the `manifest.json` file from the cloned directory

5. Extension is now loaded for this session

---

## 📖 How to Use

### 1️⃣ Upload Your Resume

1. Click the Resume Assistant icon in your toolbar
2. Go to the **"Resumes"** tab
3. Click **"Add Resume"**
4. Upload a PDF, DOCX, or TXT file
5. Your resume is parsed and stored locally

### 2️⃣ Auto-Fill Job Applications

1. Visit any job application website
2. Click the Resume Assistant icon
3. Go to the **"Autofill"** tab
4. Click **"Scan for Forms"**
5. Review detected fields
6. Click **"Fill Form"** to auto-populate

### 3️⃣ Track Your Applications

1. Click the Resume Assistant icon
2. Go to the **"Applications"** tab
3. Click **"Add Application"**
4. Enter job details
5. Update status as you progress

### 4️⃣ Use AI Features (Optional)

1. Get a free API key from [OpenRouter](https://openrouter.ai)
2. Click the Resume Assistant icon → **Settings**
3. Enter your OpenRouter API key
4. Use **"Generate Cover Letter"** or **"Review Resume"**

---

## 🐛 Report Issues & Suggestions

We'd love to hear from you! Here's how to get involved:

### 🐞 Found a Bug?

**[📝 Report a Bug Here](https://github.com/yourusername/resume-assistant-firefox-extension/issues/new)**

Please include:
- **Firefox version** (Help → About Firefox)
- **Extension version** (about:addons → Resume Assistant)
- **Steps to reproduce** the issue
- **Expected behavior** vs. **actual behavior**
- **Screenshots** if applicable
- **Console errors** if any (Browser Console: Ctrl+Shift+J)

**Example:**
```
**Bug:** Autofill not detecting email field on LinkedIn

**Firefox Version:** 118.0
**Extension Version:** 1.0.0

**Steps to Reproduce:**
1. Go to LinkedIn job application
2. Click "Scan for Forms"
3. Email field not detected

**Expected:** Email field should be detected
**Actual:** Email field shows as "unknown"

**Screenshot:** [attached]
```

### 💡 Have a Suggestion?

**[💭 Request a Feature Here](https://github.com/yourusername/resume-assistant-firefox-extension/issues/new)**

Tell us:
- **What feature** you'd like to see
- **Why it would be useful** for you and others
- **How you imagine it working**
- **Any examples** from other tools

**Example:**
```
**Feature Request:** Add dark mode

**Description:**
Add a dark theme for the extension popup to reduce eye strain during late-night job hunting.

**Why It's Useful:**
Many users apply to jobs in the evening and a dark mode would be easier on the eyes.

**How It Could Work:**
- Auto-detect system theme preference
- Or add toggle in Settings tab

**Examples:**
Similar to how Firefox Developer Tools has dark mode
```

### 💬 General Questions or Discussions?

**[💭 Start a Discussion](https://github.com/yourusername/resume-assistant-firefox-extension/discussions)**

Great for:
- Usage questions ("How do I...?")
- Best practices ("What's the best way to...?")
- Sharing success stories ("This extension helped me land a job!")
- Connecting with other users

### 📧 Private Contact

For security concerns or private matters:
- **Email:** entri3@aol.com
- Include "Resume Assistant" in subject line
- Response within 7 business days

---

## 🤝 Contributing

We welcome contributions! Here's how you can help:

### Ways to Contribute

1. **🐛 Report bugs** - Help us identify and fix issues
2. **💡 Suggest features** - Share your ideas for improvements
3. **📖 Improve documentation** - Fix typos, clarify instructions
4. **💻 Submit code** - Fix bugs or add features
5. **🧪 Test** - Try new features and report feedback
6. **📣 Spread the word** - Share with job-seeking friends!

### Development Setup

1. **Fork this repository** on GitHub

2. **Clone your fork:**
   ```bash
   git clone https://github.com/YOUR-USERNAME/resume-assistant-firefox-extension.git
   cd resume-assistant-firefox-extension
   ```

3. **Create a branch:**
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/bug-description
   ```

4. **Make your changes:**
   - All code is plain JavaScript (no build process!)
   - Test in Firefox: `about:debugging#/runtime/this-firefox`
   - Load Temporary Add-on → select `manifest.json`

5. **Test thoroughly:**
   - Upload resumes (PDF, DOCX, TXT)
   - Test autofill on various job sites
   - Check application tracking
   - Verify privacy (no unexpected network requests in DevTools)

6. **Commit and push:**
   ```bash
   git add .
   git commit -m "Brief description of your changes"
   git push origin feature/your-feature-name
   ```

7. **Create a Pull Request** on GitHub

### Coding Guidelines

- ✅ **Plain JavaScript** - No TypeScript, no Babel, no build tools
- ✅ **ES6+ syntax** - Use modern JavaScript features
- ✅ **Security first** - Use `textContent`/`createElement`, not `innerHTML`
- ✅ **Privacy focused** - No external requests without explicit user consent
- ✅ **Comment your code** - Help others understand your logic
- ✅ **Test on Firefox 79+** - Ensure compatibility
- ✅ **Follow existing style** - Match the codebase conventions

### Pull Request Process

1. Update documentation if you change functionality
2. Add comments explaining complex logic
3. Test on multiple job application sites if touching autofill
4. Reference any related issues (e.g., "Fixes #123")
5. Wait for review - we'll provide feedback or merge

---

## 🛠️ Tech Stack

**Languages:**
- JavaScript (ES6+)
- HTML5
- CSS3

**APIs:**
- Firefox WebExtension API
- browser.storage.local
- browser.tabs
- browser.browserAction

**Third-Party Libraries:**
- [PDF.js](https://mozilla.github.io/pdf.js/) (Mozilla) - PDF parsing
- [JSZip](https://stuk.github.io/jszip/) - DOCX parsing

**Build:**
- No build process! Plain source code runs directly
- Build script only creates zip for distribution

---

## 📂 Project Structure

```
resume-assistant-firefox-extension/
├── manifest.json              # Extension manifest
├── background.js              # Background script
├── consent.html/js           # Privacy consent dialog
├── upload.html/js            # Resume upload page
│
├── popup/                    # Extension popup UI
│   ├── popup.html
│   ├── popup.js
│   └── popup.css
│
├── content/                  # Content scripts
│   └── content.js
│
├── js/                       # JavaScript modules
│   ├── storage.js            # Storage utilities
│   ├── openrouter.js         # AI integration
│   ├── autofill-storage.js   # Autofill data
│   ├── tracker-storage.js    # Application tracking
│   ├── job-parser.js         # Job description parsing
│   ├── notifications.js      # Toast notifications
│   ├── file-parser.js        # Resume file parsing
│   └── ai-parser.js          # AI response parsing
│
├── lib/                      # Third-party libraries
│   ├── pdfjs.min.js
│   ├── pdfjs.worker.min.js
│   └── jszip.min.js
│
├── icons/                    # Extension icons
│   ├── icon-48.png
│   └── icon-96.png
│
└── Documentation
    ├── PRIVACY_POLICY.md
    ├── FIREFOX_REVIEW.md
    ├── THIRD_PARTY_LIBRARIES.md
    └── SOURCE_CODE_README.md
```

---

## 🔐 Security

### Reporting Security Issues

**DO NOT** open a public issue for security vulnerabilities.

Instead:
- **Email:** entri3@aol.com with subject "SECURITY: Resume Assistant"
- Include detailed description and steps to reproduce
- We'll respond within 48 hours
- We'll credit you in the fix (if desired)

### Security Features

- ✅ All custom code uses safe DOM methods (no `innerHTML`)
- ✅ Content Security Policy enforced
- ✅ Minimal permissions requested
- ✅ No remote code execution
- ✅ HTTPS-only external connections (AI features only)
- ✅ User consent required for any data transmission

---

## 📜 License

This project is licensed under the **MIT License**.

**TL;DR:** You can use, modify, and distribute this code freely, even commercially, as long as you include the original license.

See [LICENSE](LICENSE) file for full details.

---

## 🙏 Acknowledgments

**Built with:**
- [PDF.js](https://mozilla.github.io/pdf.js/) by Mozilla Foundation
- [JSZip](https://stuk.github.io/jszip/) by Stuart Knightley

**Inspired by:**
- Job seekers tired of repetitive form filling
- Privacy-conscious users who want control over their data

**Special thanks to:**
- Mozilla Add-on reviewers
- Early testers and contributors
- Everyone who reports bugs and suggests features
- You, for using Resume Assistant!

---

## 🗺️ Roadmap

**Current Version: 1.0.0**

### Planned Features

- [ ] **Browser sync** - Sync data across devices (optional, encrypted)
- [ ] **Chrome/Edge support** - Cross-browser compatibility
- [ ] **Dark mode** - Easy on the eyes for night job hunting
- [ ] **Import/Export** - Backup and restore your data
- [ ] **Custom field mapping** - Train the autofill for specific sites
- [ ] **Application reminders** - Get notified about follow-ups
- [ ] **Resume templates** - Create new resumes from scratch
- [ ] **More AI providers** - Support for other AI services
- [ ] **Mobile optimization** - Better Firefox for Android experience
- [ ] **Multi-language support** - Internationalization

**Have another idea?** [Suggest a feature!](https://github.com/yourusername/resume-assistant-firefox-extension/issues/new)

---

## ❓ FAQ

**Q: Is this really free?**
A: Yes! 100% free with no hidden costs. Optional AI features use YOUR API key (you control costs).

**Q: Is my data safe?**
A: All data stored locally in your browser. No external servers, no tracking. [Read Privacy Policy](PRIVACY_POLICY.md)

**Q: Does it work on mobile?**
A: Yes! Works on Firefox for Android (79+).

**Q: Can I use it without AI features?**
A: Absolutely! AI is completely optional. The extension works great for autofill and tracking without AI.

**Q: Which job sites does it work on?**
A: Most sites with standard HTML forms (LinkedIn, Indeed, company career pages, etc.). Some sites with complex JavaScript frameworks may require manual filling.

**Q: How do I get an OpenRouter API key?**
A: Visit [openrouter.ai](https://openrouter.ai), sign up, and generate a free API key. You only pay for what you use (many free models available).

**Q: Can I contribute?**
A: Yes! See [Contributing](#-contributing) section above.

**Q: How do I export my data?**
A: Currently manual export from browser storage. Automated export feature coming soon!

**Q: Is my API key safe?**
A: Your API key is stored locally in your browser using Firefox's secure storage API. It's never transmitted except to OpenRouter when you use AI features.

---

## 💖 Support the Project

**This extension is free and always will be!**

If Resume Assistant helped you land a job, consider:

- ⭐ **Star this repository** to show support
- 🐦 **Share on social media** to help other job seekers
- 🐛 **Report bugs** to make it better for everyone
- 💡 **Suggest features** for future versions
- 📝 **Write a review** on Firefox Add-ons (when available)
- 💝 **[Buy me a coffee](https://www.paypal.com/paypalme/entri3)** (optional, greatly appreciated!)

Every star, share, and contribution helps make Resume Assistant better for job seekers everywhere! 🎉

---

## 📞 Contact & Links

- **🐛 Report Bugs:** [GitHub Issues](https://github.com/yourusername/resume-assistant-firefox-extension/issues)
- **💡 Feature Requests:** [GitHub Issues](https://github.com/yourusername/resume-assistant-firefox-extension/issues)
- **💬 Discussions:** [GitHub Discussions](https://github.com/yourusername/resume-assistant-firefox-extension/discussions)
- **📧 Email:** entri3@aol.com
- **🦊 Firefox Add-ons:** [View on AMO](https://addons.mozilla.org/firefox/) *(coming soon)*

---

## 📄 Documentation

- [Privacy Policy](PRIVACY_POLICY.md) - Our commitment to your privacy
- [Firefox Reviewer Documentation](FIREFOX_REVIEW.md) - For Mozilla reviewers
- [Third-Party Libraries](THIRD_PARTY_LIBRARIES.md) - eval() usage explanation
- [Source Code Build Instructions](SOURCE_CODE_README.md) - How to build from source
- [Submission Guide](SUBMIT_NOW.md) - Mozilla submission walkthrough

---

<div align="center">

**Made with ❤️ for job seekers**

**Privacy-focused · User-controlled · Open Source**

[⭐ Star](https://github.com/yourusername/resume-assistant-firefox-extension) · [🐛 Report Bug](https://github.com/yourusername/resume-assistant-firefox-extension/issues) · [💡 Request Feature](https://github.com/yourusername/resume-assistant-firefox-extension/issues)

---

*Happy job hunting! 🚀*

</div>
