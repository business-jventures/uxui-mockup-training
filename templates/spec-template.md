# Spec Template for Google Antigravity

## 📖 How to Use This Template

1. **Copy the YAML structure** for your page type
2. **Fill in the blanks** with your content
3. **Paste into Antigravity** to generate mockup
4. **Adjust and iterate** until perfect

---

## 🎨 Theme Configuration (Global)

```yaml
# Define your design system first
theme:
  # Brand Colors
  colors:
    primary: "#your-hex-color"      # Main brand color
    secondary: "#your-hex-color"    # Accent color
    background: "#FFFFFF"           # Page background
    text: "#333333"                 # Body text
    heading: "#000000"              # Headings

  # Typography
  fonts:
    heading: "font-name"            # e.g., "Playfair Display"
    body: "font-name"               # e.g., "Inter"

  # Spacing
  spacing:
    unit: 8                         # Base unit in pixels

  # Border Radius
  borderRadius:
    small: 4
    medium: 8
    large: 16
```

---

## 📄 Template 1: Landing Page

### Basic Structure

```yaml
page: landing-page
layout: responsive
theme:
  colors:
    primary: "#______"
    secondary: "#______"
  fonts:
    heading: "______"
    body: "______"

sections:
  # 1. Hero Section
  - hero:
      type: full-width
      background:
        type: image              # or 'gradient', 'solid'
        url: "image-url"         # if type is image
        overlay: 0.3             # darkness overlay 0-1
      content:
        alignment: center        # left, center, right
        heading:
          text: "Your Main Headline"
          size: "3xl"            # sm, md, lg, xl, 2xl, 3xl
        subheading:
          text: "Supporting tagline"
          size: "lg"
        cta:
          text: "Primary Button Text"
          action: "scroll-to-section"  # or link URL
          style: primary         # primary, secondary, outline

  # 2. Features Section
  - features:
      title: "Why Choose Us"
      subtitle: "Optional subtitle text"
      layout: grid-3-cols        # grid-2-cols, grid-3-cols, grid-4-cols
      items:
        - icon: "icon-name"      # or icon URL
          title: "Feature 1"
          description: "Brief description..."
        - icon: "icon-name"
          title: "Feature 2"
          description: "Brief description..."
        - icon: "icon-name"
          title: "Feature 3"
          description: "Brief description..."

  # 3. Content Section
  - content:
      layout: two-column         # one-column, two-column, image-left, image-right
      image:
        url: "image-url"
        alt: "Image description"
      text:
        heading: "Section Heading"
        body: "Paragraph text here..."
        cta:
          text: "Learn More"
          url: "#"

  # 4. CTA Section
  - cta:
      background: gradient       # solid, gradient, image
      heading: "Ready to Get Started?"
      subheading: "Join thousands of satisfied customers"
      button:
        text: "Sign Up Now"
        url: "#signup"
        size: large              # small, medium, large

  # 5. Footer
  - footer:
      logo: "logo-url"
      copyright: "© 2026 Your Company"
      links:
        - text: "Privacy"
          url: "/privacy"
        - text: "Terms"
          url: "/terms"
      social:
        - platform: "facebook"
          url: "facebook-url"
        - platform: "instagram"
          url: "instagram-url"
```

---

## 🛍️ Template 2: Product Detail Page

```yaml
page: product-detail
layout: responsive
theme:
  colors:
    primary: "#______"
    accent: "#______"
  fonts:
    heading: "______"
    body: "______"

# Product Information
product:
  name: "Product Name"
  sku: "SKU-12345"
  price:
    current: 89.00
    original: 119.00           # Optional - shows if on sale
    currency: "USD"

  # Product Images
  images:
    - url: "main-image-url"
      alt: "Product main view"
    - url: "image-2-url"
      alt: "Product detail view"
    - url: "image-3-url"
      alt: "Product lifestyle view"

  # Product Details
  description:
    short: "Brief one-line description"
    long: |
      Full product description with multiple paragraphs.

      Can include benefits, features, and specifications.

  # Key Features/Benefits
  highlights:
    - "Key benefit 1"
    - "Key benefit 2"
    - "Key benefit 3"

  # Specifications
  specs:
    - label: "Size"
      value: "30ml / 1 fl oz"
    - label: "Ingredients"
      value: "Vitamin C, Hyaluronic Acid..."
    - label: "Suitable For"
      value: "All skin types"

  # Variants (if applicable)
  variants:
    - type: "size"
      options:
        - label: "30ml"
          value: "30ml"
          price: 89.00
        - label: "50ml"
          value: "50ml"
          price: 129.00

  # Stock Status
  inventory:
    inStock: true
    quantity: 47               # Optional - show remaining stock

# Add to Cart Section
cart:
  buttonText: "Add to Cart"
  showQuantitySelector: true

# Reviews Section
reviews:
  enabled: true
  averageRating: 4.8
  totalReviews: 234
  items:
    - author: "Sarah M."
      rating: 5
      date: "2026-01-15"
      text: "Amazing product! Saw results in just 2 weeks."
      verified: true
    - author: "Jessica L."
      rating: 5
      date: "2026-01-10"
      text: "Best serum I've ever used. Highly recommend!"
      verified: true
    - author: "Emily R."
      rating: 4
      date: "2026-01-05"
      text: "Great quality, but a bit pricey."
      verified: true

# Related Products
recommendations:
  title: "You May Also Like"
  products:
    - id: "prod-002"
      name: "Related Product 1"
      image: "image-url"
      price: 79.00
    - id: "prod-003"
      name: "Related Product 2"
      image: "image-url"
      price: 99.00

# Trust Signals
trustBadges:
  - text: "Free Shipping on Orders $50+"
    icon: "truck"
  - text: "30-Day Money Back Guarantee"
    icon: "shield"
  - text: "Secure Checkout"
    icon: "lock"
```

