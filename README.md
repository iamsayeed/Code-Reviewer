# AI Code Reviewer

An expert code reviewer application powered by Google's Gemini 2.0 Flash model. This tool allows developers to input code and receive detailed feedback on quality, best practices, performance, and security.

## 🚀 Features

- **Real-time Code Review**: Instant feedback using the advanced Gemini 2.0 Flash model.
- **Syntax Highlighting**: Beautiful code editing experience using `react-simple-code-editor` and `prismjs`.
- **Markdown Rendering**: Review results are displayed in formatted Markdown for readability.
- **Modern UI**: Clean and responsive interface built with React and Vite.

## 🛠️ Tech Stack

### Frontend
- **Framework**: React (Vite)
- **Styling**: CSS (Custom), PrismJS (Themes)
- **Dependencies**: 
  - `axios`: For API requests
  - `react-markdown`: For rendering AI responses
  - `react-simple-code-editor`: For the code input area
  - `highlight.js` & `rehype-highlight`: For syntax highlighting in reviews

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **AI Integration**: Google Generative AI SDK (`@google/generative-ai`)
- **Utilities**: `dotenv`, `cors`

## ⚙️ Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone <repository_url>
    cd Code-Reviewer
    ```

2.  **Setup Backend:**
    ```bash
    cd BackEnd
    npm install
    ```
    - Create a `.env` file in the `BackEnd` directory.
    - Add your Google Gemini API Key:
      ```env
      GOOGLE_GEMINI_KEY=your_api_key_here
      ```
    - Start the server:
      ```bash
      node server.js
      ```
    - The backend will run on `http://localhost:3000`.

3.  **Setup Frontend:**
    ```bash
    cd ../Frontend
    npm install
    ```
    - Start the development server:
      ```bash
      npm run dev
      ```
    - Open your browser to the URL shown in the terminal (usually `http://localhost:5173`).

## 📖 Usage

1.  Enter or paste your code snippet into the code editor on the left panel.
2.  Click the **"Review"** button.
3.  Read the detailed AI code review in the right panel.
