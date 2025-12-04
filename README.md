<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Akdan Gaming Hub - Admin Panel Lengkap</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        :root {
            --primary-black: #0a0a0a;
            --secondary-black: #1a1a1a;
            --accent-red: #e63946;
            --accent-dark-red: #8b0000;
            --accent-gold: #ffd700;
            --accent-blue: #1e88e5;
            --accent-green: #4CAF50;
            --text-light: #f8f9fa;
            --text-gray: #adb5bd;
            --card-bg: rgba(30, 30, 30, 0.8);
        }
        
        body {
            background: linear-gradient(135deg, var(--primary-black), #2b2b2b);
            min-height: 100vh;
            color: var(--text-light);
            overflow-x: hidden;
            position: relative;
        }
        
        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: 
                radial-gradient(circle at 20% 30%, rgba(230, 57, 70, 0.15) 0%, transparent 40%),
                radial-gradient(circle at 80% 70%, rgba(139, 0, 0, 0.1) 0%, transparent 40%);
            z-index: -1;
        }
        
        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 20px;
        }
        
        /* Login Screen */
        #login-screen {
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: rgba(10, 10, 10, 0.95);
            backdrop-filter: blur(10px);
            padding: 20px;
        }
        
        .login-card {
            background: var(--secondary-black);
            border-radius: 12px;
            padding: 50px 40px;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
            width: 100%;
            max-width: 450px;
            text-align: center;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .logo-container {
            margin-bottom: 30px;
        }
        
        .linux-logo {
            width: 80px;
            height: 80px;
            margin: 0 auto 20px;
            background: linear-gradient(135deg, var(--accent-red), var(--accent-dark-red));
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 40px;
            color: white;
            box-shadow: 0 5px 15px rgba(230, 57, 70, 0.3);
        }
        
        .login-card h1 {
            font-size: 2.2rem;
            margin-bottom: 10px;
            background: linear-gradient(to right, var(--accent-red), var(--accent-gold));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        
        .login-card p {
            color: var(--text-gray);
            margin-bottom: 30px;
            font-size: 0.95rem;
        }
        
        .input-group {
            margin-bottom: 20px;
            text-align: left;
        }
        
        .input-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
            color: var(--text-light);
            font-size: 0.9rem;
        }
        
        .input-field {
            width: 100%;
            padding: 16px;
            border-radius: 8px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            background: rgba(255, 255, 255, 0.05);
            color: var(--text-light);
            font-size: 1rem;
            transition: all 0.3s;
        }
        
        .input-field:focus {
            outline: none;
            border-color: var(--accent-red);
            box-shadow: 0 0 0 2px rgba(230, 57, 70, 0.2);
        }
        
        .login-btn, .submit-btn, .search-btn, .spin-btn-modern, .penalty-btn, .action-btn {
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .login-btn {
            width: 100%;
            padding: 16px;
            background: linear-gradient(to right, var(--accent-red), var(--accent-dark-red));
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 1rem;
            font-weight: 600;
            margin-top: 10px;
        }
        
        .login-btn:hover, .submit-btn:hover, .search-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(230, 57, 70, 0.4);
        }
        
        .divider {
            display: flex;
            align-items: center;
            margin: 25px 0;
            color: var(--text-gray);
        }
        
        .divider::before, .divider::after {
            content: '';
            flex: 1;
            height: 1px;
            background: rgba(255, 255, 255, 0.1);
        }
        
        .divider span {
            padding: 0 15px;
            font-size: 0.9rem;
        }
        
        .guest-btn {
            width: 100%;
            padding: 16px;
            background: transparent;
            color: var(--text-light);
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 8px;
            font-size: 1rem;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .guest-btn:hover {
            background: rgba(255, 255, 255, 0.05);
            border-color: rgba(255, 255, 255, 0.3);
        }
        
        .footer-note {
            margin-top: 30px;
            font-size: 0.8rem;
            color: var(--text-gray);
        }
        
        /* Main Game Screen */
        #game-screen {
            display: none;
            min-height: 100vh;
        }
        
        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 30px;
            background: rgba(20, 20, 20, 0.9);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        /* Game Selector */
        .game-selector {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 25px;
            margin: 30px 0;
        }
        
        .game-card {
            background: var(--card-bg);
            border-radius: 16px;
            padding: 25px;
            text-align: center;
            cursor: pointer;
            transition: all 0.4s;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.05);
            position: relative;
            overflow: hidden;
        }
        
        .game-card:hover {
            transform: translateY(-10px);
            border-color: rgba(230, 57, 70, 0.3);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.5);
        }
        
        .game-icon {
            font-size: 3.5rem;
            margin-bottom: 20px;
            height: 90px;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s;
        }
        
        .game-card:hover .game-icon {
            transform: scale(1.2);
        }
        
        .game-card h3 {
            font-size: 1.6rem;
            margin-bottom: 10px;
            color: var(--text-light);
        }
        
        .game-card p {
            color: var(--text-gray);
            font-size: 0.9rem;
            line-height: 1.5;
            margin-bottom: 15px;
        }
        
        .game-difficulty {
            display: inline-block;
            padding: 4px 12px;
            background: rgba(230, 57, 70, 0.2);
            color: var(--accent-red);
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 500;
        }
        
        /* Game Area */
        .game-area {
            display: none;
            background: rgba(20, 20, 20, 0.9);
            border-radius: 20px;
            padding: 30px;
            margin-top: 20px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4);
        }
        
        .game-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 30px;
            padding-bottom: 20px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .back-btn {
            background: rgba(255, 255, 255, 0.05);
            color: white;
            border: 1px solid rgba(255, 255, 255, 0.1);
            padding: 12px 25px;
            border-radius: 10px;
            cursor: pointer;
            font-weight: 500;
            display: flex;
            align-items: center;
            gap: 8px;
            transition: all 0.3s;
        }
        
        .back-btn:hover {
            background: rgba(230, 57, 70, 0.2);
            border-color: var(--accent-red);
            color: var(--accent-red);
        }
        
        /* Game Content */
        .game-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-top: 30px;
        }
        
        @media (max-width: 900px) {
            .game-content {
                grid-template-columns: 1fr;
            }
        }
        
        /* Slot Machine Modern */
        .slot-machine-modern {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin: 40px 0;
        }
        
        .slot-reel-modern {
            width: 180px;
            height: 240px;
            background: linear-gradient(145deg, #1a1a1a, #0f0f0f);
            border-radius: 16px;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 5.5rem;
            color: var(--accent-gold);
            position: relative;
            overflow: hidden;
            box-shadow: 
                inset 0 0 20px rgba(0, 0, 0, 0.8),
                0 10px 20px rgba(0, 0, 0, 0.5);
            border: 2px solid rgba(255, 215, 0, 0.1);
        }
        
        .slot-controls-modern {
            text-align: center;
            margin-top: 40px;
        }
        
        .spin-btn-modern {
            background: linear-gradient(135deg, var(--accent-red), var(--accent-dark-red));
            color: white;
            border: none;
            padding: 20px 60px;
            font-size: 1.5rem;
            border-radius: 12px;
            font-weight: 700;
            box-shadow: 0 10px 20px rgba(230, 57, 70, 0.3);
            position: relative;
            overflow: hidden;
        }
        
        .spin-btn-modern:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 30px rgba(230, 57, 70, 0.5);
        }
        
        /* Admin Panel */
        #admin-panel {
            display: none;
            background: rgba(10, 10, 10, 0.95);
            border-radius: 16px;
            padding: 30px;
            margin-top: 30px;
            margin-bottom: 30px;
            border: 1px solid rgba(230, 57, 70, 0.3);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
        }
        
        .admin-tabs {
            display: flex;
            gap: 10px;
            margin-bottom: 30px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            padding-bottom: 15px;
            flex-wrap: wrap;
        }
        
        .admin-tab {
            padding: 12px 24px;
            background: rgba(255, 255, 255, 0.05);
            border: none;
            color: var(--text-light);
            border-radius: 8px;
            cursor: pointer;
            font-weight: 500;
            transition: all 0.3s;
        }
        
        .admin-tab:hover {
            background: rgba(230, 57, 70, 0.2);
        }
        
        .admin-tab.active {
            background: linear-gradient(135deg, var(--accent-red), var(--accent-dark-red));
            color: white;
        }
        
        /* Responsive */
        @media (max-width: 768px) {
            .header {
                flex-direction: column;
                gap: 20px;
                padding: 20px;
            }
            
            .game-selector {
                grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
            }
            
            .login-card {
                padding: 40px 25px;
            }
            
            .admin-tabs {
                overflow-x: auto;
                flex-wrap: nowrap;
            }
        }
    </style>
