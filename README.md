# BloodConnect | Blood donor search and request management

[Mehedi Hasan Emon](https://github.com/mehedihasan53) · [Portfolio](https://mehedi-hasan-emon.vercel.app/) · [Case study](https://mehedi-hasan-emon.vercel.app/projects/blood-donation-platform) · [Live demo](https://snazzy-salamander-1be15f.netlify.app/) · [Express API](https://github.com/mehedihasan53/blood-donation-server)

BloodConnect helps people search by blood group and location. I built the React client around a shared request history so each user can see the actions relevant to their role.

![BloodConnect — donor search and registration on the homepage](https://raw.githubusercontent.com/mehedihasan53/portfolio_mehedi/4e9e7d5b0190d64f1a210e15dc622262a6eb29d5/public/images/projects/bloodconnect-ui.jpg)

## One request, three roles

- **Donors** create requests and follow their status in a personal dashboard.
- **Volunteers** help coordinate open requests and update their progress.
- **Administrators** manage users, roles and requests across the platform.

## How requests move through the app

A search starts with a district and upazila. The client sends filters to the API and displays matching results. A request starts as pending, moves to in progress and ends as completed or canceled. The status lets a volunteer see which requests still need attention.

## Implementation

- **Client** · React, Vite, React Router, Tailwind CSS and React Hook Form
- **Data and charts** · Axios for API requests and Recharts for dashboard summaries
- **Identity** · Firebase Authentication on the client and Firebase Admin in the server project
- **API** · Node.js, Express and MongoDB

## Local development

Install dependencies with `npm install` and start Vite with `npm run dev`. Use a development Firebase project and the [companion server](https://github.com/mehedihasan53/blood-donation-server) for authenticated workflows. Run `npm run lint` and `npm run build` before submitting changes.

Use fictional examples when exploring the demo. Do not submit real donor or patient information.
