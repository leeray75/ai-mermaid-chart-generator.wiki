# **AI-Powered Mermaid Chart Generator**

## **1. Project Overview**
The goal of this project is to create a web application where users can type a request in a chat interface, and the system will generate and render the corresponding Mermaid chart code. The application uses AI to interpret the user's request and generate the appropriate Mermaid code. The project is built with Next.js for the frontend, Node.js + Express for the backend, MongoDB for data persistence, and Docker for containerization.

---

## **2. Tech Stack**
- **Frontend/Backend**: Next.js (for the main app)
- **API Layer**: Node.js with Express (for AI and database communication)
- **Database**: MongoDB (to store chat history and AI responses)
- **AI Integration**: OpenAI API (via the `openai` npm package)
- **Chart Rendering**: Mermaid.js
- **Containerization**: Docker and Docker Compose
- **Version Control**: GitHub

---

## **3. Architecture**
1. **Frontend (Next.js)**:
   - Chat interface for user input.
   - Display rendered Mermaid charts.
   - Communicate with the Node.js API.

2. **Backend (Node.js + Express)**:
   - Handle API requests from the Next.js app.
   - Communicate with the OpenAI API to generate Mermaid code.
   - Store and retrieve chat history and AI responses in MongoDB.

3. **Database (MongoDB)**:
   - Store user chat history and AI-generated Mermaid code.

4. **AI Integration**:
   - Use OpenAI's GPT API to interpret user requests and generate Mermaid code.

5. **Mermaid.js**:
   - Render the generated Mermaid code into charts.

6. **Docker**:
   - Containerize the Next.js app, Node.js API, and MongoDB.
   - Use Docker Compose to orchestrate the containers.

---
## **4. Project Tree**
```
ai-mermaid-chart-generator/
│
├── nextjs-app/               # Next.js application
│   ├── pages/                # Next.js pages
│   ├── components/           # React components
│   ├── styles/               # CSS/SCSS files
│   ├── lib/                  # Utility functions
│   ├── public/               # Static assets
│   └── Dockerfile            # Dockerfile for Next.js app
│
├── nodejs-api/               # Node.js API
│   ├── src/                  # Source code
│   │   ├── routes/           # Express routes
│   │   ├── controllers/      # API controllers
│   │   ├── services/         # Business logic (e.g., AI integration)
│   │   └── config/           # Configuration files
│   ├── Dockerfile            # Dockerfile for Node.js API
│   └── package.json          # Node.js dependencies
│
├── docker-compose.yml        # Docker Compose configuration
├── README.md                 # Project documentation
└── .gitignore                # Git ignore file
```

## **4. Project Setup**

### **Step 1: Create GitHub Repository**
1. Create a new repository on GitHub (e.g., `ai-mermaid-chart-generator`).
2. Clone the repository locally:
   ```bash
   git clone https://github.com/<your-username>/ai-mermaid-chart-generator.git
   cd ai-mermaid-chart-generator
   ```

---

### **Step 2: Set Up Next.js App**
1. Create a new Next.js app inside the `nextjs-app` folder:
   ```bash
   npx create-next-app@latest nextjs-app
   cd nextjs-app
   ```
2. Organize the Next.js app structure:
   ```
   nextjs-app/
   ├── pages/                # Next.js pages
   │   ├── api/              # API routes (if needed)
   │   ├── index.js          # Home page
   │   └── _app.js          # Custom App component
   ├── components/           # React components
   │   ├── Chat.js          # Chat interface
   │   └── MermaidChart.js  # Mermaid chart renderer
   ├── styles/               # CSS/SCSS files
   │   └── globals.css      # Global styles
   ├── lib/                 # Utility functions
   │   └── api.js          # API client for Node.js backend
   ├── public/              # Static assets
   │   └── favicon.ico      # Favicon
   └── Dockerfile           # Dockerfile for Next.js app
   ```

3. Add Mermaid.js for chart rendering:
   ```bash
   npm install mermaid
   ```

4. Create a `Dockerfile` for the Next.js app:
   ```Dockerfile
   FROM node:18
   WORKDIR /app
   COPY package*.json ./
   RUN npm install
   COPY . .
   RUN npm run build
   CMD ["npm", "start"]
   ```

---

### **Step 3: Set Up Node.js API**
1. Create a new Node.js app inside the `nodejs-api` folder:
   ```bash
   mkdir nodejs-api
   cd nodejs-api
   npm init -y
   npm install express mongoose cors dotenv openai
   ```