</head>
<body>
    <!-- Login Screen -->
    <div id="login-screen">
        <div class="login-card">
            <div class="logo-container">
                <div class="linux-logo">
                    <i class="fab fa-linux"></i>
                </div>
                <h1>Akdan Gaming Hub</h1>
                <p>Login untuk mengakses koleksi game premium</p>
            </div>
            
            <div class="input-group">
                <label for="email">Email</label>
                <input type="email" id="email" class="input-field" placeholder="Masukkan email Anda">
            </div>
            
            <div class="input-group">
                <label for="password">Password</label>
                <input type="password" id="password" class="input-field" placeholder="Masukkan password">
            </div>
            
            <button class="login-btn" id="login-button">
                <i class="fas fa-sign-in-alt"></i> Login
            </button>
            
            <div class="divider">
                <span>atau</span>
            </div>
            
            <button class="guest-btn" id="guest-button">
                <i class="fas fa-user-friends"></i> Login sebagai Guest
            </button>
            
            <div class="footer-note">
                Dengan login, Anda menyetujui syarat dan ketentuan kami.
            </div>
        </div>
    </div>
    
    <!-- Main Game Screen -->
    <div id="game-screen">
        <div class="header">
            <div class="logo">
                <div class="logo-icon">
                    <i class="fab fa-linux"></i>
                </div>
                <div class="logo-text">
                    <h1>Akdan Gaming Hub</h1>
                    <p>Multi-Game Platform</p>
                </div>
            </div>
            
            <div class="user-info">
                <div id="admin-badge" class="admin-badge" style="display: none;">
                    <i class="fas fa-crown"></i>
                    <span>Admin Mode</span>
                </div>
                
                <div class="user-details">
                    <div class="user-email" id="user-email"></div>
                    <div class="user-status" id="user-status">Online</div>
                </div>
                
                <button class="logout-btn" id="logout-button">
                    <i class="fas fa-sign-out-alt"></i> Logout
                </button>
            </div>
        </div>
        
        <div class="container">
            <!-- Developer Credit -->
            <div class="developer-credit" id="dev-credit">
                <i class="fab fa-linux" style="color: var(--accent-red); margin-right: 10px;"></i>
                Website ini dikembangkan oleh <strong>Akdan</strong> - Gaming Platform v3.0
                <i class="fab fa-linux" style="color: var(--accent-red); margin-left: 10px;"></i>
            </div>
            
            <!-- Admin Panel -->
            <div id="admin-panel">
                <div class="admin-tabs">
                    <button class="admin-tab active" data-tab="dashboard">Dashboard</button>
                    <button class="admin-tab" data-tab="players">Manajemen Pemain</button>
                    <button class="admin-tab" data-tab="security">Keamanan Sistem</button>
                    <button class="admin-tab" data-tab="games">Pengaturan Game</button>
                    <button class="admin-tab" data-tab="cheats">Cheat & Fitur</button>
                    <button class="admin-tab" data-tab="logs">Log Aktivitas</button>
                </div>
                
                <!-- Dashboard Tab -->
                <div id="dashboard-tab" class="tab-content active">
                    <h2 style="margin-bottom: 25px; color: var(--accent-gold);">Dashboard Admin</h2>
                    <p>Selamat datang di panel admin. Di sini Anda dapat mengelola seluruh sistem game.</p>
                </div>
                
                <!-- Players Management Tab -->
                <div id="players-tab" class="tab-content">
                    <h2 style="margin-bottom: 25px; color: var(--accent-gold);">Manajemen Pemain</h2>
                    <p>Fitur untuk melihat, menambah, mengedit, dan menghapus pemain.</p>
                </div>
                
                <!-- Security Settings Tab -->
                <div id="security-tab" class="tab-content">
                    <h2 style="margin-bottom: 25px; color: var(--accent-gold);">Keamanan Sistem</h2>
                    <p>Pengaturan keamanan akun, password, dan email.</p>
                </div>
                
                <!-- Game Settings Tab -->
                <div id="games-tab" class="tab-content">
                    <h2 style="margin-bottom: 25px; color: var(--accent-gold);">Pengaturan Game</h2>
                    <p>Atur tingkat kesulitan dan peluang kemenangan.</p>
                </div>
                
                <!-- Cheats & Features Tab -->
                <div id="cheats-tab" class="tab-content">
                    <h2 style="margin-bottom: 25px; color: var(--accent-gold);">Cheat & Fitur Admin</h2>
                    <p>Fitur cheat khusus untuk administrator.</p>
                </div>
                
                <!-- Logs Tab -->
                <div id="logs-tab" class="tab-content">
                    <h2 style="margin-bottom: 25px; color: var(--accent-gold);">Log Aktivitas Sistem</h2>
                    <p>Lihat log aktivitas pemain dan sistem.</p>
                </div>
            </div>
            
            <!-- Game Selector -->
            <div class="game-selector" id="game-selector">
                <div class="game-card" data-game="slot">
                    <div class="game-icon">🎰</div>
                    <h3>Slot Machine Pro</h3>
                    <p>Slot machine dengan jackpot progresif dan bot dengan analisis AI tingkat tinggi.</p>
                    <div class="game-difficulty">Sangat Sulit</div>
                </div>
                
                <div class="game-card" data-game="mahjong">
                    <div class="game-icon">🀄</div>
                    <h3>Mahjong Master</h3>
                    <p>Game mahjong dengan algoritma canggih dan bot yang telah memenangkan turnamen.</p>
                    <div class="game-difficulty">Extreme</div>
                </div>
                
                <div class="game-card" data-game="domino">
                    <div class="game-icon">🎴</div>
                    <h3>Domino AI</h3>
                    <p>Domino dengan bot yang mampu menghitung 10 langkah ke depan dalam permainan.</p>
                    <div class="game-difficulty">Sangat Sulit</div>
                </div>
                
                <div class="game-card" data-game="penalty">
                    <div class="game-icon">⚽</div>
                    <h3>Penalty Shootout</h3>
                    <p>Adu penalti melawan kiper AI dengan kemampuan membaca pola tendangan.</p>
                    <div class="game-difficulty">Sulit</div>
                </div>
                
                <div class="game-card" data-game="remi">
                    <div class="game-icon">🃏</div>
                    <h3>Remi Championship</h3>
                    <p>Game remi dengan bot yang memiliki tingkat kemenangan 95% melawan pemain profesional.</p>
                    <div class="game-difficulty">Extreme</div>
                </div>
            </div>
            
            <!-- Slot Game -->
            <div class="game-area" id="slot-game">
                <div class="game-header">
                    <button class="back-btn" id="back-button">
                        <i class="fas fa-arrow-left"></i> Kembali
                    </button>
                    <h2 class="game-title">Slot Machine Pro</h2>
                </div>
                
                <div class="slot-machine-modern">
                    <div class="slot-reel-modern">
                        <div class="reel-content" id="reel1">7️⃣</div>
                    </div>
                    <div class="slot-reel-modern">
                        <div class="reel-content" id="reel2">7️⃣</div>
                    </div>
                    <div class="slot-reel-modern">
                        <div class="reel-content" id="reel3">7️⃣</div>
                    </div>
                </div>
                
                <div class="slot-controls-modern">
                    <button class="spin-btn-modern" id="spin-button">
                        <i class="fas fa-redo"></i> PUTAR SLOT (100 KOIN)
                    </button>
                </div>
            </div>
            
            <!-- Game Result Modal -->
            <div class="game-result-modal" id="game-result-modal">
                <div class="result-content">
                    <div class="result-icon" id="result-icon">🎉</div>
                    <h2 id="result-title">MENANG BESAR!</h2>
                    <p id="result-message">Anda memenangkan 5000 koin!</p>
                    <button class="spin-btn-modern" id="close-result-button">
                        Lanjutkan Bermain
                    </button>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Game State
        let currentUser = null;
        let isAdmin = false;
        let isGuest = false;
        let currentGame = null;
        let playerCoins = 1000;
        let botCoins = 5000;
        let winStreak = 0;
        let jackpot = 50000;
        let linuxMode = false;
        
        // DOM Elements
        const loginScreen = document.getElementById('login-screen');
        const gameScreen = document.getElementById('game-screen');
        const loginButton = document.getElementById('login-button');
        const guestButton = document.getElementById('guest-button');
        const logoutButton = document.getElementById('logout-button');
        const backButton = document.getElementById('back-button');
        const spinButton = document.getElementById('spin-button');
        const closeResultButton = document.getElementById('close-result-button');
        const adminPanel = document.getElementById('admin-panel');
        const adminBadge = document.getElementById('admin-badge');
        const gameSelector = document.getElementById('game-selector');
        const gameAreas = document.querySelectorAll('.game-area');
        const gameCards = document.querySelectorAll('.game-card');
        const adminTabs = document.querySelectorAll('.admin-tab');
        const tabContents = document.querySelectorAll('.tab-content');
        
        // Login Functions
        function login() {
            const email = document.getElementById('email').value;
            const password = document.getElementById('password').value;
            
            if (!email || !password) {
                showMessage("Harap masukkan email dan password!");
                return;
            }
            
            // Check for admin
            if (email === "admin123@gmail.com" && password === "akdanadmin") {
                currentUser = email;
                isAdmin = true;
                isGuest = false;
                showMessage("Login admin berhasil! Mode cheat diaktifkan.", "success");
            } else {
                // Regular user login
                currentUser = email;
                isAdmin = false;
                isGuest = false;
                showMessage("Login berhasil! Selamat bermain.", "success");
            }
            
            initializeGame();
        }
        
        function loginAsGuest() {
            currentUser = "guest_" + Math.floor(Math.random() * 10000);
            isAdmin = false;
            isGuest = true;
            
            // Reduce coins for guest
            playerCoins = 500;
            
            showMessage("Login sebagai Guest berhasil! Koin terbatas.", "info");
            initializeGame();
        }
        
        function initializeGame() {
            // Hide login, show game
            loginScreen.style.display = 'none';
            gameScreen.style.display = 'block';
            
            // Set user info
            document.getElementById('user-email').textContent = currentUser;
            
            if (isGuest) {
                document.getElementById('user-status').textContent = "Guest Mode";
                document.getElementById('user-status').style.color = "#ff9800";
            }
            
            // Show admin badge if admin
            if (isAdmin) {
                adminBadge.style.display = 'flex';
                adminPanel.style.display = 'block';
            }
        }
        
        function logout() {
            currentUser = null;
            isAdmin = false;
            isGuest = false;
            
            gameScreen.style.display = 'none';
            loginScreen.style.display = 'flex';
            
            // Reset form
            document.getElementById('email').value = '';
            document.getElementById('password').value = '';
            
            // Hide all game areas
            gameAreas.forEach(area => {
                area.style.display = 'none';
            });
            
            // Show game selector
            gameSelector.style.display = 'grid';
            
            showMessage("Anda telah logout.", "info");
        }
        
        // Game Selection
        function selectGame(game) {
            // Hide all game areas
            gameAreas.forEach(area => {
                area.style.display = 'none';
            });
            
            // Hide game selector
            gameSelector.style.display = 'none';
            
            // Show selected game
            currentGame = game;
            document.getElementById(game + '-game').style.display = 'block';
            
            // Special difficulty message for non-admin
            if (!isAdmin && !isGuest) {
                showMessage(`Game ${game} memiliki tingkat kesulitan EXTREME. Bot sangat sulit dikalahkan!`, "warning");
            }
        }
        
        function backToMenu() {
            // Hide all game areas
            gameAreas.forEach(area => {
                area.style.display = 'none';
            });
            
            // Show game selector
            gameSelector.style.display = 'grid';
            currentGame = null;
        }
        
        // Slot Machine Game
        function spinSlot() {
            if (playerCoins < 100) {
                showMessage("Koin tidak cukup! Minimal taruhan 100 koin.", "error");
                return;
            }
            
            // Deduct coins
            playerCoins -= 100;
            
            // Animate reels
            animateReels();
            
            // Generate result after animation
            setTimeout(() => {
                const symbols = ['🍒', '🍋', '⭐', '7️⃣', '🔔', '🍉', '💎', '👑'];
                
                // For non-admin, make it harder to win
                let winChance = isAdmin ? 0.7 : (isGuest ? 0.4 : 0.3);
                
                let reel1, reel2, reel3;
                
                // Admin gets better chances
                if (isAdmin && Math.random() < 0.8) {
                    // Force at least 2 matching for admin
                    const winningSymbol = symbols[Math.floor(Math.random() * symbols.length)];
                    reel1 = winningSymbol;
                    reel2 = Math.random() < 0.7 ? winningSymbol : symbols[Math.floor(Math.random() * symbols.length)];
                    reel3 = Math.random() < 0.7 ? winningSymbol : symbols[Math.floor(Math.random() * symbols.length)];
                } else {
                    reel1 = symbols[Math.floor(Math.random() * symbols.length)];
                    reel2 = symbols[Math.floor(Math.random() * symbols.length)];
                    reel3 = symbols[Math.floor(Math.random() * symbols.length)];
                }
                
                document.getElementById('reel1').textContent = reel1;
                document.getElementById('reel2').textContent = reel2;
                document.getElementById('reel3').textContent = reel3;
                
                // Check for win
                let winAmount = 0;
                let resultTitle = "";
                let resultMessage = "";
                let resultIcon = "";
                
                if (reel1 === reel2 && reel2 === reel3) {
                    // Jackpot!
                    if (reel1 === '7️⃣') {
                        winAmount = jackpot;
                        resultTitle = "JACKPOT 7️⃣7️⃣7️⃣!";
                        resultMessage = `Anda memenangkan JACKPOT sebesar ${jackpot} koin!`;
                        resultIcon = "🏆";
                        jackpot = 50000; // Reset jackpot
                    } else if (reel1 === '💎') {
                        winAmount = 10000;
                        resultTitle = "DIAMOND BONUS!";
                        resultMessage = `3x 💎 - Anda memenangkan ${winAmount} koin!`;
                        resultIcon = "💎";
                    } else {
                        winAmount = 5000;
                        resultTitle = "MENANG BESAR!";
                        resultMessage = `3x ${reel1} - Anda memenangkan ${winAmount} koin!`;
                        resultIcon = "🎉";
                    }
                    winStreak++;
                } else if (reel1 === reel2 || reel1 === reel3 || reel2 === reel3) {
                    // Two matching
                    winAmount = 500;
                    resultTitle = "MENANG!";
                    resultMessage = `2 simbol cocok! Anda memenangkan ${winAmount} koin!`;
                    resultIcon = "💰";
                    winStreak++;
                } else {
                    // Loss
                    resultTitle = "COBA LAGI!";
                    resultMessage = "Tidak ada kombinasi yang menang. Coba lagi!";
                    resultIcon = "😢";
                    winStreak = 0;
                }
                
                // Award winnings
                if (winAmount > 0) {
                    playerCoins += winAmount;
                }
                
                // Show result modal for big wins
                if (winAmount >= 1000) {
                    showResultModal(resultTitle, resultMessage, resultIcon);
                } else if (winAmount > 0) {
                    showMessage(resultMessage, "success");
                }
                
            }, 2000);
        }
        
        function animateReels() {
            const symbols = ['🍒', '🍋', '⭐', '7️⃣', '🔔', '🍉', '💎', '👑'];
            const reels = ['reel1', 'reel2', 'reel3'];
            
            reels.forEach((reelId, index) => {
                const reel = document.getElementById(reelId);
                let spins = 0;
                const spinInterval = setInterval(() => {
                    reel.textContent = symbols[Math.floor(Math.random() * symbols.length)];
                    spins++;
                    
                    if (spins > 15 + (index * 5)) {
                        clearInterval(spinInterval);
                    }
                }, 80);
            });
        }
        
        // Admin Panel Functions
        function switchAdminTab(tabName) {
            // Hide all tab contents
            tabContents.forEach(tab => {
                tab.classList.remove('active');
            });
            
            // Show selected tab content
            document.getElementById(tabName + '-tab').classList.add('active');
            
            // Update tab buttons
            adminTabs.forEach(button => {
                button.classList.remove('active');
            });
            event.target.classList.add('active');
        }
        
        // UI Helper Functions
        function showMessage(text, type = "info") {
            // Create message element
            const message = document.createElement('div');
            message.textContent = text;
            message.style.position = 'fixed';
            message.style.top = '20px';
            message.style.right = '20px';
            message.style.padding = '15px 25px';
            message.style.borderRadius = '10px';
            message.style.fontWeight = '500';
            message.style.zIndex = '10000';
            message.style.boxShadow = '0 5px 15px rgba(0,0,0,0.3)';
            message.style.transition = 'all 0.3s';
            
            // Style based on type
            switch(type) {
                case 'success':
                    message.style.background = 'linear-gradient(135deg, #4CAF50, #2E7D32)';
                    message.style.color = 'white';
                    message.style.borderLeft = '5px solid #81C784';
                    break;
                case 'error':
                    message.style.background = 'linear-gradient(135deg, #f44336, #c62828)';
                    message.style.color = 'white';
                    message.style.borderLeft = '5px solid #ef9a9a';
                    break;
                case 'warning':
                    message.style.background = 'linear-gradient(135deg, #ff9800, #ef6c00)';
                    message.style.color = 'white';
                    message.style.borderLeft = '5px solid #ffcc80';
                    break;
                default:
                    message.style.background = 'linear-gradient(135deg, #2196F3, #1565C0)';
                    message.style.color = 'white';
                    message.style.borderLeft = '5px solid #90CAF9';
            }
            
            document.body.appendChild(message);
            
            // Remove after 3 seconds
            setTimeout(() => {
                message.style.opacity = '0';
                message.style.transform = 'translateX(100px)';
                
                setTimeout(() => {
                    if (message.parentNode) {
                        document.body.removeChild(message);
                    }
                }, 300);
            }, 3000);
        }
        
        function showResultModal(title, message, icon) {
            document.getElementById('result-title').textContent = title;
            document.getElementById('result-message').textContent = message;
            document.getElementById('result-icon').textContent = icon;
            document.getElementById('game-result-modal').style.display = 'flex';
        }
        
        function closeResultModal() {
            document.getElementById('game-result-modal').style.display = 'none';
        }
        
        // Event Listeners
        loginButton.addEventListener('click', login);
        guestButton.addEventListener('click', loginAsGuest);
        logoutButton.addEventListener('click', logout);
        backButton.addEventListener('click', backToMenu);
        spinButton.addEventListener('click', spinSlot);
        closeResultButton.addEventListener('click', closeResultModal);
        
        // Game card click events
        gameCards.forEach(card => {
            card.addEventListener('click', function() {
                const game = this.getAttribute('data-game');
                selectGame(game);
            });
        });
        
        // Admin tab click events
        adminTabs.forEach(tab => {
            tab.addEventListener('click', function() {
                const tabName = this.getAttribute('data-tab');
                switchAdminTab(tabName);
            });
        });
        
        // Enter key for login
        document.getElementById('password').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                login();
            }
        });
        
        // Initialize game
        document.addEventListener('DOMContentLoaded', function() {
            console.log("Akdan Gaming Hub v3.0 dimuat");
            console.log("Admin login: admin123@gmail.com / akdanadmin");
            console.log("Fitur: 5 game premium dengan bot AI canggih");
        });
    </script>
</body>
</html>
