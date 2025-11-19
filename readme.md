# Gadget Store Landing Page

This is a responsive landing page for a **gadget / electronics store**, built with **HTML5** and **CSS3** only.  
It includes sections for:

- Hero (intro + call to action)
- About
- Product Categories
- Customer Reviews
- Contact
- Footer

The layout is responsive for **desktop, tablet, and mobile (down to 480px)**.

---

## Features

### 1. Header & Navigation
- Fixed header with:
  - Logo
  - Navigation links
  - “Cart” button
- Mobile menu using a **checkbox + toggle (hamburger icon)**
- Sidebar navigation appears on smaller screens (`max-width: 700px`)

### 2. Hero Section
- Gradient background: `linear-gradient(90deg, #0B132B, #1C2541)`
- Left side: headline, short description, and two CTAs:
  - **Shop Now**
  - **View Products**
- Right side: product/image illustration
- Buttons have hover effects with a sliding background using `span` and `overflow: hidden`.

### 3. About Section
- Two-column layout on larger screens:
  - Round image (gadget / brand image)
  - Text description about the store or brand
- On small screens (`max-width: 700px` or `480px`), layout changes to a **column**:
  - Image at the top
  - Text below
- Uses consistent typography with `Poppins` and `Rajdhani`.

### 4. Categories Section
- Highlight different product categories (e.g. Headphones, Phones, Laptops, Accessories, etc.)
- Each category is inside a **card/box** with:
  - Image
  - Heading
  - Button (e.g. “Add to Cart” or “View Category”)
- On mobile (`max-width: 480px`), each box:
  - Becomes **full width (100%)**
  - Has equal height for consistency
  - Image centered and scaled with `object-fit: contain`.

### 5. Review Section
- Customer reviews displayed in cards.
- Each review card includes:
  - Circular user avatar
  - Name
  - Short review text
- On mobile, review cards stack vertically for better readability.

### 6. Contact Section
- Dark background for contrast.
- Includes:
  - Heading
  - Contact info/details
  - Simple contact form with:
    - Name input
    - Email input
    - Message input (if added in HTML)
    - Submit button
- Inputs and button have hover/focus effects with box-shadow and transitions.

### 7. Footer
- Simple footer at the bottom with:
  - Copyright text
  - Social or useful links
- On mobile, footer content stacks vertically and is centered.

---

## Technologies Used

- **HTML5**
- **CSS3**
- **Google Fonts**:
  - `Poppins`
  - `Rajdhani`
- **Font Awesome** (optional, if you used icons for cart or social links)

---

## File Structure (Suggested)

```bash
project-folder/
│
├── index.html
├── style.css
└── /assets
    ├── img1.png
    ├── img2.png
    ├── logo.png
    └── ...
