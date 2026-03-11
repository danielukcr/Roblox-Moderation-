<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Roblox Log Sender</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: Arial, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      background-image: url("background.png");
      background-size: cover;
      background-position: center;
      background-repeat: no-repeat;
      overflow: hidden;
      position: relative;
    }

    body::before {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(
        135deg,
        rgba(10, 15, 30, 0.72),
        rgba(20, 20, 20, 0.58)
      );
      backdrop-filter: blur(4px);
    }

    .box {
      position: relative;
      z-index: 1;
      width: 420px;
      max-width: 92%;
      padding: 28px;
      border-radius: 18px;
      background: rgba(18, 18, 18, 0.72);
      backdrop-filter: blur(12px);
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.45);
      border: 1px solid rgba(255, 255, 255, 0.08);
      color: white;
    }

    h2 {
      text-align: center;
      margin: 0 0 18px 0;
      font-size: 26px;
      font-weight: bold;
    }

    .subtitle {
      text-align: center;
      margin-bottom: 18px;
      font-size: 13px;
      color: rgba(255, 255, 255, 0.72);
    }

    label {
      display: block;
      margin: 12px 0 6px;
      font-size: 14px;
      font-weight: 600;
    }

    input,
    textarea,
    select {
      width: 100%;
      padding: 12px;
      border: none;
      outline: none;
      border-radius: 10px;
      font-size: 14px;
      background: rgba(255, 255, 255, 0.92);
      color: #111;
    }

    textarea {
      min-height: 90px;
      resize: vertical;
    }

    button {
      width: 100%;
      margin-top: 18px;
      padding: 13px;
      border: none;
      border-radius: 10px;
      font-size: 15px;
      font-weight: bold;
      cursor: pointer;
      background: linear-gradient(135deg, #3b82f6, #2563eb);
      color: white;
      transition: transform 0.15s ease, opacity 0.15s ease;
    }

    button:hover {
      transform: translateY(-1px);
      opacity: 0.96;
    }

    #status {
      margin-top: 12px;
      text-align: center;
      font-size: 14px;
      color: white;
    }
  </style>
</head>
<body>
  <div class="box">
    <h2>Roblox Moderation</h2>
    <div class="subtitle">Send moderation logs to Discord</div>

    <label for="robloxUser">Roblox User</label>
    <input id="robloxUser" type="text" placeholder="Enter username" />

    <label for="robloxId">Roblox ID</label>
    <input id="robloxId" type="text" placeholder="Enter user ID" />

    <label for="type">Type</label>
    <input id="type" type="text" placeholder="Ban / Kick / Warn / Mute" />

    <label for="reason">Reason</label>
    <textarea id="reason" placeholder="Enter reason here"></textarea>

    <button onclick="sendLog()">Send Log</button>

    <div id="status"></div>
  </div>

  <script>
    async function sendLog() {
      const robloxUser = document.getElementById("robloxUser").value.trim();
      const robloxId = document.getElementById("robloxId").value.trim();
      const type = document.getElementById("type").value.trim();
      const reason = document.getElementById("reason").value.trim();
      const status = document.getElementById("status");

      const webhook = "https://discord.com/api/webhooks/1481192077130858520/IIoKN1UweCxmTwKPeAVhaMHUWOoGsHa0jnqgnW4MYl252p0HnB5AQuDLQiZtP-5bEqPD";

      if (!robloxUser || !robloxId || !type || !reason) {
        status.textContent = "Please fill in all fields.";
        return;
      }

      const payload = {
        username: "Roblox Logs",
        embeds: [
          {
            title: "Roblox Moderation Log",
            color: 3447003,
            fields: [
              { name: "Roblox User", value: robloxUser, inline: true },
              { name: "Roblox ID", value: robloxId, inline: true },
              { name: "Type", value: type, inline: true },
              { name: "Reason", value: reason, inline: false }
            ],
            timestamp: new Date().toISOString()
          }
        ]
      };

      try {
        const response = await fetch(webhook, {
          method: "POST",
          headers: {
            "Content-Type": "application/json"
          },
          body: JSON.stringify(payload)
        });

        if (response.ok) {
          status.textContent = "Log sent successfully.";
          document.getElementById("robloxUser").value = "";
          document.getElementById("robloxId").value = "";
          document.getElementById("type").value = "";
          document.getElementById("reason").value = "";
        } else {
          status.textContent = "Failed to send log.";
        }
      } catch (error) {
        status.textContent = "Error sending log.";
        console.error(error);
      }
    }
  </script>
</body>
</html>