---

## 📊 Template 3: Admin Dashboard

```yaml
page: admin-dashboard
layout: responsive-dashboard
theme:
  colors:
    primary: "#______"
    success: "#10b981"
    warning: "#f59e0b"
    danger: "#ef4444"
  fonts:
    heading: "______"
    body: "______"

# Navigation
navigation:
  logo: "logo-url"
  items:
    - label: "Dashboard"
      icon: "home"
      url: "/dashboard"
      active: true
    - label: "Products"
      icon: "package"
      url: "/products"
    - label: "Orders"
      icon: "shopping-cart"
      url: "/orders"
    - label: "Customers"
      icon: "users"
      url: "/customers"
    - label: "Analytics"
      icon: "chart"
      url: "/analytics"
    - label: "Settings"
      icon: "settings"
      url: "/settings"

# Header
header:
  search:
    enabled: true
    placeholder: "Search..."
  notifications:
    enabled: true
    count: 3
  user:
    name: "Admin User"
    avatar: "avatar-url"

# Main Content
content:
  # KPI Cards
  - type: kpi-cards
    layout: grid-4-cols
    cards:
      - title: "Total Sales"
        value: "$45,230"
        change: "+12.5%"
        trend: up              # up, down, neutral
        icon: "dollar"
        color: success

      - title: "Orders"
        value: "156"
        change: "+8.2%"
        trend: up
        icon: "shopping-cart"
        color: primary

      - title: "Products"
        value: "48"
        change: "+2"
        trend: up
        icon: "package"
        color: warning

      - title: "Customers"
        value: "1,234"
        change: "+23"
        trend: up
        icon: "users"
        color: success

  # Charts Section
  - type: charts
    layout: two-column
    charts:
      # Sales Chart
      - title: "Sales Overview"
        type: line-chart        # line-chart, bar-chart, pie-chart
        timeframe: last-7-days  # today, last-7-days, last-30-days, this-month
        data:
          labels: ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"]
          datasets:
            - label: "Sales"
              data: [4200, 3800, 5100, 4600, 5500, 6200, 5800]
              color: primary

      # Orders by Status
      - title: "Orders by Status"
        type: pie-chart
        data:
          labels: ["Pending", "Processing", "Shipped", "Delivered"]
          values: [23, 45, 67, 89]
          colors: ["#f59e0b", "#3b82f6", "#8b5cf6", "#10b981"]

  # Recent Orders Table
  - type: table
    title: "Recent Orders"
    actions:
      - label: "View All"
        url: "/orders"
    columns:
      - key: orderId
        label: "Order ID"
        sortable: true
      - key: customer
        label: "Customer"
      - key: product
        label: "Product"
      - key: amount
        label: "Amount"
        align: right
      - key: status
        label: "Status"
        type: badge           # badge, text, date, currency
      - key: actions
        label: "Actions"
        type: actions

    rows:
      - orderId: "#1234"
        customer: "John Doe"
        product: "Vitamin C Serum"
        amount: "$89.00"
        status:
          text: "Pending"
          color: warning
        actions:
          - icon: "eye"
            label: "View"
            url: "/orders/1234"
          - icon: "edit"
            label: "Edit"
            url: "/orders/1234/edit"

      - orderId: "#1235"
        customer: "Jane Smith"
        product: "Hydrating Cream"
        amount: "$129.00"
        status:
          text: "Shipped"
          color: primary
        actions:
          - icon: "eye"
            label: "View"
            url: "/orders/1235"
          - icon: "edit"
            label: "Edit"
            url: "/orders/1235/edit"

      - orderId: "#1236"
        customer: "Mike Johnson"
        product: "Eye Cream"
        amount: "$79.00"
        status:
          text: "Delivered"
          color: success
        actions:
          - icon: "eye"
            label: "View"
            url: "/orders/1236"
          - icon: "edit"
            label: "Edit"
            url: "/orders/1236/edit"

  # Quick Actions
  - type: quick-actions
    title: "Quick Actions"
    actions:
      - label: "Add New Product"
        icon: "plus"
        url: "/products/new"
        color: primary
      - label: "View Reports"
        icon: "chart"
        url: "/reports"
        color: success
      - label: "Manage Users"
        icon: "users"
        url: "/users"
        color: warning
```

