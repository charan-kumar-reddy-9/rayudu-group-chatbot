# Rayudu Group Virtual Assistant

A self-contained, single-file web chatbot (`index.html`) built with semantic HTML5, CSS3 custom properties, and Vanilla JavaScript for **Rayudu Group** (Anantapur, Andhra Pradesh). Designed with zero external libraries or backend dependencies, it can be dropped straight into a GitHub repository and published via **GitHub Pages**.

---

## 📁 Repository Structure

```text
rayudu-group-chatbot/
├── index.html      # Complete chatbot UI, styling, and keyword-matching engine
└── README.md       # Project documentation and code reference
```

---

## ⚙️ How the Code Works (`index.html`)

The application is organized into three integrated sections within `index.html`:

### 1. User Interface & Layout (HTML)
* **Header (`.chat-header`):** Displays the `RG` monogram avatar, assistant title (`Rayudu Group Assistant`), and tagline (*"Built for everyday life, inspired by tomorrow"*).
* **Message Feed (`#chatMessages`):** A scrollable container that initializes with a welcome message and dynamically appends `.message.bot` and `.message.user` bubbles.
* **Quick-Reply Bar (`.quick-replies`):** Five pre-configured `<button class="chip">` triggers (`Businesses`, `IT & RonoHub`, `Coal & Logistics`, `Careers`, `Contact`) wired to `sendQuickReply()`.
* **Input Form (`#chatForm`):** Captures free-text queries from `#userInput` and triggers message handling on submit.

### 2. Styling & Theme Variables (CSS)
* Uses CSS custom properties in `:root` (`--primary: #1e3a8a`, `--bg: #f1f5f9`, `--chat-bg: #ffffff`) for easy color customization.
* Centered responsive card layout (`max-width: 460px`, `height: 640px`) built with Flexbox so the message feed scrolls independently while the header and input bar stay fixed.

### 3. Conversational Engine (JavaScript)
* **`knowledgeBase` Array:** Stores 6 intent objects, each containing a `keywords` array and an HTML-formatted `reply` string covering:
  1. **Company Ecosystem:** Rayudu Group overview & all 6 verticals.
  2. **IT & RonoHub:** Web/app dev, cybersecurity, IT staffing, RonoHub, and RonoJobs.
  3. **Coal & Logistics:** Blacore.in and Ogin Logistics.
  4. **Lifestyle & Film:** Dazzlon skincare and film financing.
  5. **Careers:** Anantapur openings, RonoJobs (`ronojobs.com`), and `hello@rayudugroup.in`.
  6. **Contact & Location:** Lakshmi Kala Building, Srinagar Colony, Anantapur 515004, `+91 99857 22289`, and `rayudugroup.in`.
* **`getBotResponse(input)`:** Converts user input to lowercase and scans `knowledgeBase` using `.some()` to match any registered keyword. If no keyword matches, it returns a guided fallback prompt.
* **`handleUserMessage(text)` & `appendMessage(text, sender)`:** Renders the user's bubble immediately, waits `350ms` via `setTimeout` for a natural typing feel, renders the bot's reply, and auto-scrolls `#chatMessages` to the bottom.

---

## 🚀 Deploying on GitHub Pages

1. Create a new repository on GitHub (e.g., `rayudu-group-chatbot`).
2. Upload `index.html` and `README.md` to the root of the `main` branch.
3. Open **Settings** → **Pages** in your repository.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
5. Access your live chatbot at `https://<your-username>.github.io/<repository-name>/`.

---

## 🛠️ Customizing the Chatbot

* **Change Colors:** Update the CSS variables inside the `:root` block in `index.html` (e.g., change `--primary: #1e3a8a;` to match a different brand color).
* **Edit or Add Responses:** Modify existing objects or append new entries to the `knowledgeBase` array in `<script>`:

```javascript
{
  keywords: ["new", "keyword"],
  reply: "HTML-supported response text displayed in the chat bubble."
}
```

* **Add Quick-Reply Buttons:** Add another `<button class="chip" onclick="sendQuickReply('Your query')">Label</button>` inside `.quick-replies`.