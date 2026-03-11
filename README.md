```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Roblox Log Sender</title>

<style>

body{
    font-family: Arial, sans-serif;
    margin:0;
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;

    background-image: url("https://chatgpt.com/backend-api/estuary/content?id=file_00000000e7f47243b639165d02db10a8&ts=492559&p=fs&cid=1&sig=b50fdde7c0a383c45e76b92134fc47b50c80e512d8f8d3f71010e91bedbd81a9&v=0");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
}

/* dark overlay so the form is readable */
body::before{
    content:"";
    position:fixed;
    inset:0;
    background: rgba(0,0,0,0.55);
    backdrop-filter: blur(4px);
}

/* main form container */
.box{
    position:relative;
    background: rgba(20,20,20,0.75);
    backdrop-filter: blur(12px);
    padding:28px;
    width:380px;
    border-radius:16px;
    box-shadow:0 20px 45px rgba(0,0,0,0.6);
    color:white;
}

h2{
    text-align:center;
    margin-top:0;
    margin-bottom:10px;
}

label{
    display:block;
    margin-top:12px;
    font-size:14px;
}

input, textarea{
    width:100%;
    padding:10px;
    margin-top:5px;
    border:none;
    border-radius:8px;
    font-size:14px;
}

textarea{
    resize:vertical;
    min-height:70px;
}

button{
    width:100%;
    margin-top:18px;
    padding:12px;
    border:none;
    border-radius:8px;
    background:#3b82f6;
    color:white;
    font-size:15px;
    cursor:pointer;
    transition:0.2s;
}

button:hover{
    background:#2563eb;
    transform:scale(1.03);
}

#status{
    text-align:center;
    margin-top:10px;
    font-size:14px;
}

</style>
</head>

<body>

<div class="box">

<h2>Roblox Log Sender</h2>

<label>Roblox User</label>
<input id="robloxUser" placeholder="Username">

<label>Roblox ID</label>
<input id="robloxId" placeholder="User ID">

<label>Reason</label>
<textarea id="reason" placeholder="Reason for action"></textarea>

<label>Type</label>
<input id="type" placeholder="Ban / Kick / Warn">

<button onclick="sendLog()">Send Log</button>

<p id="status"></p>

</div>

<script>

async function sendLog(){

const robloxUser = document.getElementById("robloxUser").value;
const robloxId = document.getElementById("robloxId").value;
const reason = document.getElementById("reason").value;
const type = document.getElementById("type").value;

const webhook = "PUT_NEW_WEBHOOK_HERE";

const payload = {
username: "Roblox Logs",
embeds: [{
title: "Roblox Moderation Log",
color: 3447003,
fields:[
{name:"Roblox User", value: robloxUser || "N/A", inline:true},
{name:"Roblox ID", value: robloxId || "N/A", inline:true},
{name:"Type", value: type || "N/A", inline:true},
{name:"Reason", value: reason || "No reason provided"}
],
timestamp: new Date().toISOString()
}]
};

await fetch(webhook,{
method:"POST",
headers:{
"Content-Type":"application/json"
},
body:JSON.stringify(payload)
});

document.getElementById("status").innerText="Log sent to Discord.";
}

</script>

</body>
</html>
```
