# 🧪 Compatibility Testing – Shoplane Website

## 📌 Test Case Table

| Test Case ID | Browser/Device        | Action                  | Expected Result              | Actual Result               | Status |
|--------------|-----------------------|-------------------------|------------------------------|-----------------------------|--------|
| CT01         | Chrome (Windows)      | Open homepage           | Layout consistent, links visible | Layout consistent       | ✅ Pass |
| CT02         | Firefox (Windows)     | Navigate to product page| Products load with images    | Images load correctly       | ✅ Pass |
| CT03         | Safari (iPhone)       | Open homepage           | Menu aligned, responsive layout | Menu overlap issue       | ❌ Fail |
| CT04         | Edge (Windows)        | Add item to cart        | Cart updates with item       | Cart updates correctly      | ✅ Pass |
| CT05         | Safari (iPad)         | Submit checkout form    | Success message displayed    | Success message displayed   | ✅ Pass |
| CT06         | Chrome (Android)      | Load product images     | Images visible and scaled    | Images visible              | ✅ Pass |
| CT07         | Firefox (Mac)         | Search for “Shoes”      | Results load correctly       | Results load correctly      | ✅ Pass |
| CT08         | Edge (Windows)        | Payment gateway         | Transaction completes smoothly | Occasional lag observed   | ❌ Fail |

---

## 🐞 Issues Observed
- **Safari (iOS):** Menu overlap due to CSS padding  
- **Edge:** Payment gateway lag  
- **Mobile:** Text scaling problems, overlapping content  

---


