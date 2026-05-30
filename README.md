<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NEXUS STORE - Premium Top Up</title>
    <!-- Font Google: Cinzel (Futuristik/Mewah) & Montserrat (Modern) -->
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@700&family=Montserrat:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-dark: #050505;
            --bg-card: #111111;
            --gold-primary: #D4AF37;
            --gold-light: #FEDC56;
            --gold-gradient: linear-gradient(135deg, #BF953F, #FCF6BA, #B38728, #FBF5B7, #AA8C2C);
            --text-white: #ffffff;
            --text-grey: #a0a0a0;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            outline: none;
        }

        body {
            background-color: var(--bg-dark);
            color: var(--text-white);
            font-family: 'Montserrat', sans-serif;
            overflow-x: hidden;
        }

        /* Background Effect */
        body::before {
            content: "";
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: 
                radial-gradient(circle at 20% 20%, rgba(212, 175, 55, 0.05), transparent 40%),
                radial-gradient(circle at 80% 80%, rgba(212, 175, 55, 0.05), transparent 40%);
            z-index: -1;
            pointer-events: none;
        }

        /* Header */
        header {
            padding: 25px 5%;
            text-align: center;
            border-bottom: 1px solid rgba(212, 175, 55, 0.2);
            background: rgba(5, 5, 5, 0.98);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .logo {
            font-family: 'Cinzel', serif; /* Font lebih tegas untuk NEXUS */
            font-size: 2.2rem;
            background: var(--gold-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            letter-spacing: 4px;
            text-transform: uppercase;
            text-shadow: 0px 0px 20px rgba(212, 175, 55, 0.3);
        }

        .tagline {
            font-size: 0.75rem;
            color: var(--gold-primary);
            letter-spacing: 2px;
            margin-top: 5px;
            text-transform: uppercase;
        }

        /* Container */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 40px 20px;
        }

        .section-title {
            text-align: center;
            margin-bottom: 40px;
        }

        .section-title h2 {
            font-family: 'Cinzel', serif;
            font-size: 2rem;
            color: var(--text-white);
            margin-bottom: 10px;
        }

        .divider {
            height: 2px;
            width: 60px;
            background: var(--gold-primary);
            margin: 0 auto;
        }

        /* Game Grid */
        .game-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(170px, 1fr));
            gap: 20px;
        }

        .game-card {
            background: var(--bg-card);
            border: 1px solid #222;
            border-radius: 4px;
            overflow: hidden;
            cursor: pointer;
            transition: all 0.4s ease;
            position: relative;
        }

        .game-card:hover {
            transform: translateY(-5px);
            border-color: var(--gold-primary);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
        }

        .game-img-wrapper {
            height: 130px;
            background: #1a1a1a;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3.5rem;
            border-bottom: 1px solid #222;
        }

        .game-info {
            padding: 15px;
            text-align: center;
        }

        .game-name {
            font-weight: 600;
            font-size: 0.95rem;
            color: var(--text-white);
            margin-bottom: 5px;
            letter-spacing: 0.5px;
        }

        .game-pub {
            font-size: 0.7rem;
            color: var(--gold-primary);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        /* Modal */
        .modal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0, 0, 0, 0.95);
            z-index: 1000;
            justify-content: center;
            align-items: center;
            padding: 20px;
            opacity: 0;
            transition: opacity 0.3s ease;
        }

        .modal.active { opacity: 1; }

        .modal-content {
            background: #0a0a0a;
            width: 100%;
            max-width: 480px;
            border: 1px solid var(--gold-primary);
            padding: 30px;
            position: relative;
            box-shadow: 0 0 60px rgba(212, 175, 55, 0.15);
            max-height: 90vh;
            overflow-y: auto;
            transform: scale(0.95);
            transition: transform 0.3s ease;
        }

        .modal.active .modal-content { transform: scale(1); }

        .close-modal {
            position: absolute;
            top: 15px; right: 20px;
            color: #666;
            font-size: 2rem;
            cursor: pointer;
            transition: 0.3s;
        }
        .close-modal:hover { color: var(--gold-primary); }

        /* Form Elements */
        .form-group { margin-bottom: 25px; }
        
        .label-title {
            display: block;
            font-family: 'Cinzel', serif;
            font-size: 1.1rem;
            color: var(--gold-primary);
            margin-bottom: 12px;
            border-left: 2px solid var(--gold-primary);
            padding-left: 10px;
        }

        .input-premium {
            width: 100%;
            padding: 15px;
            background: #050505;
            border: 1px solid #333;
            color: white;
            font-family: 'Montserrat', sans-serif;
            font-size: 0.95rem;
            transition: 0.3s;
        }

        .input-premium:focus {
            border-color: var(--gold-primary);
            box-shadow: 0 0 15px rgba(212, 175, 55, 0.1);
        }

        /* Item Grid */
        .item-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 12px;
        }

        .item-card {
            background: #0f0f0f;
            border: 1px solid #222;
            padding: 15px;
            cursor: pointer;
            transition: 0.3s;
            text-align: center;
        }

        .item-card:hover { border-color: #444; }

        .item-card.selected {
            border-color: var(--gold-primary);
            background: linear-gradient(135deg, rgba(212, 175, 55, 0.1), transparent);
            position: relative;
        }

        .item-card.selected::after {
            content: '✦';
            position: absolute;
            top: 5px; right: 8px;
            color: var(--gold-primary);
            font-size: 12px;
        }

        .item-amount {
            font-size: 1rem;
            font-weight: bold;
            color: var(--text-white);
            display: block;
            margin-bottom: 5px;
        }

        .item-price {
            font-size: 0.85rem;
            color: var(--text-grey);
        }

        /* Voucher */
        .voucher-wrap { display: flex; gap: 10px; }
        .btn-gold {
            background: var(--gold-gradient);
            border: none;
            color: #000;
            padding: 0 20px;
            font-weight: bold;
            cursor: pointer;
            transition: 0.3s;
        }
        .btn-gold:hover { filter: brightness(1.2); }
        .voucher-msg { font-size: 0.8rem; margin-top: 8px; display: none; }

        /* Checkout */
        .checkout-area {
            background: #080808;
            padding: 20px;
            border: 1px solid #222;
            margin-top: 20px;
        }

        .price-row {
            display: flex;
            justify-content: space-between;
            margin-bottom: 10px;
            font-size: 0.9rem;
            color: var(--text-grey);
        }

        .total-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 15px;
            padding-top: 15px;
            border-top: 1px solid #222;
        }

        .final-price {
            font-size: 1.4rem;
            font-weight: bold;
            background: var(--gold-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .btn-checkout {
            width: 100%;
            padding: 18px;
            margin-top: 20px;
            background: var(--gold-gradient);
            border: none;
            font-weight: bold;
            font-size: 1rem;
            letter-spacing: 2px;
            cursor: pointer;
            text-transform: uppercase;
            transition: 0.3s;
            font-family: 'Cinzel', serif;
        }

        .btn-checkout:hover {
            transform: scale(1.02);
            box-shadow: 0 0 25px rgba(212, 175, 55, 0.3);
        }

        footer {
            text-align: center;
            padding: 40px;
            color: #444;
            font-size: 0.8rem;
            border-top: 1px solid #111;
            margin-top: 50px;
        }

        @media (max-width: 600px) {
            .game-grid { grid-template-columns: repeat(2, 1fr); }
            .modal-content { padding: 20px; }
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">NEXUS STORE</div>
        <div class="tagline">The Future of Gaming Top Up</div>
    </header>

    <div class="container">
        <div class="section-title">
            <h2>Select Game</h2>
            <div class="divider"></div>
        </div>

        <div class="game-grid" id="gameGrid">
            <!-- Games Generated via JS -->
        </div>
    </div>

    <!-- Modal Order -->
    <div class="modal" id="orderModal">
        <div class="modal-content">
            <span class="close-modal" onclick="closeModal()">&times;</span>
            
            <h2 id="modalTitle" style="color:white; font-family:'Cinzel'; margin-bottom:5px;">Game Name</h2>
            <p style="color:#666; font-size:0.8rem; margin-bottom:25px;">Enter your details to proceed</p>

            <!-- 1. ID Input -->
            <div class="form-group">
                <label class="label-title">1. Account ID</label>
                <input type="text" id="userId" class="input-premium" placeholder="User ID / Server ID">
            </div>

            <!-- 2. Item Selection -->
            <div class="form-group">
                <label class="label-title">2. Select Nominal</label>
                <div class="item-grid" id="itemGrid">
                    <!-- Items Generated via JS -->
                </div>
            </div>

            <!-- 3. Voucher -->
            <div class="form-group">
                <label class="label-title">3. Promo Code</label>
                <div class="voucher-wrap">
                    <input type="text" id="voucherCode" class="input-premium" placeholder="Enter Code">
                    <button class="btn-gold" onclick="applyVoucher()">Apply</button>
                </div>
                <div id="voucherMsg" class="voucher-msg"></div>
            </div>

            <!-- 4. Checkout -->
            <div class="checkout-area">
                <div class="price-row">
                    <span>Normal Price</span>
                    <span id="normalPrice">Rp 0</span>
                </div>
                <div class="price-row" id="discountRow" style="display:none; color:var(--gold-light);">
                    <span>Discount (37%)</span>
                    <span id="discountAmount">- Rp 0</span>
                </div>
                
                <div class="total-row">
                    <span style="font-size:1.1rem; color:white;">Total Payment</span>
                    <span class="final-price" id="finalTotal">Rp 0</span>
                </div>

                <button class="btn-checkout" onclick="processOrder()">
                    Confirm Order
                </button>
            </div>
        </div>
    </div>

    <footer>
        &copy; 2026 NEXUS STORE. All Rights Reserved.<br>
        Premium Service | Secure Transaction
    </footer>

    <script>
        // --- KONFIGURASI ---
        const WA_NUMBER = "6285882382854";
        const PROMO_CODE = "AZFER.ID";
        
        // --- DATA GAMES ---
        const games = [
            { id: 'ff', name: 'Free Fire', pub: 'Garena', icon: '🔥', curr: 'Diamond', items: [{a:'5', p:1500},{a:'12', p:3500},{a:'50', p:7000},{a:'70', p:10000},{a:'140', p:20000},{a:'355', p:50000},{a:'720', p:100000}] },
            { id: 'ml', name: 'Mobile Legends', pub: 'Moonton', icon: '⚔️', curr: 'Diamond', items: [{a:'5', p:1500},{a:'12', p:3500},{a:'50', p:7500},{a:'100', p:15000},{a:'250', p:37000},{a:'500', p:73000}] },
            { id: 'ss', name: 'Super Sus', pub: 'PIKPOK', icon: '🕵️', curr: 'Gold', items: [{a:'60', p:15000},{a:'120', p:30000},{a:'300', p:75000},{a:'600', p:150000}] },
            { id: 'pubg', name: 'PUBG Mobile', pub: 'Tencent', icon: '🪖', curr: 'UC', items: [{a:'60', p:14000},{a:'325', p:75000},{a:'660', p:150000}] },
            { id: 'gi', name: 'Genshin Impact', pub: 'HoYoverse', icon: '✨', curr: 'Crystal', items: [{a:'60', p:16000},{a:'300', p:79000},{a:'980', p:249000}] },
            { id: 'valo', name: 'Valorant', pub: 'Riot', icon: '🎯', curr: 'VP', items: [{a:'125', p:15000},{a:'420', p:50000},{a:'700', p:80000}] },
            { id: 'roblox', name: 'Roblox', pub: 'Roblox Corp', icon: '🧱', curr: 'Robux', items: [{a:'80', p:15000},{a:'400', p:75000},{a:'800', p:150000}] },
            { id: 'hok', name: 'Honor of Kings', pub: 'Level Infinite', icon: '👑', curr: 'Tokens', items: [{a:'50', p:15000},{a:'100', p:30000},{a:'500', p:150000}] },
            { id: 'steam', name: 'Steam Wallet', pub: 'Valve', icon: '🎮', curr: 'IDR', items: [{a:'12k', p:14000},{a:'45k', p:50000},{a:'60k', p:65000},{a:'120k', p:125000}] }
        ];

        let selectedGame = null;
        let selectedItem = null;
        let discountActive = false;

        // Render Games
        function renderGames() {
            const grid = document.getElementById('gameGrid');
            grid.innerHTML = '';
            games.forEach(g => {
                const card = document.createElement('div');
                card.className = 'game-card';
                card.onclick = () => openModal(g);
                card.innerHTML = `
                    <div class="game-img-wrapper">${g.icon}</div>
                    <div class="game-info">
                        <div class="game-name">${g.name}</div>
                        <div class="game-pub">${g.pub}</div>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        // Modal Logic
        function openModal(game) {
            selectedGame = game;
            selectedItem = null;
            discountActive = false;
            
            document.getElementById('modalTitle').innerText = game.name;
            document.getElementById('userId').value = '';
            document.getElementById('voucherCode').value = '';
            document.getElementById('voucherMsg').style.display = 'none';
            document.getElementById('discountRow').style.display = 'none';
            
            updatePrice();

            const grid = document.getElementById('itemGrid');
            grid.innerHTML = '';
            game.items.forEach(item => {
                const div = document.createElement('div');
                div.className = 'item-card';
                div.onclick = () => selectItem(div, item);
                div.innerHTML = `
                    <span class="item-amount">${item.a} ${game.curr}</span>
                    <span class="item-price">Rp ${fmt(item.p)}</span>
                `;
                grid.appendChild(div);
            });

            const modal = document.getElementById('orderModal');
            modal.style.display = 'flex';
            setTimeout(() => modal.classList.add('active'), 10);
        }

        function closeModal() {
            const modal = document.getElementById('orderModal');
            modal.classList.remove('active');
            setTimeout(() => modal.style.display = 'none', 300);
        }

        function selectItem(el, item) {
            document.querySelectorAll('.item-card').forEach(c => c.classList.remove('selected'));
            el.classList.add('selected');
            selectedItem = item;
            updatePrice();
        }

        function applyVoucher() {
            const code = document.getElementById('voucherCode').value.trim().toUpperCase();
            const msg = document.getElementById('voucherMsg');
            
            if(!selectedItem) return alert("Please select an item first");

            if(code === PROMO_CODE) {
                discountActive = true;
                msg.innerText = "Code AZFER.ID Accepted. 37% Discount Applied.";
                msg.style.color = "#00ff88";
                msg.style.display = "block";
            } else {
                discountActive = false;
                msg.innerText = "Invalid Code.";
                msg.style.color = "red";
                msg.style.display = "block";
            }
            updatePrice();
        }

        function updatePrice() {
            if(!selectedItem) {
                document.getElementById('normalPrice').innerText = "Rp 0";
                document.getElementById('finalTotal').innerText = "Rp 0";
                return;
            }

            const price = selectedItem.p;
            document.getElementById('normalPrice').innerText = "Rp " + fmt(price);

            if(discountActive) {
                const disc = Math.round(price * 0.37);
                const final = price - disc;
                document.getElementById('discountRow').style.display = 'flex';
                document.getElementById('discountAmount').innerText = "- Rp " + fmt(disc);
                document.getElementById('finalTotal').innerText = "Rp " + fmt(final);
            } else {
                document.getElementById('discountRow').style.display = 'none';
                document.getElementById('finalTotal').innerText = "Rp " + fmt(price);
            }
        }

        function processOrder() {
            const uid = document.getElementById('userId').value;
            if(!uid || !selectedItem) return alert("Please complete all fields");

            const price = selectedItem.p;
            let final = price;
            let discText = "None";

            if(discountActive) {
                const disc = Math.round(price * 0.37);
                final = price - disc;
                discText = `37% (Rp ${fmt(disc)})`;
            }

            const msg = `
*NEXUS STORE ORDER* ⚡
---------------------------
🎮 Game: ${selectedGame.name}
👤 ID: ${uid}
💎 Item: ${selectedItem.a} ${selectedGame.curr}

💰 Price: Rp ${fmt(price)}
🏷️ Disc: ${discText}
✅ *TOTAL: Rp ${fmt(final)}*

Please process my order. Thank you.
            `.trim();

            window.open(`https://wa.me/${WA_NUMBER}?text=${encodeURIComponent(msg)}`, '_blank');
        }

        function fmt(num) {
            return new Intl.NumberFormat('id-ID').format(num);
        }

        window.onload = renderGames;
        
        // Close on outside click
        window.onclick = (e) => {
            if(e.target == document.getElementById('orderModal')) closeModal();
        }
    </script>
</body>
</html>
