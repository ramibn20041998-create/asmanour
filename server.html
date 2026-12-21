const express = require('express');
const http = require('http');
const { Server } = require('socket.io');

const app = express();
const server = http.createServer(app);
const io = new Server(server);

app.use(express.static('public'));

// يعيد سيرفرات STUN، ويضيف TURN إذا ضبطت المفاتيح في Render
app.get('/ice', async (req, res) => {
  const servers = [
    { urls: 'stun:stun.l.google.com:19302' },
    { urls: 'stun:stun1.l.google.com:19302' }
  ];
  const key = process.env.METERED_API_KEY;
  const appName = process.env.METERED_APP;
  if (key && appName) {
    try {
      const r = await fetch(`https://${appName}.metered.live/api/v1/turn/credentials?apiKey=${key}`);
      const t = await r.json();
      if (Array.isArray(t)) servers.push(...t);
    } catch (e) {}
  }
  res.json(servers);
});

io.on('connection', (socket) => {
  socket.on('join', (room) => {
    const clients = io.sockets.adapter.rooms.get(room);
    const n = clients ? clients.size : 0;
    if (n >= 2) { socket.emit('full'); return; }
    socket.join(room);
    socket.room = room;
    if (n === 1) socket.to(room).emit('ready');
  });
  socket.on('signal', (data) => socket.to(socket.room).emit('signal', data));
  socket.on('chat', (msg) => {
    if (typeof msg !== 'string' || !socket.room) return;
    socket.to(socket.room).emit('chat', msg.slice(0, 500));
  });
  socket.on('fx', (t) => {
    if (t === 'confetti' && socket.room) socket.to(socket.room).emit('fx', 'confetti');
  });
  socket.on('disconnect', () => socket.to(socket.room).emit('left'));
});

server.listen(process.env.PORT || 3000);
