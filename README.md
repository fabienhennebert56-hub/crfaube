<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Logistique Croix-Rouge (LIVE)</title>
    <style>
        :root { --cr-red: #cc0000; --cr-dark-bg: #1a1a1a; --cr-text: #f0f0f0; }
        body { background-color: var(--cr-dark-bg); color: var(--cr-text); font-family: sans-serif; padding: 20px; }
        .panel { background: #262626; padding: 20px; border-radius: 8px; border: 1px solid #404040; }
        table { width: 100%; border-collapse: collapse; margin-top: 10px; }
        th, td { padding: 10px; border-bottom: 1px solid #404040; text-align: left; }
        .btn { padding: 8px 15px; background-color: var(--cr-red); color: white; border: none; border-radius: 4px; cursor: pointer; }
        #status { color: #aaa; font-size: 0.8rem; margin-bottom: 10px; }
    </style>
</head>
<body>
    <div class="panel">
        <h1>Logistique Croix-Rouge</h1>
        <div id="status">Connexion au cloud...</div>
        <table id="main-table">
            <thead><tr><th>Conteneur</th><th>État</th><th>Actions</th></tr></thead>
            <tbody></tbody>
        </table>
        <button class="btn" onclick="addNew()">+ Ajouter un conteneur</button>
    </div>

    <script>
        // Lien de la base de données partagée
        const BIN_ID = "665f839fe41b4d34e4053f3e";
        const API_URL = `https://api.jsonbin.io/v3/b/${BIN_ID}`;
        let data = [];

        async function syncWithCloud() {
            try {
                const response = await fetch(API_URL, {
                    headers: { 'X-Master-Key': '$2a$10$wU0u/L4y9N/yv5L.9.9sSe5gYJ9j.T4.g7.5u3QpG1zXz9t.9nZJ.' }
                });
                const json = await response.json();
                data = json.record;
                render();
                document.getElementById('status').textContent = "✔ Connecté - Synchronisé en direct";
            } catch (e) { document.getElementById('status').textContent = "⚠ Erreur de connexion"; }
        }

        async function updateCloud() {
            await fetch(API_URL, {
                method: 'PUT',
                headers: { 'Content-Type': 'application/json', 'X-Master-Key': '$2a$10$wU0u/L4y9N/yv5L.9.9sSe5gYJ9j.T4.g7.5u3QpG1zXz9t.9nZJ.' },
                body: JSON.stringify(data)
            });
            render();
        }

        function render() {
            const tbody = document.querySelector('tbody');
            tbody.innerHTML = data.map(c => `<tr><td>${c.name}</td><td>${c.status}</td><td><button class="btn" onclick="del('${c.id}')">Suppr</button></td></tr>`).join('');
        }

        function addNew() {
            const name = prompt("Nom du conteneur :");
            if(name) {
                data.push({ id: Date.now(), name, status: 'OK' });
                updateCloud();
            }
        }

        function del(id) {
            data = data.filter(c => c.id != id);
            updateCloud();
        }

        // Vérifier les changements toutes les 5 secondes
        setInterval(syncWithCloud, 5000);
        syncWithCloud();
    </script>
</body>
</html>
