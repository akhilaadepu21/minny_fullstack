# Ethara - Platform

Ethara - Platform is a minimalist, high-performance workspace management tool designed for elite teams. It features real-time task management, attendance tracking, and role-based access control.

## 🚀 Architecture

The project is split into two main components:
- **Frontend**: Built with Next.js 15, React 19, and Tailwind CSS (Royal Amethyst Theme).
- **Backend**: Built with Express, TypeScript, and Prisma (PostgreSQL).

## 🛠️ Local Setup

### 1. Backend Setup
```bash
cd backend
npm install
# Create a .env file with your DATABASE_URL and JWT_SECRET
npx prisma generate
npm run dev
```

### 2. Frontend Setup
```bash
cd frontend
npm install
# Create a .env.local file with:
# NEXT_PUBLIC_API_URL=your_backend_url
npm run dev
```

## 🌍 Deployment

### Backend (Render/Railway)
1. Push the `backend` folder to your repository.
2. Connect your repository to Render.
3. Set the Root Directory to `backend`.
4. Add environment variables: `DATABASE_URL`, `JWT_SECRET`, and `PORT=5000`.

### Frontend (Vercel)
1. Push the `frontend` folder to your repository.
2. Connect your repository to Vercel.
3. Set the Root Directory to `frontend`.
4. **Important**: Add the environment variable `NEXT_PUBLIC_API_URL` pointing to your deployed backend URL.

## 📱 Features
- **Admin Console**: Manage members, assign tasks, and monitor performance.
- **Member Workspace**: View tasks, update status, and log work hours.
- **Design**: Premium "Royal Amethyst" aesthetic with dark mode support.

---
Built with ❤️ for a friend.
