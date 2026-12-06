<div align="center">

<img src="assets/French-Restaurant-cover-rounded.png" alt="French Restaurant cover" width="100%" />

# French Restaurant

**Restaurant site in HTML, CSS and a little JavaScript: a full-screen hero whose "Learn More" button loads the story with Ajax, and a "Book a Visit" form for guests, time, date and payment.**

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-663399?style=for-the-badge&logo=css&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Ajax-0769AD?style=for-the-badge" alt="Ajax" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/restaurant"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/Resturant/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**French Restaurant** is a small front-end site from the early days of this profile. It has a **landing page** with a full-screen photo, a tagline and two calls to action, and a **booking page** with a reservation form. The **Learn More** button fetches the restaurant's story from a separate HTML file with **Ajax** and drops it into the page without a reload.

| | |
|---|---|
| 📄 **Pages** | `Home.html` (landing) · `Booking.html` (reservation form) · `learn.html` (fragment loaded by Ajax) |
| ⚡ **Ajax** | `XMLHttpRequest` loads `learn.html` into `#demo` on click |
| 📝 **Booking form** | Name (required), guests (0–50), time, date, payment method (6 options) |
| 📦 **Dependencies** | None: plain HTML, CSS and one script |

## 📸 Screenshots

**Home**, after pressing *Learn More* (the text under the photo is loaded with Ajax):

<p align="center">
  <img src="assets/home.png" alt="Landing page: French Restaurant hero over a night-time bistro photo, Learn More and Book A Visit buttons, and the Learn more text loaded below" width="100%" />
</p>

**Book a Visit:**

<p align="center">
  <img src="assets/booking.png" alt="Booking form on a translucent dark panel over a dinner-table photo, with username, number of persons, time, date and payment fields" width="100%" />
</p>

## 🔄 How It Works

```mermaid
flowchart LR
    A[Home.html] -- Learn More --> B["loadText()<br/>XMLHttpRequest GET learn.html"]
    B -- 200 OK --> C["#demo.innerHTML =<br/>learn.html"]
    A -- Book A Visit --> D[Booking.html]
    D -- Submit --> E["Browser checks the form<br/>reloads Booking.html"]
    D -- Return --> A
```

The booking form has no `action` and no back end. The browser checks the fields (`required`, `min`/`max`) and reloads the page with the payment choice in the URL, for example `Booking.html?payment=4`. Nothing is stored or sent anywhere.

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Markup** | HTML5 (two pages, one HTML fragment, a booking form with native inputs) |
| **Styling** | CSS3 (full-screen background photos, translucent nav bar and form) |
| **Scripting** | Vanilla JavaScript, Ajax with `XMLHttpRequest` (loads `learn.html` into the page) |

## 📁 Project Structure

```text
Resturant
├── Home.html          # landing page: nav bar, hero, Learn More / Book A Visit
├── learn.html         # "Learn more" fragment, loaded by Ajax
├── Booking.html       # reservation form
├── Script.js          # loadText(): XMLHttpRequest → #demo
├── Css/
│   ├── Style.css      # landing page
│   └── Style1.css     # booking page
└── Images/            # 1.jpg (landing), 2.jpg (booking)
```

## 🚀 Getting Started

```bash
git clone https://github.com/KhaledAshrafH/Resturant.git
cd Resturant
python3 -m http.server 8000
```

Then open <http://localhost:8000/Home.html>. Any static server works (for example VS Code's *Live Server*). Opening `Home.html` directly also works, except for *Learn More*.


## 📄 License

Distributed under the **Apache-2.0 License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
