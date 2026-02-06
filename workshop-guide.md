# Workshop: Spec-Driven UX/UI with Google Antigravity

## 🎯 Workshop Overview

**ชื่อ:** "From User Journey to Live Mockup in 2 Hours - Spec-Driven Design with Antigravity"

**ระยะเวลา:** 2 ชั่วโมง (120 นาที)

**รูปแบบ:** Online Webinar (Unlimited Attendees)

**กลุ่มเป้าหมาย:** UX/UI Designers ที่ใช้ Figma และต้องการเรียนรู้ spec-driven development

**เป้าหมาย:**

- เข้าใจ concept และ workflow ของ spec-driven development
- สามารถสร้าง premium mockup ด้วย Google Antigravity
- ได้ลองทำ hands-on จริงและนำไปใช้ต่อได้ทันที

---

## 📋 Workshop Structure

```mermaid
gantt
    title Workshop Timeline (2 Hours)
    dateFormat HH:mm
    axisFormat %H:%M

    section Session 1
    Concept: Spec-Driven Development    :s1, 00:00, 20m

    section Session 2
    Live Demo: E-commerce Complete      :s2, 00:20, 30m

    section Session 3
    Hands-On Workshop                   :s3, 00:50, 40m

    section Session 4
    Showcase + Q&A                      :s4, 01:30, 20m

    section Session 5
    Wrap-up + Materials                 :s5, 01:50, 10m
```

---

## 🎨 Business Case: Premium Lifestyle E-commerce

**Product:** Luxury Skincare/Beauty Brand

**Complete Flow (3 Connected Mockups):**

```mermaid
graph LR
    A[Landing Page<br/>Homepage + Product Listing] --> B[Product Detail Page<br/>Product Info + Add to Cart]
    B --> C[Admin Dashboard<br/>Manage Products + Orders]

    style A fill:#d63384,stroke:#fff,stroke-width:2px,color:#fff
    style B fill:#e85d04,stroke:#fff,stroke-width:2px,color:#fff
    style C fill:#5e60ce,stroke:#fff,stroke-width:2px,color:#fff
```

---

## 📚 Session 1: Concept - Spec-Driven Development (20 นาที)

### 🎯 เป้าหมาย

ให้ผู้เข้าอบรมเข้าใจปัญหาของ traditional workflow และ concept ของ spec-driven development

### 📖 เนื้อหา

#### 1. ปัญหาของ Traditional Design Workflow (5 นาที)

```mermaid
graph TD
    A[Designer: Design in Figma] --> B[Designer: Export Specs]
    B --> C[Developer: Build UI]
    C --> D{Match Spec?}
    D -->|No| E[Back to Designer]
    E --> A
    D -->|Yes| F[Present to Client]
    F --> G{Client Approve?}
    G -->|No| E
    G -->|Yes| H[Deploy]

    style A fill:#dc3545,stroke:#fff,stroke-width:2px,color:#fff
    style E fill:#dc3545,stroke:#fff,stroke-width:2px,color:#fff
    style H fill:#198754,stroke:#fff,stroke-width:2px,color:#fff
```

**ปัญหาหลัก:**

- ⏰ **เสียเวลา:** Design → Dev → Revise loop ซ้ำๆ
- 🔄 **Maintenance:** ต้อง maintain Figma files + component library
- 👀 **Visualization:** Static mockup ทำให้ลูกค้านึกภาพไม่ออก
- 💰 **ต้นทุน:** ใช้เวลามาก = แพงมาก

#### 2. Spec-Driven Development คืออะไร (7 นาที)

**Spec = Specification**

- เอกสารที่กำหนดรายละเอียดทุกอย่าง: layout, components, data, behavior, styling

**Workflow ใหม่:**

```mermaid
graph LR
    A[User Journey] --> B[Write Spec]
    B --> C[AI Generate Mockup]
    C --> D[Present/Review]
    D --> E{Approve?}
    E -->|No| F[Update Spec]
    F --> C
    E -->|Yes| G[Deploy]

    style A fill:#0d6efd,stroke:#fff,stroke-width:2px,color:#fff
    style B fill:#fd7e14,stroke:#fff,stroke-width:2px,color:#fff
    style C fill:#6f42c1,stroke:#fff,stroke-width:2px,color:#fff
    style G fill:#198754,stroke:#fff,stroke-width:2px,color:#fff
```

