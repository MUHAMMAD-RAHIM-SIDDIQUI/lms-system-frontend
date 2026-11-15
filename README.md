# SkillNest - Learning Management System (Frontend)

SkillNest is a full-stack learning management system where students can browse and buy courses, trainers can create courses and earn through them, and admins can manage the whole platform. This repository holds the frontend for the student and trainer panels.

**Live Demo:** https://lms-132.netlify.app/

## What it does

- **Student panel** - Browse courses, buy them through a secure Stripe checkout, and access purchased courses from a personal course library.
- **Trainer panel** - Create and manage courses, track sales and enrolled students, and onboard for payouts through Stripe Connect.
- **Admin panel** - Approve or reject trainers and courses, manage users, and monitor platform-wide revenue and transactions.
- **Authentication** - JWT authentication with role-based access control and OTP email verification.

## Tech Stack

React.js, Vite, Node.js, Express.js, MongoDB, Stripe Connect, JWT

## Run it locally

```bash
npm install
npm run dev
```

The frontend talks to the LMS backend, so make sure the backend is running and the API URL is set in the environment variables before you start.

## Author

**Muhammad Rahim Siddiqui** - MERN Stack Developer, Hyderabad, Pakistan

- Portfolio: https://portfolio-lsu49am5q-raheem-siddiqui-576s-projects.vercel.app/
- LinkedIn: https://www.linkedin.com/in/muhammad-rahim-siddiqui-4a539a3a0/
- GitHub: https://github.com/MUHAMMAD-RAHIM-SIDDIQUI
