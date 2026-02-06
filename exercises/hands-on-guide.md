# Hands-On Exercise Guide

## 🎯 Exercise Overview

**Duration:** 40 minutes

**Goal:** Create your first landing page mockup using Google Antigravity and spec-driven development

**What you'll build:** A premium landing page for a product/service of your choice

---

## 📋 Exercise Structure

```mermaid
graph LR
    A[Setup<br/>5 min] --> B[User Journey<br/>5 min]
    B --> C[Write Spec<br/>10 min]
    C --> D[Generate<br/>5 min]
    D --> E[Customize<br/>5 min]
    E --> F[Share<br/>10 min]

    style A fill:#0d6efd,stroke:#fff,stroke-width:2px,color:#fff
    style C fill:#ffc107,stroke:#333,stroke-width:2px,color:#000
    style D fill:#6f42c1,stroke:#fff,stroke-width:2px,color:#fff
    style F fill:#198754,stroke:#fff,stroke-width:2px,color:#fff
```

---

## 🚀 Step 1: Setup (5 นาที)

### What You'll Do

1. Open Google Antigravity
2. Create a new project
3. Familiarize with the interface

### Detailed Instructions

#### 1.1 Open Antigravity

```
🌐 Go to: https://antigravity.google.com
🔐 Log in with your account
```

#### 1.2 Create New Project

```
1. Click "New Project" button
2. Project Name: "My First Landing Page"
3. Template: Select "Blank Canvas"
4. Click "Create"
```

#### 1.3 Interface Tour

```
┌─────────────────────────────────────────────────────────────┐
│  [Antigravity Interface]                                    │
│                                                             │
│  Top Bar:                                                   │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ [Project Name]  [Spec Editor]  [Preview]  [Export]   │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
│  Main Area:                                                 │
│  ┌─────────────┬───────────────────────────────────────┐   │
│  │             │                                       │   │
│  │   Spec      │         Preview                       │   │
│  │   Editor    │         Window                        │   │
│  │   (YAML)    │         (Your mockup shows here)      │   │
│  │             │                                       │   │
│  └─────────────┴───────────────────────────────────────┘   │
│                                                             │
│  Bottom Bar:                                                │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ [Generate] [Error Messages] [Device Preview Options] │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

#### ✅ Checkpoint

- [ ] Antigravity is open
- [ ] New project created
- [ ] You can see the Spec Editor
- [ ] You can see the Preview window

---

## 🗺️ Step 2: Define User Journey (5 นาที)

### What You'll Do

Plan what your landing page should accomplish

### Exercise

Choose ONE of these options or create your own:

#### Option A: Premium Product Landing Page

- **Product:** Luxury Watch Collection
- **Target User:** High-income professionals, 30-50 years old
- **Goal:** Get users to browse collection and book showroom appointment

#### Option B: Service Landing Page

- **Service:** Boutique Fitness Studio
- **Target User:** Health-conscious professionals, 25-45 years old
- **Goal:** Get users to sign up for free trial class

#### Option C: SaaS Product Landing Page

- **Product:** Project Management Tool
- **Target User:** Small business owners, remote teams
- **Goal:** Get users to start free trial

#### Option D: Your Own Idea

- **Product/Service:** _________________
- **Target User:** _________________
- **Goal:** _________________

### Fill Out This Worksheet

```
YOUR LANDING PAGE PLAN
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Product/Service Name: _________________________________

Tagline (one sentence): _________________________________
                       _________________________________

Target Audience: _________________________________

Primary Goal: _________________________________

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SECTIONS NEEDED:

1. ✅ Hero Section
   Headline: _________________________________
   Subheadline: _________________________________
   CTA Button: _________________________________

2. ✅ Features/Benefits (choose 3)
   Feature 1: _________________________________
   Feature 2: _________________________________
   Feature 3: _________________________________

3. ✅ Final CTA
   Headline: _________________________________
   Button Text: _________________________________

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

#### ✅ Checkpoint

- [ ] You've chosen your product/service
- [ ] You've written headline and tagline
- [ ] You've identified 3 key features
- [ ] You know your call-to-action

---

## ✍️ Step 3: Write Your Spec (10 นาที)

### What You'll Do

Transform your plan into a spec that Antigravity can understand

### 3.1 Start with This Template

Copy this into Antigravity Spec Editor:

```yaml
page: landing-page
layout: responsive

theme:
  colors:
    primary: "#4f46e5"          # Change this to your brand color
    secondary: "#ec4899"        # Change this to accent color
    background: "#ffffff"
    text: "#1f2937"
    heading: "#111827"
  fonts:
    heading: "Playfair Display"  # or: "Montserrat", "Poppins"
    body: "Inter"                # or: "Roboto", "Open Sans"

sections:
  # HERO SECTION
  - hero:
      type: full-width
      background:
        type: gradient          # or: image, solid
        colors:
          - "#4f46e5"
          - "#7c3aed"
        overlay: 0.1
      content:
        alignment: center       # or: left, right
        heading:
          text: "Your Headline Here"
          size: "3xl"
        subheading:
          text: "Your supporting tagline goes here"
          size: "lg"
        cta:
          text: "Get Started"   # Your CTA button text
          action: "#features"
          style: primary

  # FEATURES SECTION
  - features:
      title: "Why Choose Us"
      subtitle: "What makes us different"
      layout: grid-3-cols
      items:
        - icon: "star"           # or: check, heart, zap, etc.
          title: "Feature 1 Title"
          description: "Brief description of this feature"
        - icon: "shield"
          title: "Feature 2 Title"
          description: "Brief description of this feature"
        - icon: "rocket"
          title: "Feature 3 Title"
          description: "Brief description of this feature"

  # FINAL CTA SECTION
  - cta:
      background: gradient
      heading: "Ready to Get Started?"
      subheading: "Join thousands of satisfied customers"
      button:
        text: "Start Free Trial"
        url: "#signup"
        size: large

  # FOOTER
  - footer:
      copyright: "© 2026 Your Company"
      links:
        - text: "Privacy"
          url: "/privacy"
        - text: "Terms"
          url: "/terms"
```

### 3.2 Customize Your Spec

Now replace the placeholder text with YOUR content:

#### Replace These

- [ ] **Colors** (lines 6-7): Use your brand colors
  - Find colors at: <https://coolors.co>
- [ ] **Fonts** (lines 11-12): Choose fonts that match your brand
- [ ] **Headline** (line 23): Your main headline from Step 2
- [ ] **Subheading** (line 26): Your tagline from Step 2
- [ ] **CTA Text** (line 28): Your button text
- [ ] **Features** (lines 39-47): Your 3 features from Step 2
- [ ] **Final CTA** (lines 51-53): Your final call-to-action

### 3.3 Choose Your Colors

#### Quick Color Palettes

**Luxury/Premium:**

```yaml
primary: "#d4af7a"     # Gold
secondary: "#2c2c2c"   # Dark
```

**Tech/Modern:**

```yaml
primary: "#4f46e5"     # Indigo
secondary: "#06b6d4"   # Cyan
```

**Health/Wellness:**

```yaml
primary: "#10b981"     # Green
secondary: "#8b5cf6"   # Purple
```

**Creative/Bold:**

```yaml
primary: "#ec4899"     # Pink
secondary: "#f59e0b"   # Amber
```

#### ✅ Checkpoint

- [ ] Template copied into Spec Editor
- [ ] All placeholder text replaced
- [ ] Colors chosen
- [ ] Fonts selected
- [ ] No YAML errors showing

---

## 🎨 Step 4: Generate Mockup (5 นาที)

### What You'll Do

Let Antigravity create your mockup from the spec

### 4.1 Generate

```
1. Review your spec one more time
2. Click the "Generate" button (bottom right)
3. Wait 30-60 seconds
4. Watch the magic happen! ✨
```

### 4.2 First Look

When generation completes:

```
WHAT TO CHECK:
┌─────────────────────────────────────────────┐
│ ✅ Does the hero section look good?         │
│ ✅ Are the colors right?                    │
│ ✅ Are fonts readable?                      │
│ ✅ Do the features display correctly?       │
│ ✅ Does the CTA stand out?                  │
│ ✅ Does it look professional?               │
└─────────────────────────────────────────────┘
```

### 4.3 Common Issues

#### Issue 1: YAML Syntax Error

```
Error: "Invalid YAML syntax at line X"

Fix:
- Check indentation (must use 2 spaces, not tabs)
- Check for missing colons
- Check for unmatched quotes
```

#### Issue 2: Colors Not Showing

```
Error: Colors look default/wrong

Fix:
- Ensure hex codes start with #
- Use 6-digit hex codes
- Check spelling: "primary" not "primay"
```

#### Issue 3: Content Not Appearing

```
Error: Section is empty

Fix:
- Check field names match template exactly
- Ensure text is in quotes if it contains special characters
- Verify proper indentation
```

#### ✅ Checkpoint

- [ ] Mockup generated successfully
- [ ] No error messages
- [ ] Layout looks good
- [ ] Content is visible

---

## 🔧 Step 5: Customize & Iterate (5 นาที)

### What You'll Do

Make quick tweaks to perfect your design

### 5.1 Try These Modifications

#### Experiment 1: Change Colors

```yaml
# Try a different color scheme
theme:
  colors:
    primary: "#______"    # Pick a new color
    secondary: "#______"  # Pick complementary color
```

**Then:** Click "Generate" again

#### Experiment 2: Adjust Layout

```yaml
# Change features layout from 3 columns to 4
- features:
    layout: grid-4-cols    # was: grid-3-cols
    items:
      - # ... (add one more feature)
```

#### Experiment 3: Modify Hero

```yaml
# Make hero image-based instead of gradient
- hero:
    background:
      type: image
      url: "https://images.unsplash.com/photo-YOUR-IMAGE"
      overlay: 0.4    # darken image for text readability
```

### 5.2 Iteration Workflow