---

## 🎯 Complete Example: Luxury Skincare E-commerce

### Example 1: Landing Page (Complete)

```yaml
page: landing-page
layout: responsive

theme:
  colors:
    primary: "#d4af7a"        # Luxury gold
    secondary: "#2c2c2c"      # Dark elegant
    background: "#fafafa"
    text: "#333333"
    heading: "#1a1a1a"
  fonts:
    heading: "Playfair Display"
    body: "Inter"

sections:
  - hero:
      type: full-width
      background:
        type: image
        url: "https://images.unsplash.com/photo-skincare-luxury"
        overlay: 0.2
      content:
        alignment: center
        heading:
          text: "Radiance Redefined"
          size: "3xl"
        subheading:
          text: "Premium skincare backed by science"
          size: "lg"
        cta:
          text: "Shop Collection"
          action: "#products"
          style: primary

  - features:
      title: "Why Luna Luxe"
      subtitle: "Experience the difference"
      layout: grid-3-cols
      items:
        - icon: "leaf"
          title: "Natural Ingredients"
          description: "100% organic compounds sourced ethically"
        - icon: "microscope"
          title: "Science-Backed"
          description: "Clinically tested formulations"
        - icon: "heart"
          title: "Cruelty-Free"
          description: "Never tested on animals"

  - products:
      title: "Bestsellers"
      subtitle: "Our most-loved products"
      layout: grid-4-cols
      items:
        - image: "vitamin-c-serum.jpg"
          name: "Vitamin C Serum"
          price: 89.00
          rating: 4.8
          url: "/products/vitamin-c-serum"
        - image: "hydrating-cream.jpg"
          name: "Hydrating Cream"
          price: 129.00
          rating: 4.9
          url: "/products/hydrating-cream"
        - image: "eye-cream.jpg"
          name: "Eye Renewal Cream"
          price: 79.00
          rating: 4.7
          url: "/products/eye-cream"
        - image: "night-serum.jpg"
          name: "Night Repair Serum"
          price: 149.00
          rating: 5.0
          url: "/products/night-serum"

  - content:
      layout: image-left
      image:
        url: "brand-story.jpg"
        alt: "Luna Luxe laboratory"
      text:
        heading: "Our Story"
        body: |
          Founded in 2020, Luna Luxe was born from a simple belief:
          luxury skincare should be both effective and ethical.

          Every formula is crafted with the finest natural ingredients,
          enhanced by cutting-edge science, and tested for maximum efficacy.
        cta:
          text: "Learn More"
          url: "/about"

  - cta:
      background: gradient
      heading: "Ready to Glow?"
      subheading: "Join thousands of satisfied customers"
      button:
        text: "Start Your Journey"
        url: "/shop"
        size: large

  - footer:
      logo: "luna-luxe-logo.svg"
      copyright: "© 2026 Luna Luxe. All rights reserved."
      links:
        - text: "Privacy Policy"
          url: "/privacy"
        - text: "Terms of Service"
          url: "/terms"
        - text: "Contact Us"
          url: "/contact"
      social:
        - platform: "instagram"
          url: "https://instagram.com/lunaluxe"
        - platform: "facebook"
          url: "https://facebook.com/lunaluxe"
        - platform: "pinterest"
          url: "https://pinterest.com/lunaluxe"
```

---

## ✅ Spec Writing Checklist

Before generating, make sure you have:

- [ ] **Defined theme colors** (primary, secondary, background)
- [ ] **Chosen fonts** (heading and body)
- [ ] **All content written** (headings, descriptions, CTAs)
- [ ] **Image URLs or placeholders** ready
- [ ] **Checked YAML syntax** (proper indentation, colons, dashes)
- [ ] **Reviewed for consistency** (naming, spacing, terminology)
- [ ] **Tested required fields** (marked in template)

---

## 💡 Pro Tips

### 1. Start Simple
Don't try to perfect everything at once. Start with basic structure, generate, then iterate.

### 2. Use Consistent Naming
Keep section names, colors, and fonts consistent across all pages.

### 3. Leverage Placeholders
Use placeholder images first, replace with real assets later.

### 4. Test Responsive
Always check how your spec renders on mobile, tablet, desktop.

### 5. Reuse Components
Save successful sections as snippets for future projects.

---

## 🔧 Common Issues & Fixes

| Issue | Fix |
|-------|-----|
| YAML syntax error | Check indentation (use 2 spaces, not tabs) |
| Missing required field | Review template for required fields |
| Image not loading | Check URL is public and accessible |
| Colors not applying | Ensure hex codes start with # |
| Layout breaking | Verify section types match template |

---

**Template Version:** 1.0
**Last Updated:** 2026-02-06
**Compatible with:** Google Antigravity 2.0+
