const express = require('express');
const http = require('http');
const { Server } = require('socket.io');

const app = express();
const server = http.createServer(app);
const io = new Server(server);

app.use(express.static('public'));

// الكود السري يُضبط في Render باسم ROOM_CODE (بدونه لا يدخل أحد)
const ROOM_CODE = (process.env.ROOM_CODE || '').trim();
const allowed = (code) => ROOM_CODE.length >= 12 && code === ROOM_CODE;

// يعيد سيرفرات STUN، ويضيف TURN إذا ضبطت المفاتيح في Render
app.get('/ice', async (req, res) => {
  let code = '';
  try { code = decodeURIComponent(req.get('x-room-code') || ''); } catch (e) {}
  if (!allowed(code)) return res.status(403).json([]);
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
    if (!allowed(room)) { socket.emit('denied'); return; }
    if (socket.room) return;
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
    const list = ['hearts', 'flowers', 'kiss', 'hug', 'stars', 'butterfly', 'miss', 'confetti'];
    if (list.includes(t) && socket.room) socket.to(socket.room).emit('fx', t);
  });
  socket.on('disconnect', () => socket.to(socket.room).emit('left'));
});

server.listen(process.env.PORT || 3000);
