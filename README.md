# 🏥 Medic-fayad

A clean, responsive medical website built with pure HTML, CSS, and JavaScript. Designed as a learning project to practice web design fundamentals, responsive layouts, and user-friendly UI patterns.

---

## 📋 Table of Contents

- [About](#about)
- [Features](#features)
- [Pages](#pages)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Technologies Used](#technologies-used)
- [Author](#author)

---

## About

Medic is a front-end medical website that showcases a clean healthcare interface. It includes sections for browsing doctors by specialty, booking appointments, donating, and logging in as either a patient or a doctor. The project focuses on learning responsive design and building a polished, user-friendly interface without any backend or framework.

---

## Features

- 🩺 **Doctor profiles** — Browse specialists including Neurologists, Medical Specialists, and Surgeons
- 📅 **Appointment booking** — Dedicated appointment page with a styled form
- 💊 **Donate page** — Support page for health-related contributions
- 🔐 **Dual login system** — Separate login pages for users and doctors
- 📱 **Responsive layout** — Adapts to different screen sizes
- 🧩 **Shared header** — Loaded dynamically via `fetch()` across all pages

---

## Pages

| File | Description |
|---|---|
| `index.html` | Homepage with welcome banner and featured doctor profiles |
| `more-doctor.html` | Extended doctor listing page |
| `appointment.html` | Appointment booking form |
| `donate.html` | Donation page |
| `user-login.html` | Patient login page |
| `doctor-login.html` | Doctor login page |
| `header.html` | Shared navigation header (loaded dynamically) |

---

## Project Structure

```
Medic-fayad/
├── index.html            # Homepage
├── more-doctor.html      # Full doctor listings
├── appointment.html      # Appointment booking
├── donate.html           # Donation page
├── user-login.html       # Patient login
├── doctor-login.html     # Doctor login
├── header.html           # Shared header component
├── style.css             # Main stylesheet
├── appointment.css       # Appointment page styles
├── doctor.css            # Doctor page styles
├── donate.css            # Donate page styles
├── user.css              # User login styles
└── image/                # Project images
```

---

## Getting Started

No build tools or dependencies required. Just clone and open in your browser.

```bash
git clone https://github.com/fxfayad/Medic-fayad.git
cd Medic-fayad
```

Then open `index.html` in your browser.

> **Note:** The shared header uses `fetch()` to load `header.html` dynamically. For this to work correctly, serve the files through a local server rather than opening them directly as files. You can use the VS Code Live Server extension, or run:
> ```bash
> npx serve .
> ```

---

## Technologies Used

- **HTML5** — Page structure and semantic markup
- **CSS3** — Styling, layout, and responsive design
- **JavaScript** — Dynamic header loading via the Fetch API

---

## Author

**fxfayad**

- GitHub: [@fxfayad](https://github.com/fxfayad)
- Repository: [Medic-fayad](https://github.com/fxfayad/Medic-fayad)

---

*This is a first project built for learning purposes. Contributions and feedback are welcome!*
