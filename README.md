# Connect-server
Connect server mc lan-Wi-Fi to console 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Minecraft LAN Servers</title>
  <style>
    body { font-family: sans-serif; padding: 20px; background: #111; color: #eee; }
    input, button { margin: 5px; padding: 5px; }
    ul { list-style: none; padding: 0; }
    li { padding: 5px; border-bottom: 1px solid #333; }
  </style>
</head>
<body>
  <h1>Minecraft LAN Servers</h1>

  <ul id="server-list"></ul>

  <h2>Add Server</h2>
  <input id="name" placeholder="Server Name">
  <input id="ip" placeholder="IP">
  <input id="port" placeholder="Port">
  <button onclick="addServer()">Add</button>

  <script>
    // Initial server list
    let servers = [
      { name: "DonutsMP", ip: "192.168.1.10", port: 19132 },
      { name: "Test Server", ip: "192.168.1.11", port: 19132 },
    ];

    function renderServers() {
      const list = document.getElementById("server-list");
      list.innerHTML = "";
      servers.forEach((s, i) => {
        const li = document.createElement("li");
        li.textContent = `${s.name} - ${s.ip}:${s.port}`;
        list.appendChild(li);
      });
    }

    function addServer() {
      const name = document.getElementById("name").value;
      const ip = document.getElementById("ip").value;
      const port = document.getElementById("port").value;
      if (!name || !ip || !port) return alert("Fill all fields!");
      servers.push({ name, ip, port: parseInt(port) });
      document.getElementById("name").value = "";
      document.getElementById("ip").value = "";
      document.getElementById("port").value = "";
      renderServers();
    }

    renderServers();
  </script>
</body>
</html>
