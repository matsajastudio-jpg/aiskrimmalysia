<!DOCTYPE html>
<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aiskrim Malaysia By Ciknun | Kesegaran Sebenar</title>
    
    <meta property="og:title" content="Aiskrim Malaysia By Ciknun | Kesegaran Sebenar">
    <meta property="og:description" content="Pesan aiskrim kegemaran anda secara dalam talian dengan mudah. Pelbagai perisa menarik menanti anda!">
    <meta property="og:image" content="https://arleta.site/interactivelink/4191/AiskrimMalaysia_ByCiknun.jpg">
    <meta property="og:type" content="website">

    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800&family=Fredoka:wght@400;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    
    <style>
        body { font-family: 'Inter', sans-serif; scroll-behavior: smooth; }
        .font-header { font-family: 'Fredoka', sans-serif; }
        
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #fdf2f8; }
        ::-webkit-scrollbar-thumb { background: #f472b6; border-radius: 10px; }
        
        .glass-effect {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(12px);
            border-top: 2px solid rgba(244, 114, 182, 0.2);
        }

        @keyframes pulse-green {
            0% { box-shadow: 0 0 0 0 rgba(34, 197, 94, 0.7); }
            70% { box-shadow: 0 0 0 10px rgba(34, 197, 94, 0); }
            100% { box-shadow: 0 0 0 0 rgba(34, 197, 94, 0); }
        }
        .animate-pulse-green { animation: pulse-green 2s infinite; }

        #map { height: 350px; width: 100%; border-radius: 1.5rem; }
        
        .admin-only { display: none; }
        body.is-admin .admin-only { display: block; }
        body.is-admin .user-only { display: none; }

        .qty-input:focus {
            background-color: #fff;
            border-color: #f472b6;
            box-shadow: 0 0 0 2px rgba(244, 114, 182, 0.2);
        }
    </style>
</head>
<body class="bg-pink-50 text-slate-800">

<header class="relative bg-gradient-to-br from-pink-500 to-rose-400 text-white pt-12 pb-24 px-6 rounded-b-[3rem] shadow-xl overflow-hidden">
    <button onclick="openLogin()" class="absolute top-4 right-4 z-50 bg-white/20 hover:bg-white/30 p-2 rounded-full backdrop-blur-sm transition-all border border-white/30">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z" />
        </svg>
    </button>

    <div class="absolute top-0 left-0 w-full h-full opacity-10 pointer-events-none">
        <svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg" class="w-full h-full">
            <path fill="#FFFFFF" d="M44.7,-76.4C58.3,-69.2,70.1,-58.5,78.5,-45.5C86.9,-32.5,91.9,-17.2,90.4,-2.6C88.9,12,80.9,25.9,71.1,37.6C61.3,49.3,49.7,58.8,36.8,66.8C23.9,74.8,9.7,81.3,-4.2,88.5C-18.1,95.8,-31.7,103.8,-43.8,100.9C-55.9,98,-66.5,84.2,-74.6,70.1C-82.7,56,-88.3,41.6,-91.3,26.9C-94.3,12.2,-94.7,-2.8,-90.6,-16.8C-86.5,-30.8,-77.9,-43.8,-66.6,-53.1C-55.3,-62.4,-41.3,-68.1,-28.1,-75.6C-14.9,-83.1,-2.5,-92.4,11.1,-91.3C24.7,-90.2,31.1,-83.6,44.7,-76.4Z" transform="translate(100 100)" />
        </svg>
    </div>

    <div class="max-w-4xl mx-auto relative z-10 text-center">
        <div class="inline-block bg-yellow-300 text-pink-900 px-6 py-2 rounded-full font-extrabold shadow-lg transform -rotate-2 mb-6 hover:rotate-0 transition-transform">
            BIASA RM1.00 | MINI RM0.50
        </div>
        <h1 class="font-header text-4xl md:text-6xl font-bold mb-4 drop-shadow-md">Aiskrim Malaysia By Ciknun</h1>
        <p class="text-lg md:text-xl opacity-90 font-light max-w-2xl mx-auto">
            Nikmati kemanisan nostalgia dalam setiap gigitan. Dibuat segar dengan kasih sayang.
        </p>
    </div>
</header>

<main class="max-w-6xl mx-auto px-4 -mt-12 mb-32 relative z-20">
    
    <section id="adminDashboard" class="admin-only bg-slate-900 text-white rounded-3xl p-6 md:p-8 shadow-2xl mb-8 border-4 border-yellow-400">
        <div class="flex flex-col md:flex-row justify-between items-center mb-6 gap-4">
            <div>
                <h2 class="font-header text-2xl font-bold text-yellow-400">🔒 Mod Admin</h2>
                <p class="text-slate-400 text-sm">Kemaskini baki stok untuk setiap perisa di bawah.</p>
            </div>
            <button onclick="logoutAdmin()" class="px-6 py-2 bg-red-500 hover:bg-red-600 rounded-xl font-bold text-sm transition-all">Log Keluar</button>
        </div>
        <div id="adminStockList" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
            <!-- Populated via JS -->
        </div>
        <div class="mt-8 flex justify-center">
            <button onclick="saveAllStock()" class="px-10 py-4 bg-green-500 hover:bg-green-600 rounded-2xl font-black text-xl shadow-lg transition-transform active:scale-95">
                SIMPAN SEMUA STOK
            </button>
        </div>
    </section>

    <div class="user-only">
        <section class="bg-white rounded-3xl p-6 md:p-8 shadow-2xl border border-pink-100 mb-8 transform transition hover:scale-[1.01]">
            <div class="flex items-center gap-3 mb-6">
                <span class="bg-pink-100 text-pink-600 w-10 h-10 rounded-full flex items-center justify-center font-bold">1</span>
                <h2 class="font-header text-2xl font-semibold text-pink-600">Pilih Jenis Aiskrim</h2>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                <label class="relative group cursor-pointer">
                    <input type="radio" name="ice_type" value="Biasa" checked class="peer hidden" onchange="updateCalculations()">
                    <div class="p-6 rounded-2xl border-2 border-slate-100 bg-slate-50 transition-all peer-checked:border-pink-500 peer-checked:bg-pink-50 group-hover:bg-white">
                        <div class="flex justify-between items-center">
                            <span class="text-xl font-bold">Saiz Biasa</span>
                            <span class="text-pink-600 font-extrabold">RM 1.00</span>
                        </div>
                        <p class="text-sm text-slate-500 mt-1">Saiz standard klasik</p>
                    </div>
                </label>
                <label class="relative group cursor-pointer">
                    <input type="radio" name="ice_type" value="Mini" class="peer hidden" onchange="updateCalculations()">
                    <div class="p-6 rounded-2xl border-2 border-slate-100 bg-slate-50 transition-all peer-checked:border-pink-500 peer-checked:bg-pink-50 group-hover:bg-white">
                        <div class="flex justify-between items-center">
                            <span class="text-xl font-bold">Saiz Mini</span>
                            <span class="text-pink-600 font-extrabold">RM 0.50</span>
                        </div>
                        <p class="text-sm text-slate-500 mt-1">Sesuai untuk kanak-kanak & majlis</p>
                    </div>
                </label>
            </div>
        </section>

        <section class="mb-12">
            <div class="flex items-center gap-3 mb-8 justify-center">
                <h2 class="font-header text-3xl font-bold text-slate-800">2️⃣ Pilih Perisa & Kuantiti</h2>
            </div>
            <p class="text-center text-slate-500 -mt-6 mb-8 text-sm italic">Taip terus jumlah yang ingin dipesan.</p>
            <div id="flavorGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
                <!-- Populated via JS -->
            </div>
        </section>

        <section class="bg-white rounded-3xl p-6 md:p-8 shadow-2xl border border-pink-100 mb-8">
            <div class="flex items-center gap-3 mb-6">
                <span class="bg-pink-100 text-pink-600 w-10 h-10 rounded-full flex items-center justify-center font-bold">3</span>
                <h2 class="font-header text-2xl font-semibold text-pink-600">Pilihan Extra</h2>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                <label class="flex items-center p-5 rounded-2xl bg-amber-50 border-2 border-amber-100 cursor-pointer transition-all hover:bg-amber-100">
                    <input type="checkbox" id="icebox" class="w-6 h-6 rounded text-amber-500 focus:ring-amber-500" onchange="updateCalculations()">
                    <div class="ml-4">
                        <span class="block font-bold text-slate-800">📦 Ice Box</span>
                        <span class="text-sm text-amber-700">RM10.00 (Kecil/Tahan Sejuk)</span>
                    </div>
                </label>
                <label class="flex items-center p-5 rounded-2xl bg-slate-50 border-2 border-slate-200 cursor-pointer transition-all hover:bg-slate-100">
                    <input type="checkbox" id="foil" class="w-6 h-6 rounded text-slate-600 focus:ring-slate-500" onchange="updateCalculations()">
                    <div class="ml-4">
                        <span class="block font-bold text-slate-800">🛍️ Aluminum Foil Bag</span>
                        <span class="text-sm text-slate-600">RM1.50 / bag</span>
                    </div>
                </label>
            </div>
        </section>

        <section class="bg-white rounded-3xl p-6 md:p-8 shadow-2xl border border-pink-100 mb-8">
            <div class="flex items-center gap-3 mb-6">
                <span class="bg-pink-100 text-pink-600 w-10 h-10 rounded-full flex items-center justify-center font-bold">4</span>
                <h2 class="font-header text-2xl font-semibold text-pink-600">Kaedah Pesanan</h2>
            </div>
            <div class="flex flex-col md:flex-row gap-4 mb-8">
                <button onclick="setMethod('COD')" id="btnCOD" class="flex-1 py-4 rounded-2xl border-2 border-pink-500 bg-pink-50 text-pink-600 font-bold transition-all">🚚 Delivery (COD)</button>
                <button onclick="setMethod('Pickup')" id="btnPickup" class="flex-1 py-4 rounded-2xl border-2 border-slate-100 bg-slate-50 text-slate-500 font-bold transition-all">🏠 Self-Pickup</button>
            </div>
            <div id="codSection">
                <div id="map" class="mb-6 shadow-inner border-4 border-white"></div>
                <div class="grid grid-cols-2 gap-4">
                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-100">
                        <span class="text-xs text-slate-400 uppercase font-bold">Jarak Estimasi</span>
                        <p id="distDisplay" class="text-xl font-bold">0.00 KM</p>
                    </div>
                    <div class="bg-pink-50 p-4 rounded-2xl border border-pink-100">
                        <span class="text-xs text-pink-400 uppercase font-bold">Caj Penghantaran</span>
                        <p id="feeDisplay" class="text-xl font-bold text-pink-600">RM 0.00</p>
                    </div>
                </div>
            </div>
            <div id="pickupSection" class="hidden">
                <div class="bg-green-50 p-6 rounded-2xl border border-green-100 text-center">
                    <p class="font-bold text-green-800">Lokasi: Seri Iskandar, Perak.</p>
                </div>
            </div>
        </section>

        <section class="bg-white rounded-3xl p-6 md:p-8 shadow-2xl border border-pink-100 mb-12">
            <div class="flex items-center gap-3 mb-6">
                <span class="bg-pink-100 text-pink-600 w-10 h-10 rounded-full flex items-center justify-center font-bold">5</span>
                <h2 class="font-header text-2xl font-semibold text-pink-600">Maklumat Anda</h2>
            </div>
            <div class="space-y-4">
                <input type="text" id="custName" placeholder="Nama Penuh" class="w-full p-4 bg-slate-50 border-2 border-slate-100 rounded-2xl focus:border-pink-500 outline-none">
                <textarea id="custAddress" rows="2" placeholder="Alamat Lengkap (Untuk COD)" class="w-full p-4 bg-slate-50 border-2 border-slate-100 rounded-2xl focus:border-pink-500 outline-none"></textarea>
            </div>
        </section>
    </div>
</main>

<div class="fixed bottom-0 left-0 right-0 z-[60] glass-effect p-4 md:p-5 shadow-[0_-10px_25px_-5px_rgba(0,0,0,0.1)]">
    <div class="max-w-6xl mx-auto flex flex-row items-center justify-between gap-4">
        <div class="flex flex-col">
            <span id="totalItemsDisplay" class="text-xs font-bold text-slate-500 uppercase tracking-wide">0 Batang</span>
            <div class="text-xl md:text-2xl font-black text-slate-900 leading-none">
                Jumlah: <span class="text-pink-600" id="grandTotalDisplay">RM 0.00</span>
            </div>
        </div>
        <button onclick="handleSubmit()" class="px-8 py-3 bg-green-500 hover:bg-green-600 text-white rounded-full font-bold text-base flex items-center justify-center gap-2 transition-all animate-pulse-green active:scale-95 shadow-lg">
            <svg viewBox="0 0 24 24" class="w-5 h-5 fill-current"><path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.771-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.747-2.874-2.512-2.96-2.626-.088-.113-.716-.953-.716-1.819 0-.866.454-1.292.615-1.463.162-.171.353-.214.471-.214.117 0 .235.001.338.005.11.004.256-.042.401.306.145.348.496 1.214.539 1.301.043.086.072.186.014.3-.058.114-.087.186-.173.286-.087.1-.183.224-.26.3-.09.088-.184.183-.079.363.104.18.463.764.992 1.235.681.607 1.254.796 1.431.884.178.088.283.073.388-.048.105-.121.454-.528.575-.708.121-.18.243-.151.411-.087.168.064 1.066.502 1.25.594.183.093.305.139.35.215.045.076.045.441-.1.846z"/></svg>
            HANTAR
        </button>
    </div>
</div>

<div id="customAlert" class="fixed inset-0 z-[100] flex items-center justify-center p-4 bg-slate-900/60 opacity-0 pointer-events-none transition-all duration-300 backdrop-blur-sm">
    <div class="bg-white rounded-[2rem] p-8 max-w-sm w-full shadow-2xl transform scale-90 transition-all duration-300 text-center border-2 border-pink-100">
        <div id="alertIcon" class="text-5xl mb-4">⚠️</div>
        <h3 id="alertTitle" class="text-2xl font-bold mb-2">Perhatian</h3>
        <p id="alertMsg" class="text-slate-500 mb-6"></p>
        <button onclick="closeAlert()" class="w-full py-4 bg-pink-500 text-white rounded-2xl font-bold shadow-lg">Faham!</button>
    </div>
</div>

<div id="loginModal" class="fixed inset-0 z-[100] flex items-center justify-center p-4 bg-slate-900/60 opacity-0 pointer-events-none transition-all duration-300 backdrop-blur-sm">
    <div class="bg-white rounded-[2rem] p-8 max-w-sm w-full shadow-2xl transform scale-90 transition-all duration-300 text-center">
        <div class="text-5xl mb-4">🔐</div>
        <h3 class="text-2xl font-bold mb-2">Admin Login</h3>
        <input type="password" id="adminPass" class="w-full p-4 mb-4 bg-slate-100 border rounded-2xl text-center text-2xl tracking-widest outline-none focus:border-pink-500" placeholder="••••••">
        <div class="flex gap-2">
            <button onclick="closeLogin()" class="flex-1 py-4 bg-slate-200 rounded-2xl font-bold">Batal</button>
            <button onclick="checkAdminPass()" class="flex-1 py-4 bg-pink-500 text-white rounded-2xl font-bold">Masuk</button>
        </div>
    </div>
</div>

<script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import { getFirestore, doc, setDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    const appId = typeof __app_id !== 'undefined' ? __app_id : 'aiskrim-ciknun-default';
    const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {};
    
    const app = initializeApp(firebaseConfig);
    const db = getFirestore(app);
    const auth = getAuth(app);

    const flavors = [
        { id: "random", name: "Random Mix", emoji: "🎲" }, 
        { id: "choco", name: "Chocolate", emoji: "🍫" }, 
        { id: "choki", name: "Choki-Choki", emoji: "🥨" }, 
        { id: "keladi", name: "Keladi", emoji: "🍠" }, 
        { id: "jagung", name: "Jagung", emoji: "🌽" }, 
        { id: "bluemint", name: "Blue Mint", emoji: "❄️" }, 
        { id: "honeydew", name: "Honeydew", emoji: "🍈" }, 
        { id: "sarsi", name: "Sarsi", emoji: "🥤" }, 
        { id: "grapes", name: "Anggur", emoji: "🍇" }, 
        { id: "laici", name: "Laici", emoji: "🍒" }, 
        { id: "jambu", name: "Jambu Asam Boi", emoji: "🍏" }, 
        { id: "bandung", name: "Bandung", emoji: "🌹" }, 
        { id: "oren", name: "Oren", emoji: "🍊" }, 
        { id: "asam", name: "Asam Masin", emoji: "🧂" }
    ];

    let currentStock = {};
    let user = null;

    async function startAuth() {
        try {
            if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                await signInWithCustomToken(auth, __initial_auth_token);
            } else {
                await signInAnonymously(auth);
            }
        } catch (error) { console.error("Auth error:", error); }
    }

    onAuthStateChanged(auth, (u) => {
        user = u;
        if (user) initStockListener();
    });

    function initStockListener() {
        const stockDocRef = doc(db, 'artifacts', appId, 'public', 'data', 'inventory', 'stock');
        onSnapshot(stockDocRef, (docSnap) => {
            if (docSnap.exists()) {
                currentStock = docSnap.data();
            } else {
                flavors.forEach(f => currentStock[f.id] = 100);
            }
            renderFlavors();
            renderAdminStock();
        });
    }

    window.renderFlavors = function() {
        const grid = document.getElementById('flavorGrid');
        grid.innerHTML = '';
        flavors.forEach((f) => {
            const stockVal = currentStock[f.id] || 0;
            const isOutOfStock = stockVal <= 0;

            const card = document.createElement('div');
            card.className = `bg-white p-5 rounded-3xl shadow-lg border border-slate-100 flex flex-col gap-3 transition-all hover:shadow-xl ${isOutOfStock ? 'opacity-60 grayscale' : ''}`;
            card.innerHTML = `
                <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                        <span class="text-3xl">${f.emoji}</span>
                        <div>
                            <span class="block font-bold text-slate-700 leading-none">${f.name}</span>
                            <span class="text-[10px] font-bold uppercase tracking-wider ${isOutOfStock ? 'text-red-500' : 'text-green-500'}">
                                ${isOutOfStock ? 'HABIS STOK' : `STOK: ${stockVal}`}
                            </span>
                        </div>
                    </div>
                </div>
                <div class="flex items-center bg-slate-50 p-1 rounded-full border border-slate-200">
                    <button onclick="updateQty('${f.id}', -1)" class="w-10 h-10 rounded-full bg-white shadow-sm flex items-center justify-center font-bold text-pink-500 active:scale-90">-</button>
                    <input type="number" id="qty-${f.id}" value="0" min="0" max="${stockVal}"
                        oninput="validateManualInput('${f.id}')"
                        class="qty-input w-full text-center bg-transparent font-black text-slate-800 outline-none rounded-full py-1">
                    <button onclick="updateQty('${f.id}', 1)" class="w-10 h-10 rounded-full bg-white shadow-sm flex items-center justify-center font-bold text-pink-500 active:scale-90" ${isOutOfStock ? 'disabled opacity-30' : ''}>+</button>
                </div>
            `;
            grid.appendChild(card);
        });
        updateCalculations();
    };

    window.validateManualInput = function(flavorId) {
        const input = document.getElementById(`qty-${flavorId}`);
        const maxStock = parseInt(input.getAttribute('max')) || 0;
        let val = parseInt(input.value);

        if (isNaN(val) || val < 0) {
            input.value = 0;
        } else if (val > maxStock) {
            showAlert("Stok Terhad", `Maaf, baki stok ${maxStock} sahaja.`);
            input.value = maxStock;
        }
        updateCalculations();
    }

    window.renderAdminStock = function() {
        const list = document.getElementById('adminStockList');
        if (!list) return;
        list.innerHTML = '';
        flavors.forEach(f => {
            const stockVal = currentStock[f.id] || 0;
            const div = document.createElement('div');
            div.className = "bg-white/10 p-4 rounded-2xl flex items-center justify-between border border-white/10";
            div.innerHTML = `
                <span class="text-sm font-semibold">${f.emoji} ${f.name}</span>
                <input type="number" data-flavor="${f.id}" value="${stockVal}" class="admin-stock-input w-20 p-2 bg-slate-800 border border-slate-600 rounded-xl text-center font-bold text-white outline-none">
            `;
            list.appendChild(div);
        });
    }

    window.saveAllStock = async function() {
        const inputs = document.querySelectorAll('.admin-stock-input');
        const newData = {};
        inputs.forEach(inp => newData[inp.dataset.flavor] = parseInt(inp.value) || 0);
        try {
            await setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'inventory', 'stock'), newData);
            showAlert("Berjaya!", "Stok telah dikemaskini.", "✅");
        } catch (err) { showAlert("Ralat", "Gagal simpan stok."); }
    }

    startAuth();