**ประโยชน์:**

- ⚡ **ประหยัดเวลา 70-80%** - ไม่ต้องวาดทีละ element
- 🎯 **Mockup = Working UI** - ไม่ใช่แค่รูปภาพ เป็น actual interactive UI
- 🔄 **แก้ไขง่าย** - แก้ spec → regenerate ทันที
- 📱 **Multi-platform** - สร้าง web, mobile, responsive พร้อมกัน
- 💼 **Present เร็ว** - ได้ mockup ที่พร้อม present ลูกค้าทันที

#### 3. Google Antigravity คืออะไร (8 นาที)

**คุณสมบัติ:**

- 🤖 **AI-Powered** - อ่าน spec แล้วสร้าง production-ready mockup
- 🎨 **Design Intelligence** - เข้าใจ design principles + best practices
- 💻 **Code Output** - สร้าง actual code พร้อม interactive mockup
- 📐 **Responsive** - รองรับทุก screen size อัตโนมัติ
- 🔗 **Integration** - เชื่อมต่อ APIs, databases ได้จริง

**เปรียบเทียบ:**

| Feature | Figma + Manual | Figma Make | **Antigravity** |
|---------|---------------|------------|-----------------|
| Design Time | 4-8 hours | 2-4 hours | **30-60 mins** |
| Output | Static Mockup | Basic HTML | **Production Code** |
| Interactive | No | Limited | **Full Interactive** |
| Responsive | Manual | Manual | **Auto** |
| Spec-Driven | No | Partial | **100%** |

---

## 🎬 Session 2: Live Demo - E-commerce Complete (30 นาที)

### 🎯 เป้าหมาย

แสดง end-to-end workflow จาก user journey → spec → 3 mockups ที่เชื่อมต่อกัน

### 📖 Demo Flow

```mermaid
graph TD
    A[Start: User Journey Mapping] --> B[Define User Stories]
    B --> C[Create Spec Document]
    C --> D1[Mockup 1: Landing Page]
    C --> D2[Mockup 2: Product Page]
    C --> D3[Mockup 3: Dashboard]
    D1 --> E[Connect All 3 Mockups]
    D2 --> E
    D3 --> E
    E --> F[Interactive Preview]
    F --> G[Present to Client]

    style A fill:#20c997,stroke:#fff,stroke-width:2px,color:#fff
    style C fill:#ffc107,stroke:#333,stroke-width:2px,color:#000
    style E fill:#6f42c1,stroke:#fff,stroke-width:2px,color:#fff
    style G fill:#198754,stroke:#fff,stroke-width:2px,color:#fff
```

### Part 1: User Journey Mapping (5 นาที)

**Scenario:** "Luna Luxe" - Premium Skincare E-commerce

**User Journey:**

```
Customer Journey:
┌─────────────────────────────────────────────────────────────┐
│ 1. Discovery (Landing Page)                                │
│    - View hero banner with latest collection               │
│    - Browse featured products                              │
│    - See brand story                                       │
│    ↓                                                        │
│ 2. Selection (Product Page)                                │
│    - View product details & ingredients                    │
│    - See customer reviews & ratings                        │
│    - Check product images & benefits                       │
│    - Add to cart                                           │
│    ↓                                                        │
│ 3. Purchase                                                 │
│    - Checkout process                                      │
└─────────────────────────────────────────────────────────────┘

Admin Journey:
┌─────────────────────────────────────────────────────────────┐
│ 1. Manage (Dashboard)                                       │
│    - View sales analytics                                  │
│    - Manage products (add/edit/delete)                     │
│    - Monitor orders & inventory                            │
│    - Track customer reviews                                │
└─────────────────────────────────────────────────────────────┘
```

### Part 2: Writing Spec (10 นาที)

**Demo: สร้าง Spec Document ใน Antigravity**

แสดงการเขียน spec สำหรับ Landing Page:

