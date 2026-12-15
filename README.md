![Session 11 – Hospital Page: Contact Section and Footer](banner.jpg)

# Session 11 – Hospital Page: Contact Section and Footer

**The hospital page continued with a contact area and a full footer, all still on Flexbox.**

![HTML5](https://img.shields.io/badge/HTML5-1f2937?style=flat-square) ![CSS3](https://img.shields.io/badge/CSS3-1f2937?style=flat-square)

🔗 **Live demo:** [https://gaber111.github.io/Session-11/](https://gaber111.github.io/Session-11/)

## 📖 1. Project Overview

The second half of the hospital page: a contact section and a footer, plus the alignment work that comes with them.

This session is where `align-items` and the flex header layout get used properly, because a footer with several columns of links only looks right when the columns are aligned to the same baseline and the rows keep their spacing at every width.

## 📁 2. Project Structure

```text
📦 Session-11
 ┣ 📜 NOTES.pdf
 ┣ 📜 OUTPUT.pdf
 ┣ 📜 index.html
 ┣ 📂 css/
 ┃ ┗ 📜 style.css
 ┣ 📂 img/
 ┃ ┣ 📜 15.jpg
 ┃ ┣ 📜 20180521150848885.jpg
 ┃ ┣ 📜 57357-pic-2.jpg
 ┃ ┣ 📜 back.jpg
 ┃ ┣ 📜 beautiful-color-ui-gradients-backgrounds-virgin-america.png
 ┃ ┣ 📜 contact-us.gif
 ┃ ┣ 📜 egy9998811.jpg
 ┃ ┣ 📜 html-color-codes-color-tutorials-hero-00e10b1f.jpg
 ┃ ┗ 📜 images.png
```

### File Description

| File / Folder | Description |
| --- | --- |
| `NOTES.pdf` | Written notes for the session. |
| `OUTPUT.pdf` | Rendered output of the page. |
| `index.html` | Page markup. |
| `css/` | Stylesheets. |
| `img/` | Images used by the page. |

## 🛠️ 3. Concepts Used

### 3.1 A flex header row

The header keeps the logo on one side and the navigation on the other by making the header itself a flex container with space between the two ends.

| Tag / Property | Description |
| --- | --- |
| `display: flex` | The header becomes a row. |
| `justify-content: space-between` | Pushes the two ends apart. |

```css
.nav-home {
    background-color: #222;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 18px 40px;
}
```

### 3.2 Aligning items

`align-items` is what keeps the logo, the links and the icons on the same line inside their row.

| Tag / Property | Description |
| --- | --- |
| `align-items` | Vertical alignment inside a flex row. |
| `gap` | Even spacing between the items. |

```css
.nav-home {
    background-color: #222;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 18px 40px;
}
```

### 3.3 Footer columns

The footer is a row of link columns that wraps on narrow screens, so it becomes a stacked list on a phone.

| Tag / Property | Description |
| --- | --- |
| `flex-wrap` | Lets the footer columns stack. |
| `@media` | Changes the layout at the breakpoint. |

```css
/* mobile screens */
@media (max-width: 700px) {
    .nav-home {
        flex-direction: column;
        gap: 12px;
    }
```

### 3.4 Hover feedback

Links and buttons get a colour transition on hover so the page answers the pointer.

| Tag / Property | Description |
| --- | --- |
| `transition` | The animation between the two colours. |
| `:hover` | The pointer state. |

```css
.nav-home div a:hover {
    color: #2fa384;
}
```

## ✅ 4. What I Learned

- Building a footer that survives every width.
- What `align-items` changes that `justify-content` does not.
- Keeping a contact section readable next to the rest of the page.

## 🧰 5. Technologies

| Technology | Used for |
| --- | --- |
| HTML5 | Page structure |
| CSS3 | Flexbox, media queries, transitions |

## 🖼️ 6. Screenshots

| Desktop | Mobile |
| --- | --- |
| ![Desktop](screenshot.jpg) | ![Mobile](mobile.jpg) |

## ▶️ 7. How to Run

Open `index.html` in any modern browser — no install and no build step.

## 👤 Author

**Ahmed Gaber** — Computer Science Student

<p>
  <a href="https://github.com/gaber111"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-gaber111-181717?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/ahmed-gaber-0424bb344"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Ahmed%20Gaber-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:ahmed.kh.gaber@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-ahmed.kh.gaber%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

- GitHub: [github.com/gaber111](https://github.com/gaber111)
- LinkedIn: [ahmed-gaber-0424bb344](https://www.linkedin.com/in/ahmed-gaber-0424bb344)
- Email: [ahmed.kh.gaber@gmail.com](mailto:ahmed.kh.gaber@gmail.com)

---

*Course work for the Creativa Front-End track.*
