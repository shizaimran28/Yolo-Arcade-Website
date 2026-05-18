# Yolo-Arcade-Website
YOLO Arcade - Full Stack E-Commerce Website | MERN (MongoDB, Express, React, Node.js) | JWT Auth | Cart &amp; Wishlist | Responsive UI with Tailwind CSS
Step-by-Step Commands
Step 1: Download Project
bash
git clone https://github.com/YOUR_USERNAME/yolo-arcade.git
cd yolo-arcade
Or download ZIP from GitHub and extract.

Step 2: Backend Setup (Terminal 1)
bash
cd backend
npm install
Create .env file in backend folder:

env
PORT=5000
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/database
JWT_SECRET=your_super_secret_key_here
CLIENT_URL=http://localhost:5173
bash
npm run dev
Expected output: Server running on port 5000

Step 3: Frontend Setup (Terminal 2 - New Window)
bash
cd frontend
npm install
npm run dev
Expected output: Local: http://localhost:5173

Step 4: Open Website
Go to: http://localhost:5173
