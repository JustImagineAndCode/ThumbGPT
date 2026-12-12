THUMBGPT
AI-POWERED YOUTUBE THUMBNAIL GENERATOR
======================================

1. PROJECT OVERVIEW
-------------------
ThumbGPT is a full-stack web application that helps users generate custom,
attention-grabbing thumbnails for their content using Google's Gemini image
generation model.

Users can provide a title or topic, choose a visual style, aspect ratio and
color scheme, and optionally add extra prompt details. Generated thumbnails
are saved to the user's account so they can be viewed, downloaded, previewed
and deleted later.

Live Application:
https://thumb-gpt.vercel.app/

Backend Deployment:
https://thumbgpt-server.vercel.app/

GitHub Repository:
https://github.com/JustImagineAndCode/ThumbGPT


2. MAIN FEATURES
----------------
- User registration and login.
- Session-based authentication.
- AI thumbnail generation using the Gemini image model.
- Custom thumbnail title or topic.
- Optional additional prompt instructions.
- Multiple visual styles:
  * Bold & Graphic
  * Tech/Futuristic
  * Minimalist
  * Photorealistic
  * Illustrated
- Multiple aspect ratios, including 16:9, 1:1 and 9:16.
- Multiple color schemes, including vibrant, sunset, forest, neon,
  purple, monochrome, ocean and pastel.
- Personal generation history.
- View previously generated thumbnails.
- Download and preview generated thumbnails.
- Delete saved thumbnails.
- Cloud image storage using Cloudinary.


3. TECHNOLOGY STACK
-------------------
Frontend:
- React 19
- TypeScript
- Vite
- Tailwind CSS 4
- React Router
- Axios
- Motion
- Lenis smooth scrolling
- Lucide React
- React Hot Toast

Backend:
- Node.js
- TypeScript
- Express 5
- MongoDB
- Mongoose
- express-session
- connect-mongo
- bcrypt
- Google GenAI SDK
- Cloudinary
- CORS
- dotenv


4. PROJECT STRUCTURE
--------------------
ThumbGPT/
|
|-- frontend/
|   |-- public/
|   |-- src/
|   |   |-- components/
|   |   |-- config/
|   |   |-- context/
|   |   |-- pages/
|   |   |-- globals.css
|   |   |-- App.tsx
|   |   |-- main.tsx
|   |-- package.json
|   |-- vite.config.ts
|
|-- backend/
|   |-- configs/
|   |-- controllers/
|   |-- middlewares/
|   |-- models/
|   |-- routes/
|   |-- server.ts
|   |-- package.json
|
|-- .gitignore


5. HOW IT WORKS
---------------
1. A user creates an account or logs in.
2. The user opens the thumbnail generation page.
3. The user enters a title and optionally provides additional details.
4. The user selects a thumbnail style, aspect ratio and color scheme.
5. The frontend sends the generation request to the backend.
6. The backend checks the authenticated session and creates a thumbnail
   record in MongoDB.
7. The backend builds an image prompt and sends it to Google's Gemini
   image generation model.
8. The generated image is uploaded to Cloudinary.
9. The image URL and generation details are saved to MongoDB.
10. The frontend displays the generated thumbnail.
11. Users can revisit their generation history, preview, download or
    delete their saved thumbnails.


6. BACKEND API ROUTES
---------------------
Authentication:
POST   /api/auth/register
       Register a new user.

POST   /api/auth/login
       Log in an existing user.

GET    /api/auth/verify
       Verify the current authenticated session.

POST   /api/auth/logout
       Log out and destroy the current session.

Thumbnail:
POST   /api/thumbnail/generate
       Generate a thumbnail. Requires authentication.

DELETE /api/thumbnail/delete/:id
       Delete a thumbnail belonging to the authenticated user.

User:
GET    /api/user/thumbnails
       Retrieve the authenticated user's thumbnails.

GET    /api/user/thumbnail/:id
       Retrieve a specific thumbnail belonging to the user.


7. LOCAL SETUP
--------------
Requirements:
- Node.js and npm
- MongoDB database
- Google Gemini API key
- Cloudinary account and configured credentials

Clone the repository:

git clone https://github.com/JustImagineAndCode/ThumbGPT.git

Move into the project directory:

cd ThumbGPT


8. FRONTEND SETUP
-----------------
Open a terminal:

cd frontend
npm install

Create a .env file inside the frontend folder:

VITE_BASE_URL=http://localhost:3000

Start the frontend development server:

npm run dev

Vite will show the local development URL in the terminal
(usually http://localhost:5173).


9. BACKEND SETUP
----------------
Open another terminal:

cd backend
npm install

Create a .env file inside the backend folder with the following variables:

MONGODB_URI=your_mongodb_connection_string
GEMINI_API_KEY=your_google_gemini_api_key
SESSION_SECRET=your_session_secret
NODE_ENV=development
PORT=3000

Configure Cloudinary credentials for the Cloudinary SDK in the backend
environment/configuration before generating images. Do not commit API keys,
database credentials, session secrets or other private values to GitHub.

Start the backend:

npm run server

The backend runs on the port configured in PORT (3000 by default).


10. ENVIRONMENT VARIABLES
-------------------------
Frontend:
VITE_BASE_URL
The base URL of the backend API.

Backend:
MONGODB_URI
MongoDB connection string.

GEMINI_API_KEY
Google Gemini API key used for AI image generation.

SESSION_SECRET
Secret used to sign the Express session.

NODE_ENV
Application environment. Use production for deployment.

PORT
Port on which the backend server listens.

Cloudinary:
Configure the credentials required by your Cloudinary account and SDK.
Keep all credentials private.


11. DEPLOYMENT
--------------
Frontend:
The frontend is deployed on Vercel:
https://thumb-gpt.vercel.app/

Set VITE_BASE_URL in the frontend deployment environment to the deployed
backend URL.

Backend:
The backend is deployed on Vercel:
https://thumbgpt-server.vercel.app/

Set the required backend environment variables in the deployment platform.
For production, configure the session cookie and CORS settings to allow the
frontend domain and credentialed requests.

Database and image storage:
MongoDB stores user, session and thumbnail information.
Cloudinary stores the generated thumbnail images.


12. IMPORTANT NOTES
-------------------
- Thumbnail generation requires the user to be logged in.
- The backend uses session cookies; the frontend API client sends credentials.
- Never expose API keys or database credentials in frontend code.
- Add environment files to .gitignore.
- Ensure the deployed frontend URL is allowed by the backend CORS settings.
- Ensure production session cookies use HTTPS and the correct SameSite
  configuration.


13. AUTHOR
----------
GitHub:
https://github.com/JustImagineAndCode

Project:
ThumbGPT - AI Thumbnail Generator

Thank you for checking out ThumbGPT!