2. Organize the Node.js app structure:
   ```
   nodejs-api/
   ├── src/                  # Source code
   │   ├── routes/           # Express routes
   │   │   └── api.js        # API routes
   │   ├── controllers/      # API controllers
   │   │   └── chat.js       # Chat controller
   │   ├── services/         # Business logic
   │   │   └── aiService.js  # AI integration
   │   └── config/           # Configuration files
   │       └── db.js         # MongoDB connection
   ├── Dockerfile            # Dockerfile for Node.js API
   └── package.json          # Node.js dependencies
   ```

3. Example `src/routes/api.js`:
   ```javascript
   const express = require('express');
   const chatController = require('../controllers/chat');
   const router = express.Router();

   router.post('/generate', chatController.generateMermaidCode);
   module.exports = router;
   ```

4. Example `src/controllers/chat.js`:
   ```javascript
   const aiService = require('../services/aiService');

   const generateMermaidCode = async (req, res) => {
     const { userInput } = req.body;
     const mermaidCode = await aiService.generateMermaidCode(userInput);
     res.json({ mermaidCode });
   };

   module.exports = { generateMermaidCode };
   ```

5. Example `src/services/aiService.js` (using the `openai` npm package):
   ```javascript
   const OpenAI = require('openai');

   const openai = new OpenAI({
     apiKey: process.env.OPENAI_API_KEY,
   });

   const generateMermaidCode = async (userInput) => {
     const response = await openai.chat.completions.create({
       model: 'gpt-4',
       messages: [
         { role: 'system', content: 'You are a helpful assistant that generates Mermaid code.' },
         { role: 'user', content: `Generate Mermaid code for: ${userInput}` },
       ],
     });
     return response.choices[0].message.content;
   };

   module.exports = { generateMermaidCode };
   ```

6. Create a `Dockerfile` for the Node.js API:
   ```Dockerfile
   FROM node:22
   WORKDIR /app
   COPY package*.json ./
   RUN npm install
   COPY . .
   CMD ["node", "src/index.js"]
   ```

---

### **Step 4: Set Up MongoDB**
1. Add MongoDB connection in `src/config/db.js`:
   ```javascript
   const mongoose = require('mongoose');

   const connectDB = async () => {
     try {
       await mongoose.connect(process.env.MONGO_URI, {
         useNewUrlParser: true,
         useUnifiedTopology: true,
       });
       console.log('MongoDB connected');
     } catch (err) {
       console.error('MongoDB connection error:', err);
     }
   };

   module.exports = connectDB;
   ```

---

### **Step 5: Docker Compose Setup**
1. Create a `docker-compose.yml` file in the root directory:
   ```yaml
   version: '3.8'
   services:
     frontend:
       build: ./nextjs-app
       ports:
         - '3000:3000'
       depends_on:
         - backend
     backend:
       build: ./nodejs-api
       ports:
         - '5000:5000'
       environment:
         - MONGO_URI=mongodb://mongo:27017/ai-mermaid
         - OPENAI_API_KEY=your_openai_api_key
       depends_on:
         - mongo
     mongo:
       image: mongo:latest
       ports:
         - '27017:27017'
       volumes:
         - mongo-data:/data/db
   volumes:
     mongo-data:
   ```

2. Run the app with Docker Compose:
   ```bash
   docker-compose up --build
   ```

---

### **Step 6: Push to GitHub**
1. Add all files to Git:
   ```bash
   git add .
   git commit -m "Initial commit: Project setup with OpenAI npm package and native fetch"
   git push origin main
   ```

---

## **5. Timeline**
| **Task**                     | **Duration** |
|-------------------------------|--------------|
| Set up GitHub repository      | 1 hour       |
| Set up Next.js app            | 6 hours      |
| Set up Node.js API            | 6 hours      |
| Integrate OpenAI API          | 4 hours      |
| Set up MongoDB                | 3 hours      |
| Dockerize apps                | 4 hours      |
| Testing and debugging         | 8 hours      |
| **Total**                     | **32 hours** |

---

## **6. Deliverables**
1. A fully functional Next.js app with a chat interface.
2. A Node.js API integrated with OpenAI and MongoDB.
3. Dockerized setup for the entire application.
4. GitHub repository with the complete codebase.

---

## **7. Future Enhancements**
1. Add user authentication.
2. Support multiple chart types (e.g., flowcharts, sequence diagrams).
3. Add a history panel to view past charts.
4. Deploy the app using a cloud provider (e.g., AWS, Vercel).

--- 

This project plan provides a clear roadmap for building the AI-Powered Mermaid Chart Generator.