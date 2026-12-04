# FinLingvo

FinLingvo is an interactive financial literacy prototype. Learners explore a business city and practice everyday finance through short cases on banking, retail, business operations, and investing.

<details>
<summary>Project screenshot</summary>

![Preview](./screenshot.png)

</details>

## Tech Stack

![React](https://img.shields.io/badge/React-24283B?style=flat-square&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-24283B?style=flat-square&logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-24283B?style=flat-square&logo=javascript&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-24283B?style=flat-square&logo=css&logoColor=white)

## Features & Architecture

- Follow the learning path from the city map to a module, solve a case, and review the reasoning behind the answer.
- Track in-app capital, reputation, levels, and study streaks. Progress and preferences are saved in the current browser.
- Switch between Kyrgyz, Russian, and English, and between light and dark themes.
- `src/pages/` holds the learning screens, `src/data/mockData.js` defines sample missions, and `src/i18n/translations.js` holds interface translations. The sign-in flow is a browser-only simulation. Use sample details to try it.

## Installation & Run

Requires Node.js 20.19+ on the 20.x line or Node.js 22.12+ and npm.

```bash
git clone https://github.com/kuttubaj/finlingvo.git
cd finlingvo
npm ci
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). For a production preview, run `npm run build` followed by `npm run preview`.
