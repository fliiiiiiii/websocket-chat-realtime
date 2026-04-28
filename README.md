# 🚀 WebSocket Chat Real-Time Sederhana
## 📌 Deskripsi
Proyek ini merupakan implementasi sederhana WebSocket untuk membangun aplikasi chat real-time menggunakan Node.js. Aplikasi ini memungkinkan komunikasi dua arah (full-duplex) antara client dan server tanpa perlu melakukan refresh halaman.

Proyek ini dibuat sebagai bagian dari eksperimen untuk memahami cara kerja WebSocket dalam aplikasi berbasis web.

---

## ⚙️ Teknologi yang Digunakan
- Node.js
- WebSocket (`ws`)
- HTML, JavaScript

---

## 🚀 Cara Menjalankan

### 1. Clone Repository

```bash
git clone https://github.com/USERNAME/websocket-chat-realtime.git
cd websocket-chat-realtime
```
2. Install Dependencies
npm install

3. Jalankan Server
node server.js

4. Jalankan Client
Buka file client.html di browser
Buka di 2 tab
Kirim pesan antar tab

📸 Hasil Eksperimen
1. Server berjalan
   <img width="448" height="290" alt="Screenshot 2026-04-28 140837" src="https://github.com/user-attachments/assets/8c566e6c-c902-4658-8999-422f785d2eb4" />


2. Client Tab 1
<img width="525" height="288" alt="Screenshot 2026-04-28 141149" src="https://github.com/user-attachments/assets/2abfe609-c7dc-46b5-8ae2-72ae93b0ea4b" />


3. Client Tab 2
<img width="439" height="281" alt="Screenshot 2026-04-28 141343" src="https://github.com/user-attachments/assets/d4905ef3-1e63-4756-bfe5-388d046d7cc6" />


4. Console Browser
<img width="526" height="275" alt="Screenshot 2026-04-28 141633" src="https://github.com/user-attachments/assets/b6c2c4e8-adfd-4ded-91dc-fe7d69b7955e" />


🧠 Penjelasan

Aplikasi ini menggunakan WebSocket untuk menjaga koneksi tetap aktif antara client dan server. Ketika satu client mengirim pesan, server akan meneruskan pesan tersebut ke semua client yang terhubung secara real-time.

Hasil eksperimen menunjukkan bahwa komunikasi berlangsung tanpa delay yang signifikan dan tidak memerlukan refresh halaman, sehingga lebih efisien dibandingkan metode HTTP biasa.

📚 Referensi
1. https://developer.mozilla.org/en-US/docs/Web/API/WebSocket

2. https://websockets.spec.whatwg.org/

3. https://nodejs.org/
  
5. https://www.npmjs.com/package/ws

---

# ⚙️ 2. `package.json`
Buat file ini:

```json
{
  "name": "websocket-chat-realtime",
  "version": "1.0.0",
  "description": "Simple WebSocket real-time chat app",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "ws": "^8.0.0"
  }
}
```
🧠 3. server.js

```
const WebSocket = require("ws");

const wss = new WebSocket.Server({ port: 3000 });

wss.on("connection", ws => {
  console.log("Client terhubung");

  ws.on("message", message => {
    console.log("Pesan:", message.toString());

    wss.clients.forEach(client => {
      if (client.readyState === WebSocket.OPEN) {
        client.send(message.toString());
      }
    });
  });
  ws.on("close", () => {
    console.log("Client terputus");
  });
});
```
console.log("Server berjalan di ws://localhost:3000");

🌐 4. client.html
```html
<!DOCTYPE html>
<html>
<head>
  <title>WebSocket Chat</title>
</head>
<body>
  <h2>WebSocket Chat</h2>

  <input type="text" id="msg" placeholder="Ketik pesan...">
  <button onclick="kirim()">Kirim</button>

  <script>
    const ws = new WebSocket("ws://localhost:3000");

    ws.onmessage = (event) => {
      console.log("Pesan:", event.data);
    };

    function kirim() {
      const input = document.getElementById("msg").value;
      ws.send(input);
    }
  </script>
</body>
</html>
```

📂 5. Struktur Folder
```
websocket-chat-realtime/
├── server.js
├── client.html
├── package.json
├── README.md
├── preview.png
└── images/
    ├── server.png
    ├── client1.png
    ├── client2.png
    └── console.png
```
