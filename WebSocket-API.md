```javascript
var ws = new WebSocket("localhost:12345/api/start")
ws.send(JSON.stringify({ action: "new", data: {name: "yourname" }});
// return { action: "init" }
// ถ้าคนครบ return { action: "render_base", data: { players: [{ name: "yourname, x: 11, y: 12, color: "0xfff" }] }}
```