```mermaid
graph LR
    A[Edit Spec] --> B[Click Generate]
    B --> C[Review Result]
    C --> D{Happy?}
    D -->|No| A
    D -->|Yes| E[Done!]

    style A fill:#ffc107,stroke:#333,stroke-width:2px,color:#000
    style E fill:#198754,stroke:#fff,stroke-width:2px,color:#fff
```

### 5.3 Pro Tips

💡 **Tip 1:** Make small changes one at a time

- Don't change everything at once
- Easier to see what works

💡 **Tip 2:** Save versions

- Duplicate project before big changes
- Keep backup of working specs

💡 **Tip 3:** Preview on Different Devices

- Click device icons (mobile, tablet, desktop)
- Ensure responsive design works

#### ✅ Checkpoint

- [ ] Made at least 1 modification
- [ ] Regenerated mockup
- [ ] Saw the changes applied
- [ ] Comfortable with the workflow

---

## 🌟 Step 6: Share & Showcase (10 นาที)

### What You'll Do

Share your mockup with the workshop (optional)

### 6.1 Prepare to Share

If selected to showcase:

```
WHAT TO PREPARE:
1. What product/service did you choose?
2. Who is your target audience?
3. What was your main goal?
4. What challenges did you face?
5. What would you improve next?
```

### 6.2 Export Options

To save your work:

```
OPTIONS:
┌───────────────────────────────────────┐
│ 1. 📸 Screenshot                      │
│    - Click "Screenshot" button        │
│    - Save as PNG                      │
│                                       │
│ 2. 🔗 Share Link                      │
│    - Click "Share"                    │
│    - Copy link                        │
│    - Anyone can view (read-only)      │
│                                       │
│ 3. 💾 Export Code                     │
│    - Click "Export"                   │
│    - Choose format (HTML, React, etc.)│
│    - Download files                   │
│                                       │
│ 4. 📋 Save Spec                       │
│    - Copy spec from editor            │
│    - Save as .yaml file               │
│    - Reuse in future projects         │
└───────────────────────────────────────┘
```

---

## 🎯 Exercise Complete

### What You've Learned

✅ **Spec-Driven Development Workflow**

- User Journey → Spec → Mockup

✅ **Writing Effective Specs**

- YAML syntax
- Section structure
- Content organization

✅ **Using Antigravity**

- Interface navigation
- Generating mockups
- Iterating on designs

✅ **Design Thinking**

- Defining user goals
- Choosing colors and fonts
- Creating compelling CTAs

---

## 🚀 Next Steps

### Immediate (Today)

- [ ] Save your mockup
- [ ] Download the spec
- [ ] Take notes on what you learned

### This Week

- [ ] Try creating another page
- [ ] Experiment with different layouts
- [ ] Explore advanced features

### This Month

- [ ] Apply to a real project
- [ ] Build a complete 3-page flow
- [ ] Share with your team

---

## 💡 Bonus Challenges

If you finish early, try these:

### Challenge 1: Add More Sections

Add a testimonials section:

```yaml
- testimonials:
    title: "What Our Customers Say"
    items:
      - quote: "Amazing product!"
        author: "Jane Doe"
        role: "CEO, Company"
        rating: 5
```

### Challenge 2: Animate Your CTA

Make button more prominent:

```yaml
cta:
  text: "Get Started Now"
  style: primary
  animation: pulse    # adds pulse effect
  size: large
```

### Challenge 3: Add Social Proof

Include trust badges:

```yaml
- trust-badges:
    items:
      - text: "30-Day Money Back"
        icon: "shield"
      - text: "Free Shipping"
        icon: "truck"
      - text: "Secure Checkout"
        icon: "lock"
```

---

## 🆘 Need Help?

### During Workshop

- 💬 **Ask in chat** - Instructor monitoring
- 🙋 **Raise hand** - Live support
- 📺 **Watch screen** - Follow along with demos

### After Workshop

- 📧 **Email support** - <support@example.com>
- 💬 **Community forum** - forum.antigravity.com
- 📖 **Documentation** - docs.antigravity.com
- 🎥 **Video tutorials** - youtube.com/antigravity

---

## 📊 Self-Assessment

How did you do?

```
RATE YOURSELF:

Understanding Spec-Driven Development:
⬜ 1 - Confused  ⬜ 2  ⬜ 3  ⬜ 4  ⬜ 5 - Expert

Writing YAML Specs:
⬜ 1 - Struggling  ⬜ 2  ⬜ 3  ⬜ 4  ⬜ 5 - Confident

Using Antigravity:
⬜ 1 - Lost  ⬜ 2  ⬜ 3  ⬜ 4  ⬜ 5 - Comfortable

Ready to Use in Real Projects:
⬜ 1 - Not Yet  ⬜ 2  ⬜ 3  ⬜ 4  ⬜ 5 - Absolutely

What was most challenging?
_________________________________________________

What was most exciting?
_________________________________________________

What would you like to learn more about?
_________________________________________________
```

---

**Exercise Guide Version:** 1.0
**Last Updated:** 2026-02-06
**Estimated Completion Time:** 40 minutes