```yaml
# Spec Example Structure (จะ demo จริงใน workshop)
page: landing-page
layout: responsive
sections:
  - hero:
      heading: "Radiance Redefined"
      subheading: "Premium skincare backed by science"
      cta: "Shop Collection"
      background: premium-skincare-hero.jpg
  - featured-products:
      title: "Bestsellers"
      products: [product-1, product-2, product-3, product-4]
      layout: grid-4-cols
  - brand-story:
      title: "Our Story"
      content: "Luxury meets efficacy..."
```

### Part 3: Generate Mockups (10 นาที)

**Live Demo:**

1. ⚡ Antigravity อ่าน spec → สร้าง Landing Page (2 นาที)
2. ⚡ สร้าง Product Detail Page (2 นาที)
3. ⚡ สร้าง Admin Dashboard (2 นาที)
4. 🔗 เชื่อมต่อทั้ง 3 mockups (2 นาที)
5. 👁️ Preview interactive mockup (2 นาที)

**Expected Result:**

```
┌─────────────────────────────────────────────────────────────┐
│  Landing Page                                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  [HERO IMAGE: Luxury Skincare]                        │  │
│  │  "Radiance Redefined"                                 │  │
│  │  [Shop Collection Button]                             │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Bestsellers                                          │  │
│  │  [Product 1] [Product 2] [Product 3] [Product 4]      │  │
│  └───────────────────────────────────────────────────────┘  │
│  ──────────────────────────────────────────────────────────  │
│  → Click Product → Go to Product Page                       │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  Product Detail Page                                        │
│  ┌────────────┐  ┌───────────────────────────────────────┐  │
│  │            │  │ Vitamin C Serum                       │  │
│  │  Product   │  │ $89.00                                │  │
│  │  Images    │  │                                       │  │
│  │  Gallery   │  │ Premium vitamin C formula...          │  │
│  │            │  │                                       │  │
│  │            │  │ [Add to Cart]                         │  │
│  └────────────┘  └───────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Customer Reviews ⭐⭐⭐⭐⭐ 4.8/5                        │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  Admin Dashboard                                            │
│  ┌─────────────┬─────────────┬─────────────┬─────────────┐  │
│  │ Total Sales │ Orders      │ Products    │ Customers   │  │
│  │ $45,230     │ 156         │ 48          │ 1,234       │  │
│  └─────────────┴─────────────┴─────────────┴─────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Sales Chart [Graph visualization]                    │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Recent Orders                                        │  │
│  │  Order #1234 | Product Name | $89 | Pending          │  │
│  │  Order #1235 | Product Name | $129 | Shipped         │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### Part 4: Review & Iterate (5 นาที)

**แสดงการแก้ไข:**

- เปลี่ยนสี theme → update spec → regenerate ทันที
- เพิ่ม feature ใหม่ → update spec → ได้ mockup ใหม่
- Responsive check → ดู mobile/tablet/desktop พร้อมกัน

---

## 🛠️ Session 3: Hands-On Workshop (40 นาที)

### 🎯 เป้าหมาย

ผู้เข้าอบรมลองสร้าง mockup ด้วย Antigravity ด้วยตัวเอง

### 📝 Exercise: สร้าง Landing Page

**Preparation (Before Workshop):**

- ✅ สมัคร Google Antigravity account
- ✅ Login พร้อมใช้งาน

### Step-by-Step Guide (30 นาที)

```mermaid
graph TD
    A[Step 1: Setup<br/>5 min] --> B[Step 2: User Journey<br/>5 min]
    B --> C[Step 3: Write Spec<br/>10 min]
    C --> D[Step 4: Generate<br/>5 min]
    D --> E[Step 5: Customize<br/>5 min]

    style A fill:#0d6efd,stroke:#fff,stroke-width:2px,color:#fff
    style C fill:#ffc107,stroke:#333,stroke-width:2px,color:#000
    style D fill:#6f42c1,stroke:#fff,stroke-width:2px,color:#fff
    style E fill:#198754,stroke:#fff,stroke-width:2px,color:#fff