</script>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script>
    let currentMethod = 'COD', distance = 0, codFee = 0;
    const bizCoords = [4.3644, 100.9855];
    let map, marker;

    window.onload = function() {
        map = L.map('map').setView(bizCoords, 15);
        L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png').addTo(map);
        marker = L.marker(bizCoords, { draggable: true }).addTo(map);
        marker.on('dragend', (e) => updateLocation(e.target.getLatLng()));
        map.on('click', (e) => { marker.setLatLng(e.latlng); updateLocation(e.latlng); });
    };

    function updateQty(flavorId, delta) {
        const input = document.getElementById(`qty-${flavorId}`);
        const maxStock = parseInt(input.getAttribute('max')) || 0;
        let val = (parseInt(input.value) || 0) + delta;
        if (val < 0) val = 0;
        if (val > maxStock) val = maxStock;
        input.value = val;
        updateCalculations();
    }

    function updateLocation(latlng) {
        const R = 6371;
        const dLat = (latlng.lat - bizCoords[0]) * Math.PI / 180;
        const dLon = (latlng.lng - bizCoords[1]) * Math.PI / 180;
        const a = Math.sin(dLat/2)**2 + Math.cos(bizCoords[0]*Math.PI/180)*Math.cos(latlng.lat*Math.PI/180)*Math.sin(dLon/2)**2;
        distance = R * (2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a)));
        codFee = distance <= 3 ? 3 : 3 + (distance - 3);
        document.getElementById('distDisplay').innerText = `${distance.toFixed(2)} KM`;
        document.getElementById('feeDisplay').innerText = `RM ${codFee.toFixed(2)}`;
        updateCalculations();
    }

    function updateCalculations() {
        let totalItems = 0;
        document.querySelectorAll('[id^="qty-"]').forEach(inp => totalItems += parseInt(inp.value) || 0);
        const iceType = document.querySelector('input[name="ice_type"]:checked').value;
        const price = iceType === 'Biasa' ? 1 : 0.5;
        let grandTotal = totalItems * price;
        if (currentMethod === 'COD') grandTotal += codFee;
        if (document.getElementById('foil').checked) grandTotal += 1.5;
        if (document.getElementById('icebox').checked) grandTotal += 10;
        document.getElementById('totalItemsDisplay').innerText = `${totalItems} Batang`;
        document.getElementById('grandTotalDisplay').innerText = `RM ${grandTotal.toFixed(2)}`;
    }

    function setMethod(m) {
        currentMethod = m;
        document.getElementById('codSection').classList.toggle('hidden', m !== 'COD');
        document.getElementById('pickupSection').classList.toggle('hidden', m === 'COD');
        document.getElementById('btnCOD').className = m === 'COD' ? "flex-1 py-4 rounded-2xl border-2 border-pink-500 bg-pink-50 text-pink-600 font-bold" : "flex-1 py-4 rounded-2xl border-2 border-slate-100 bg-slate-50 text-slate-500 font-bold";
        document.getElementById('btnPickup').className = m !== 'COD' ? "flex-1 py-4 rounded-2xl border-2 border-pink-500 bg-pink-50 text-pink-600 font-bold" : "flex-1 py-4 rounded-2xl border-2 border-slate-100 bg-slate-50 text-slate-500 font-bold";
        updateCalculations();
    }

    function showAlert(title, msg, icon = "⚠️") {
        document.getElementById('alertTitle').innerText = title;
        document.getElementById('alertMsg').innerText = msg;
        document.getElementById('alertIcon').innerText = icon;
        const modal = document.getElementById('customAlert');
        modal.classList.remove('opacity-0', 'pointer-events-none');
        modal.children[0].classList.remove('scale-90');
    }

    function closeAlert() {
        const modal = document.getElementById('customAlert');
        modal.classList.add('opacity-0', 'pointer-events-none');
        modal.children[0].classList.add('scale-90');
    }

    function openLogin() {
        const modal = document.getElementById('loginModal');
        modal.classList.remove('opacity-0', 'pointer-events-none');
        modal.children[0].classList.remove('scale-90');
    }

    function closeLogin() {
        const modal = document.getElementById('loginModal');
        modal.classList.add('opacity-0', 'pointer-events-none');
        modal.children[0].classList.add('scale-90');
    }

    function checkAdminPass() {
        if (document.getElementById('adminPass').value === '123456') {
            document.body.classList.add('is-admin');
            closeLogin();
        } else { showAlert("Gagal", "Katalaluan salah."); }
    }

    function logoutAdmin() { document.body.classList.remove('is-admin'); }

    function handleSubmit() {
        const name = document.getElementById('custName').value.trim();
        if (!name) return showAlert("Ops!", "Masukkan nama anda.");
        let items = [];
        document.querySelectorAll('[id^="qty-"]').forEach(inp => {
            if (parseInt(inp.value) > 0) items.push(`- ${inp.id.split('-')[1]}: ${inp.value}btg`);
        });
        if (items.length === 0) return showAlert("Kosong", "Sila pilih perisa.");
        let msg = `*AISKRIM MALAYSIA CIKNUN*\nNama: ${name}\nKaedah: ${currentMethod}\nItems:\n${items.join('\n')}\nTotal: ${document.getElementById('grandTotalDisplay').innerText}`;
        window.location.href = `https://wa.me/60167423409?text=${encodeURIComponent(msg)}`;
    }
</script>

</body>
</html>
