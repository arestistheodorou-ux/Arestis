# Arestis AI Project Folder

```txt
arestis-ai/
│
├── index.html
├── style.css
├── app.js
├── manifest.json
├── README.md
│
├── assets/
│   ├── icon.png
│   ├── logo.png
│   └── background.jpg
│
├── modules/
│   ├── chat.js
│   ├── speech.js
│   ├── maps.js
│   ├── tasks.js
│   ├── architecture.js
│   └── ideas.js
│
├── netlify/
│   └── functions/
│       └── chat.js
│
├── .gitignore
├── package.json
└── netlify.toml
```

---

# index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Arestis AI</title>

    <link rel="stylesheet" href="style.css" />

    <link
        rel="stylesheet"
        href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
    />

    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
</head>
<body>

<div class="app">
    <aside class="nav">
        <h1>🏛️ Arestis AI</h1>

        <button onclick="setView('chat')">💬 Chat</button>
        <button onclick="setView('maps')">🗺️ Maps</button>
        <button onclick="setView('architecture')">🏠 Architecture</button>
        <button onclick="setView('tasks')">✅ Tasks</button>
    </aside>

    <main class="main-content">
        <header class="toolbar">
            <span id="viewTitle">Arestis AI</span>
        </header>

        <section id="viewContainer"></section>
    </main>
</div>

<script src="modules/chat.js"></script>
<script src="modules/maps.js"></script>
<script src="modules/tasks.js"></script>
<script src="modules/architecture.js"></script>
<script src="app.js"></script>

</body>
</html>
```

---

# style.css

```css
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #0a0a1a;
    color: white;
}

.app {
    display: flex;
    height: 100vh;
}

.nav {
    width: 260px;
    background: #161625;
    padding: 20px;
}

.nav button {
    display: block;
    width: 100%;
    margin-bottom: 10px;
    padding: 12px;
    border: none;
    border-radius: 12px;
    background: #2b6e9e;
    color: white;
    cursor: pointer;
}

.main-content {
    flex: 1;
}

.toolbar {
    padding: 16px;
    background: #111;
}

#viewContainer {
    padding: 20px;
}
```

---

# app.js

```js
const viewContainer = document.getElementById('viewContainer');

function setView(view) {

    document.getElementById('viewTitle').innerText = view;

    switch(view) {
        case 'chat':
            renderChat();
            break;

        case 'maps':
            renderMaps();
            break;

        case 'architecture':
            renderArchitecture();
            break;

        case 'tasks':
            renderTasks();
            break;
    }
}

setView('chat');
```

---

# modules/chat.js

```js
function renderChat() {

    viewContainer.innerHTML = `
        <h2>💬 AI Chat</h2>

        <div id="chatMessages"></div>

        <input id="chatInput" placeholder="Ask anything..." />

        <button onclick="sendMessage()">Send</button>
    `;
}

function sendMessage() {

    const input = document.getElementById('chatInput');

    const message = input.value;

    const chat = document.getElementById('chatMessages');

    chat.innerHTML += `<p><strong>You:</strong> ${message}</p>`;

    chat.innerHTML += `<p><strong>AI:</strong> Hello from Arestis AI</p>`;

    input.value = '';
}
```

---

# modules/maps.js

```js
function renderMaps() {

    viewContainer.innerHTML = `
        <h2>🗺️ Maps</h2>

        <div id="map" style="height:400px;"></div>
    `;

    setTimeout(() => {

        const map = L.map('map').setView([35.1856, 33.3823], 13);

        L.tileLayer(
            'https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',
            {
                attribution: '&copy; OpenStreetMap contributors'
            }
        ).addTo(map);

    }, 100);
}
```

---

# modules/tasks.js

```js
function renderTasks() {

    viewContainer.innerHTML = `
        <h2>✅ Tasks</h2>

        <ul>
            <li>Deploy app</li>
            <li>Add AI</li>
            <li>Add login system</li>
        </ul>
    `;
}
```

---

# modules/architecture.js

```js
function renderArchitecture() {

    viewContainer.innerHTML = `
        <h2>🏠 Architecture</h2>

        <p>Design buildings and floor plans.</p>
    `;
}
```

---

# manifest.json

```json
{
  "name": "Arestis AI",
  "short_name": "Arestis",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#0a0a1a",
  "theme_color": "#0a0a1a"
}
```

---

# netlify/functions/chat.js

```js
exports.handler = async function(event) {

    return {
        statusCode: 200,
        body: JSON.stringify({
            reply: 'Hello from Netlify AI Function'
        })
    };
};
```

---

# netlify.toml

```toml
[build]
  publish = "."
  functions = "netlify/functions"
```

---

# package.json

```json
{
  "name": "arestis-ai",
  "version": "1.0.0"
}
```

---

# README.md

```md
# Arestis AI

AI assistant app with:
- AI chat
- maps
- architecture tools
- Netlify deployment
- GitHub integration
```

---

# GitHub Upload Commands

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote ad