```

#### Step 1: Setup (5 นาที)

- เปิด Antigravity
- สร้าง New Project: "My First Landing Page"
- เลือก template: "Blank Canvas"

#### Step 2: Define User Journey (5 นาที)

**Exercise:** ใช้ template ที่แจกให้ กำหนด user journey ของคุณ

```
Your Product: _________________

User Goal: _________________

Journey Steps:
1. _________________
2. _________________
3. _________________
```

#### Step 3: Write Spec (10 นาที)

**Exercise:** ใช้ spec template สร้าง landing page

```yaml
# Template Provided
page: landing-page
theme:
  primary-color: "#______"
  font: "______"

sections:
  - hero:
      heading: "______"
      subheading: "______"
      cta-text: "______"
      cta-action: "scroll-to-products"

  - features:
      title: "______"
      items:
        - icon: "______"
          title: "______"
          description: "______"
        # Add 2 more...

  - cta:
      heading: "______"
      button-text: "______"
```

**Live Support:**

- Screen share examples
- Answer questions in chat
- Provide pre-filled examples

#### Step 4: Generate Mockup (5 นาที)

**Exercise:**

1. คัดลอก spec ที่เขียน
2. วาง ใน Antigravity
3. กด "Generate"
4. รอ 30-60 วินาที
5. ดูผลลัพธ์!

#### Step 5: Customize (5 นาที)

**Exercise:** ทดลองแก้ไข

- เปลี่ยนสี theme
- เปลี่ยน heading text
- เพิ่ม/ลด sections
- Regenerate และดูความแตกต่าง

### Support & Help (10 นาที)

**Real-time Support:**

- Monitor chat questions
- Share screen เพื่อช่วยแก้ปัญหา
- แสดง common mistakes และวิธีแก้

**Common Issues:**

```
Issue: Spec error / Won't generate
Fix: ตรวจสอบ YAML syntax, ดู error message

Issue: Design ไม่ตรงที่คิด
Fix: Adjust spec details, ใช้คำอธิบายที่ชัดเจนขึ้น

Issue: สีไม่สวย
Fix: ใช้ color palette tool, ดูตัวอย่าง theme
```

---

## 🌟 Session 4: Showcase + Q&A (20 นาที)

### Showcase (10 นาที)

**เชิญผู้เข้าอบรม 3-5 คน share screen แสดงผลงาน:**

```mermaid
graph LR
    A[Participant 1<br/>Share Mockup] --> B[Feedback & Tips]
    B --> C[Participant 2<br/>Share Mockup]
    C --> D[Feedback & Tips]
    D --> E[Participant 3<br/>Share Mockup]
    E --> F[Wrap-up Insights]

    style A fill:#20c997,stroke:#fff,stroke-width:2px,color:#fff
    style C fill:#20c997,stroke:#fff,stroke-width:2px,color:#fff
    style E fill:#20c997,stroke:#fff,stroke-width:2px,color:#fff
    style F fill:#198754,stroke:#fff,stroke-width:2px,color:#fff
```

**Format:**

- 2 นาทีต่อคน
- แสดง mockup ที่สร้าง
- เล่าว่าเจออุปสรรคอะไร
- ผู้สอนให้ feedback + tips

### Q&A (10 นาที)

**คำถามที่คาดว่าจะถูกถาม:**

1. **Antigravity ราคาเท่าไหร่?**
   - Free tier, Pro tier, Enterprise

2. **Export code ได้หรือไม่?**
   - ได้ทั้ง HTML, React, Vue, etc.

3. **เชื่อมต่อ real API ได้ไหม?**
   - ได้ สามารถ integrate APIs, databases

4. **รองรับ custom design system ไหม?**
   - ได้ import design tokens, component library

5. **Antigravity vs Figma Make ต่างกันยังไง?**
   - Antigravity = spec-driven, production code
   - Figma Make = design-to-code

---

## 🎁 Session 5: Wrap-up + Materials (10 นาที)

### Key Takeaways

```
✅ Spec-Driven Development ประหยัดเวลา 70-80%
✅ Antigravity สร้าง working mockup จาก spec
✅ Mockup = production-ready code
✅ แก้ไขง่าย แค่ update spec
✅ Present ลูกค้าได้เร็วขึ้น ประหยัดต้นทุน
```

### Next Steps

```mermaid
graph TD
    A[Workshop Complete] --> B[Practice with Templates]
    B --> C[Try Real Project]
    C --> D[Join Community]
    D --> E[Share Your Work]

    style A fill:#198754,stroke:#fff,stroke-width:2px,color:#fff
    style E fill:#ffc107,stroke:#333,stroke-width:2px,color:#000
