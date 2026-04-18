# Kathakaar Productions — Website

A theatre & storytelling house from Ahmedabad. This is the official website source code.

## 🚀 Quick Deploy (3 minutes, zero coding)

### Option 1: Netlify Drop (easiest, recommended)

1. Open **https://app.netlify.com/drop** in your browser
2. **Drag & drop the entire `kathakaar` folder** (or the ZIP file) onto the page
3. Done! Your site is live at a URL like `https://magical-name-12345.netlify.app`
4. Sign up (free) to claim the site, change the name to `kathakaar.netlify.app`, and connect a custom domain later

### Option 2: Vercel (also free)

1. Sign up at **https://vercel.com** with GitHub/Google
2. Click "Add New → Project → Import"
3. Drag this folder in
4. Click Deploy

### Option 3: GitHub Pages

1. Create a new public repo on github.com called `kathakaar`
2. Upload these files
3. Settings → Pages → Source: `main` branch → Save
4. Live in 2 mins at `https://yourusername.github.io/kathakaar`

---

## 🌐 Connecting your own domain (e.g., kathakaar.in)

After deploying on Netlify:
1. Buy `kathakaar.in` from GoDaddy / Namecheap / Hostinger (~₹800/year)
2. In Netlify: Site Settings → Domain Management → Add custom domain
3. Update your domain's DNS records to point to Netlify (Netlify gives you exact instructions)
4. SSL/HTTPS is automatic and free

---

## 📁 Files

```
kathakaar/
├── index.html      # All content & structure
├── styles.css      # All design / styling
├── script.js       # Animations & form handling
├── netlify.toml    # Netlify deploy config
└── README.md       # This file
```

## ✏️ How to edit content

All text content lives in `index.html` — open it in any text editor (VS Code, Sublime, even Notepad).

**Common edits:**
- **Phone number / email**: Search for `hello@kathakaar.in` and `+91 99999 99999` in `index.html` and replace.
- **Founder names & bios**: Search for `class="founder"` — there are 3 founder cards.
- **Add real photos**: Replace the gradient placeholders. Inside `index.html`, find sections with `class="founder__placeholder"` (founders) and `class="work__img"` (work gallery). Replace these with `<img src="your-photo.jpg" alt="..." />` after putting your photos in an `assets/` folder.
- **Update upcoming shows**: Search for `class="show"` — duplicate or edit the 3 example shows.
- **Update statistics**: Search for `data-count=` to change the animated numbers.

## 📧 Form submissions

Right now, the contact form opens the visitor's email app with a prefilled message to `hello@kathakaar.in`. This works without any backend.

**To upgrade to a proper form** (saves submissions automatically):
- On Netlify: add `data-netlify="true"` to the `<form>` tag in `index.html`. Netlify will start collecting submissions for free.
- Other options: Formspree, Getform.io, FormSubmit (all free tiers).

## 🎨 Brand colors used

- Deep Brown: `#3D1F0A`
- Beige: `#C8A070`
- Cream Paper: `#FBF6EC`
- Gradient: Magenta `#D63384` → Orange `#F47B20` → Gold `#F4C430`

## 📱 Mobile

The site is fully responsive — works on all phones and tablets.

---

Made with care, in Ahmedabad. Est. 2021.
