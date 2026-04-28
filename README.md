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

1. Clone Repository

bash
git clone https://github.com/USERNAME/websocket-chat-realtime.git
cd websocket-chat-realtime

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

2. Client Tab 1

3. Client Tab 2

4. Console Browser

🧠 Penjelasan

Aplikasi ini menggunakan WebSocket untuk menjaga koneksi tetap aktif antara client dan server. Ketika satu client mengirim pesan, server akan meneruskan pesan tersebut ke semua client yang terhubung secara real-time.

Hasil eksperimen menunjukkan bahwa komunikasi berlangsung tanpa delay yang signifikan dan tidak memerlukan refresh halaman, sehingga lebih efisien dibandingkan metode HTTP biasa.

📚 Referensi
https://developer.mozilla.org/en-US/docs/Web/API/WebSocket
https://websockets.spec.whatwg.org/
https://nodejs.org/
https://www.npmjs.com/package/ws
👨‍💻 Author

Nama: (Rafli Anugrah Ramadhan)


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
🧠 3. server.js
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

console.log("Server berjalan di ws://localhost:3000");
🌐 4. client.html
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
📂 5. Struktur Folder

Bikin seperti ini:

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
🖼️ 6. File Gambar

Masukin:

preview.png (yang aku bikinin tadi)
screenshot kamu:
server
client
console
