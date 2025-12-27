# 🔗 URL Shortener Application

A simple and scalable **URL Shortener web application** built using **Node.js, Express, and MongoDB**.  
This project takes a long URL and generates a short, shareable link that redirects to the original URL when accessed.

---

## 📌 Features

- Generate short URLs from long URLs
- Redirect short links to the original URLs
- Persistent storage using MongoDB
- Clean RESTful backend API
- Beginner-friendly full-stack development concept

---

## 🛠 Tech Stack

- **Node.js** – JavaScript runtime
- **Express.js** – Web framework
- **MongoDB** – NoSQL database
- **Mongoose** – ODM for MongoDB
- **JavaScript** – Programming language

---

## 📁 Project Structure

url-shortner
├── controllers
├── models
├── routes
├── connect.js
├── index.js
├── package.json
├── package-lock.json
├── .gitignore
└── README.md

yaml
Copy code

---

## ⚙️ Installation & Setup

### Step 1: Clone the Repository
```bash
git clone https://github.com/manoharreddy44/url-shortner.git
cd url-shortner
Step 2: Install Dependencies
bash
Copy code
npm install
Step 3: Configure MongoDB
Make sure MongoDB is running locally or use MongoDB Atlas.
Update the MongoDB connection in your code if needed (e.g., in connect.js or index.js).

Example:

js
Copy code
mongoose.connect("mongodb://127.0.0.1:27017/url-shortener");
Step 4: Start the Server
bash
Copy code
npm start
Your server should now be running at:

arduino
Copy code
http://localhost:8000
▶️ API Usage
➕ Create Short URL
Endpoint

bash
Copy code
POST /url
Request Body

json
Copy code
{
  "url": "https://www.example.com"
}
Response

json
Copy code
{
  "shortId": "abcd12"
}
🔁 Redirect to Long URL
Access the shortened ID:

bash
Copy code
GET /abcd12
This will redirect to the original long URL.

🧠 How It Works
User sends a long URL via POST /url

Server generates a unique identifier

URL and short ID are saved in MongoDB

Server returns the short link

Visiting the short link redirects to the original URL

📌 Deployment
You can host this backend on services like Render, Heroku, Vercel (serverless), or Railway after adding environment variables for MongoDB URI.

👤 Author
Manohar Reddy
🔗 GitHub: https://github.com/manoharreddy44/url-shortner
🔗 LinkedIn: https://www.linkedin.com/in/manohar-reddyk/

