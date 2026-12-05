# RouteWeaver — Smart Multi-Leg Railway Routing & PM Case Study

[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-UI-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Chart.js](https://img.shields.io/badge/Chart.js-Data_Viz-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)](https://www.chartjs.org/)

**RouteWeaver** bypasses Indian Railways ticket waitlists by discovering intelligent **multi-leg railway routes** with confirmed seat availability, paired with an interactive **Product Management Case Study** (`case-study.html`).

---

## How the Routing Engine Works (`app.js`)

To discover realistic intermediate transfer hubs without excessive detours, `getCorridorHubs()` applies two geometric filters across `stations.js`:

1. **Haversine Elliptic Corridor Constraint:**
   Candidate hubs must satisfy:
   $$d(\text{src}, \text{hub}) + d(\text{hub}, \text{dst}) \le k \cdot d(\text{src}, \text{dst}), \quad k = 1.15$$
2. **Directional Vector Projection:**
   Projects each candidate hub onto the source-to-destination vector and ensures it lies strictly along the forward route ($t \in [0.05, 0.95]$), ranking hubs closest to the midpoint.

---

## Project Contents

| File | Purpose |
| :--- | :--- |
| `index.html` | Interactive RouteWeaver web application |
| `app.js` | Haversine distance, elliptic corridor filtering & route ranking logic |
| `stations.js` | Indian Railways station coordinates & hub dataset |
| `style.css` | Custom responsive styling |
| `case-study.html` | Interactive Product Management Case Study (Tailwind CSS + Chart.js + Lucide Icons) |

---

## Run Locally

Open `index.html` (for the routing app) or `case-study.html` (for the PM case study) directly in any modern browser, or serve via a local static server:

```bash
npx serve .
```
