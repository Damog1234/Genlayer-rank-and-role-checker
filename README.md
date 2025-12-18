# Genlayer-rank-and-role-checker
Just your username you will see your role and rank
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GenLayer Community Tracker</title>
    <script src="https://cdn.jsdelivr.net/npm/genlayer-js@latest/dist/index.bundle.js"></script>
    <style>
        body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; background: #0d1117; color: white; text-align: center; padding: 20px; }
        .container { background: #161b22; border: 1px solid #30363d; padding: 25px; border-radius: 12px; max-width: 400px; margin: auto; box-shadow: 0 8px 24px rgba(0,0,0,0.5); }
        h1 { color: #5865F2; margin-bottom: 8px; font-size: 1.5rem; }
        input { width: 90%; padding: 12px; margin: 15px 0; border-radius: 8px; border: 1px solid #30363d; background: #010409; color: white; font-size: 1rem; }
        button { background: #238636; color: white; border: none; padding: 12px; width: 100%; border-radius: 8px; font-weight: bold; cursor: pointer; font-size: 1rem; }
        .res-box { margin-top: 20px; padding: 15px; background: #0d1117; border-radius: 8px; display: none; text-align: left; border-left: 4px solid #5865F2; }
        #status { font-size: 0.8rem; color: #8b949e; margin-top: 15px; }
    </style>
</head>
<body>

<div class="container">
    <h1>🏆 Rank Checker</h1>
    <p style="color:#8b949e; font-size:0.9rem;">GenLayer Community Leaderboard</p>
    
    <input type="text" id="targetUser" placeholder="Discord Username (e.g. Wumpus)">
    <button onclick="checkStats()">Check My Rank</button>
    
    <div id="status">Ready to scan GenLayer Testnet</div>

    <div id="resBox" class="res-box">
        <p><strong>Level:</strong> <span id="valLvl" style="color:#5865F2"></span></p>
        <p><strong>Rank:</strong> <span id="valRnk" style="color:#5865F2"></span></p>
        <p><strong>Verified Role:</strong> <span id="valRol" style="color:#238636"></span></p>
    </div>
</div>

<script>
    // Configuration for the official GenLayer Server
    const ADDR = "0x5FbDB2315678afecb367f032d93F642f64180aa3";
    const GID = "1205139046522851408"; 

    async function checkStats() {
        const user = document.getElementById('targetUser').value;
        const status = document.getElementById('status');
        const box = document.getElementById('resBox');

        if(!user) return alert("Please enter a username!");

        status.innerText = "⏳ Querying GenLayer Intelligent Contract...";
        box.style.display = "none";

        try {
            const client = createClient({ chain: 'asimov-testnet' });
            
            // This reads the on-chain data verified by AI
            const response = await client.readContract({
                address: ADDR,
                functionName: 'get_stats',
                args: [user]
            });

            const data = JSON.parse(response);

            if(data.error) {
                status.innerText = "⚠️ User not synced yet. Try another name or contact admin.";
            } else {
                document.getElementById('valLvl').innerText = data.level;
                document.getElementById('valRnk').innerText = data.rank;
                document.getElementById('valRol').innerText = data.role;
                box.style.display = "block";
                status.innerText = "✅ Data verified by AI Consensus";
            }
        } catch (e) {
            status.innerText = "❌ Error connecting to network.";
            console.error(e);
        }
    }
</script>

</body>
</html>