```

### Materials Distribution

**📦 Complete Package Includes:**

1. **📊 Workshop Recording**
   - Full 2-hour video
   - Downloadable slides (PDF)

2. **📝 Templates**
   - User Journey Template (Miro/FigJam)
   - Spec Template (YAML)
   - 3 Complete Examples (Landing, Product, Dashboard)

3. **✅ Checklist**
   - Pre-workshop checklist
   - Spec-writing checklist
   - Review checklist

4. **📖 Step-by-Step Guide**
   - Beginner guide (PDF)
   - Advanced techniques
   - Common pitfalls & solutions

5. **🎨 Resources**
   - Color palette tool
   - Typography pairing guide
   - Icon libraries
   - Image sources

6. **🔗 Links**
   - Antigravity documentation
   - Community forum
   - Support channels
   - Learning resources

**Access:** Materials sent via email + available in workshop portal

---

## 📊 Success Metrics

**Workshop Success Criteria:**

| Metric | Target | How to Measure |
|--------|--------|----------------|
| Completion Rate | 80%+ | ผู้เข้าร่วมจนจบ workshop |
| Hands-on Success | 70%+ | สร้าง mockup สำเร็จ |
| Satisfaction Score | 4.5+/5 | Post-workshop survey |
| Knowledge Gain | 80%+ | Pre/post quiz comparison |
| Tool Adoption | 50%+ | Sign up Antigravity account |

---

## 🎯 Instructor Notes

### Preparation Checklist

**1 Week Before:**

- [ ] Send reminder email with Antigravity signup link
- [ ] Prepare all demo files
- [ ] Test Antigravity account access
- [ ] Create backup examples

**1 Day Before:**

- [ ] Test screen sharing setup
- [ ] Prepare Q&A responses
- [ ] Check all links in materials
- [ ] Test internet connection

**Day Of:**

- [ ] Open all tabs needed
- [ ] Test audio/video
- [ ] Have backup internet ready
- [ ] Prepare chat moderation

### Timing Tips

```
⏱️ Time Management:
- Session 1: Can compress to 15 min if needed
- Session 2: DO NOT rush - this is the wow factor
- Session 3: Most flexible - can extend if engaged
- Session 4: Can skip showcases if time tight
- Session 5: Essential - don't skip materials distribution
```

### Engagement Tips

**Keep Audience Engaged:**

- 💬 Ask questions in chat every 10 minutes
- 🎯 Use polls for quick feedback
- 👀 Show live reactions to chat comments
- 🎨 Use visually stunning examples
- ⚡ Keep energy high and pace brisk

---

## 📚 Additional Resources

### For Participants

**Learning Path:**

```
Beginner → Intermediate → Advanced
   ↓            ↓            ↓
Basic       Multi-page    Complex
Landing     Websites      Applications
```

**Recommended Practice:**

1. Week 1: Recreate 3 examples provided
2. Week 2: Build landing page for your portfolio
3. Week 3: Build complete 3-page flow
4. Week 4: Take on client project

### For Instructors

**Best Practices:**

- Always have backup demos ready
- Use timer to stay on schedule
- Record everything for feedback
- Follow up with participants post-workshop

---

## 🔗 Quick Links

- 🌐 Antigravity: [https://antigravity.google.com](https://antigravity.google.com)
- 📖 Documentation: [Link to docs]
- 💬 Community: [Link to forum]
- 🎥 Tutorial Videos: [Link to videos]
- 📧 Support: <support@example.com>

---

**Workshop Version:** 1.0
**Last Updated:** 2026-02-06
**Created by:** UX/UI Workshop Team
