# ZandOffice Website

**An interactive product website, in English and Portuguese, guided by a 3D robot.**

A project by **Aglaé Souza**, Computing student (Software Development) at Dublin Business School.

> **Status:** built and tested, not launched yet.
> **Source code:** private, because it belongs to a commercial product. This repository shows the project and how it was made.

![Home page](screenshots/01-home.png)

## The idea

[ZandOffice](https://github.com/aglaesouza/zandoffice-showcase) is a platform for managing a law practice. It needed a website that explains the product to people who have never seen it.

Most software websites are screenshots and long lists. Here the product's own assistant, a robot called Zandy, walks the visitor through the page, and his sand draws each subject.

## What I did

- Defined the purpose, the audience and the tone of the site, in two languages
- Made the robot the identity of the site, present in every section
- Rejected the first version, which looked too much like the product's own screens, and changed the direction
- Directed the interactions and refined them version by version: a smaller opening, no locked scrolling, clearer solutions and sand that answers the visitor
- Decided what the site may and may not say about the product, the company and the plans

## Tech stack

| Area | Technologies |
|---|---|
| **Languages** | TypeScript, JavaScript, HTML5, CSS3 |
| **3D and animation** | Three.js (WebGL), Canvas 2D |
| **Build** | Node.js, esbuild |
| **Testing** | Playwright |
| **Version control** | Git, GitHub |

## How it was made

```mermaid
flowchart LR
    P["Portuguese page"] --> B["Build scripts<br/>TypeScript, esbuild"]
    R["3D robot and sand<br/>TypeScript, Three.js"] --> B
    B --> S["Static website"]
    B --> E["English page"]
    S --> V["Any web host"]
    E --> V
```

- **One robot for the whole page:** a single 3D scene moves between sections, instead of loading a new one each time
- **Sand simulation:** thousands of grains form waves, icons and words, and react to the pointer and to clicks
- **One page to edit:** the English version is generated from the Portuguese one, and the build stops if a translated text no longer matches the page
- **No framework at runtime:** plain HTML, CSS and JavaScript, so it can be hosted anywhere
- **Privacy:** no cookies, no trackers, fonts served by the site itself, and a demo that runs only in the visitor's browser
- **Accessibility:** keyboard navigation, and a calmer version for people who ask their device for less motion

## Screens

All names and details below are invented examples.

### Solutions

The sand draws the subject of each tab.

![Solutions](screenshots/02-solutions.png)

### Features

Pick a feature and the robot flies to it, explains it and comes back.

![Features](screenshots/03-features.png)

### Live demo

Paste a message and the page picks out the name, phone, email and city.

![Live demo](screenshots/04-demo.png)

### A day with the product

The sky changes with the time of day, and the sun and the moon are made of sand.

![A day with the product](screenshots/05-day.png)

### Plans

Move the slider and the team grows.

![Plans](screenshots/06-plans.png)

### Your name in the sand

![Your name in the sand](screenshots/07-sand.png)

### Mobile

![Mobile](screenshots/08-mobile.png)

## Contact

[LinkedIn](https://www.linkedin.com/in/aglaesouza) · [GitHub](https://github.com/aglaesouza)

---

© 2026 Aglaé Souza. All rights reserved. See [LICENSE](LICENSE).
