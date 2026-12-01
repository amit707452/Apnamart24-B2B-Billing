<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Apnamart24 - B2B Wholesale Billing & GST POS</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- ZXing Auto Barcode Scanner Library (Cross-browser auto camera scan) -->
    <script src="https://unpkg.com/@zxing/library@0.21.3/umd/index.min.js"></script>
    <!-- QRCode.js for instant offline UPI QR generation -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            50: '#eef2ff',
                            100: '#e0e7ff',
                            500: '#6366f1',
                            600: '#4f46e5',
                            700: '#4338ca',
                            900: '#312e81',
                        },
                        accent: {
                            500: '#f59e0b',
                            600: '#d97706',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Custom scrollbar for sleek B2B dashboard look */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
        @media print {
            body * {
                visibility: hidden;
            }
            #invoice-print-area, #invoice-print-area * {
                visibility: visible;
            }
            #invoice-print-area {
                position: absolute;
                left: 0;
                top: 0;
                width: 100%;
                box-shadow: none !important;
            }
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased selection:bg-brand-600 selection:text-white">

    <!-- Toast Notification Container -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- Main App Shell -->
    <div class="min-h-screen flex flex-col lg:flex-row">

        <!-- Left Navigation Sidebar (Desktop) & Top Bar (Mobile) -->
        <aside class="bg-slate-900 text-white lg:w-64 flex-shrink-0 flex flex-col justify-between">
            <div>
                <!-- Brand Header -->
                <div class="p-4 lg:p-5 flex items-center justify-between border-b border-slate-800">
                    <div class="flex items-center gap-3">
                        <div class="bg-white px-3 py-2 rounded-xl shadow-md flex items-center justify-center">
                            <!-- Custom Apnamart24 B2B Brand Logo SVG -->
                            <svg viewBox="0 0 320 135" class="h-10 w-auto" xmlns="http://www.w3.org/2000/svg" aria-label="Apnamart24 B2B Logo">
                                <defs>
                                    <linearGradient id="apnaGrad" x1="0%" y1="0%" x2="100%" y2="0%">
                                        <stop offset="0%" stop-color="#f97316"/>
                                        <stop offset="100%" stop-color="#dc2626"/>
                                    </linearGradient>
                                    <linearGradient id="badge24Grad" x1="0%" y1="0%" x2="100%" y2="0%">
                                        <stop offset="0%" stop-color="#ef4444"/>
                                        <stop offset="100%" stop-color="#f59e0b"/>
                                    </linearGradient>
                                </defs>
                                <!-- Top Wordmark: apnamart24 -->
                                <g transform="translate(115, 6)">
                                    <text x="0" y="24" font-family="Inter, sans-serif" font-style="italic" font-weight="900" font-size="25" fill="#27272a" letter-spacing="-0.8">apna</text>
                                    <rect x="13" y="25" width="4.5" height="7" rx="1" fill="#f97316"/>
                                    <text x="61" y="24" font-family="Inter, sans-serif" font-style="italic" font-weight="900" font-size="25" fill="url(#apnaGrad)" letter-spacing="-0.8">m</text>
                                    <!-- Shopping Cart 'a' -->
                                    <g transform="translate(86, 6)">
                                        <path d="M2 3 H19 L17 11 H4 Z" fill="none" stroke="url(#apnaGrad)" stroke-width="2.6" stroke-linejoin="round"/>
                                        <path d="M1 3 H4 L6 15 H18" fill="none" stroke="url(#apnaGrad)" stroke-width="2.4" stroke-linecap="round"/>
                                        <circle cx="8" cy="19" r="2" fill="#27272a"/>
                                        <circle cx="16" cy="19" r="2" fill="#27272a"/>
                                    </g>
                                    <text x="108" y="24" font-family="Inter, sans-serif" font-style="italic" font-weight="900" font-size="25" fill="url(#apnaGrad)" letter-spacing="-0.8">rt</text>
                                    <!-- 24 Tag -->
                                    <rect x="131" y="9" width="32" height="14" rx="2" fill="url(#badge24Grad)"/>
                                    <text x="147" y="20" text-anchor="middle" font-family="Inter, sans-serif" font-style="italic" font-weight="900" font-size="13" fill="#ffffff" stroke="#18181b" stroke-width="0.6">24</text>
                                    <line x1="86" y1="29" x2="162" y2="29" stroke="#f59e0b" stroke-width="1.5"/>
                                </g>
                                <!-- Main Bold B2B Emblem -->
                                <circle cx="66" cy="76" r="54" fill="#333333"/>
                                <text x="38" y="114" font-family="Inter, Arial Black, sans-serif" font-weight="900" font-size="102" fill="#ffffff" letter-spacing="-4">B</text>
                                <text x="122" y="114" font-family="Inter, Arial Black, sans-serif" font-weight="900" font-size="102" fill="#333333" letter-spacing="-4">2B</text>
                            </svg>
                        </div>
                        <div class="hidden sm:block lg:hidden">
                            <h1 class="font-extrabold text-base tracking-tight leading-none">Apnamart<span class="text-accent-500">24</span></h1>
                            <span class="text-[10px] font-medium text-slate-400 uppercase tracking-wider">B2B POS</span>
                        </div>
                    </div>
                    <!-- Mobile Menu Toggle -->
                    <button id="mobile-menu-btn" class="lg:hidden p-2 rounded-lg text-slate-300 hover:bg-slate-800">
                        <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
                            <path d="M4 7h16" stroke="#f97316"/>
                            <path d="M4 12h12"/>
                            <path d="M4 17h16"/>
                        </svg>
                    </button>
                </div>

                <!-- Navigation Links -->
                <nav id="sidebar-nav" class="hidden lg:flex flex-col p-4 space-y-1.5">
                    <button onclick="switchTab('billing')" id="nav-billing" class="nav-btn active flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-semibold bg-brand-600 text-white transition">
                        <svg class="w-5 h-5 flex-shrink-0" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <path d="M6 3h12a1 1 0 0 1 1 1v17l-2.5-1.5L14 21l-2-1.5L10 21l-2.5-1.5L5 21V4a1 1 0 0 1 1-1Z" fill="currentColor" fill-opacity="0.16" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/>
                            <path d="M8.5 8h7M8.5 11.5h4.5M8.5 15h3" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/>
                            <circle cx="15.5" cy="14.5" r="2.2" fill="#f59e0b"/>
                        </svg>
                        <span>New B2B Invoice</span>
                    </button>
                    <button onclick="switchTab('retailers')" id="nav-retailers" class="nav-btn flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-medium text-slate-300 hover:bg-slate-800 hover:text-white transition">
                        <svg class="w-5 h-5 flex-shrink-0" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <path d="M3 9.5L5 4h14l2 5.5a2.5 2.5 0 0 1-4.5 1.5 2.5 2.5 0 0 1-4.5 0 2.5 2.5 0 0 1-4.5 0A2.5 2.5 0 0 1 3 9.5Z" fill="#f59e0b" fill-opacity="0.25" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/>
                            <path d="M5 11.5V20h14v-8.5" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/>
                            <rect x="9.5" y="14" width="5" height="6" rx="1" fill="currentColor" fill-opacity="0.25" stroke="currentColor" stroke-width="1.6"/>
                        </svg>
                        <span>Retailer Ledger (Khata)</span>
                    </button>
                    <button onclick="switchTab('history')" id="nav-history" class="nav-btn flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-medium text-slate-300 hover:bg-slate-800 hover:text-white transition">
                        <svg class="w-5 h-5 flex-shrink-0" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <path d="M4 12a8 8 0 1 1 2.34 5.66" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/>
                            <path d="M4 7v5h5" stroke="#f59e0b" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"/>
                            <circle cx="12" cy="12" r="5.5" fill="currentColor" fill-opacity="0.14"/>
                            <path d="M12 9v3.2l2.2 1.3" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/>
                        </svg>
                        <span>Invoice History</span>
                    </button>
                    <button onclick="switchTab('inventory')" id="nav-inventory" class="nav-btn flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-medium text-slate-300 hover:bg-slate-800 hover:text-white transition">
                        <svg class="w-5 h-5 flex-shrink-0" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <path d="M12 2.5L20.5 7v10L12 21.5 3.5 17V7L12 2.5Z" fill="currentColor" fill-opacity="0.16" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/>
                            <path d="M12 12l8.5-5M12 12v9.5M12 12L3.5 7" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round"/>
                            <circle cx="17.5" cy="17.5" r="4" fill="#10b981"/>
                            <path d="M15.8 17.5l1.1 1.1 2.3-2.3" stroke="#ffffff" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
                        </svg>
                        <span>Wholesale Stock</span>
                    </button>
                </nav>
            </div>

            <!-- Warehouse / Hub Info Footer -->
            <div class="hidden lg:block p-4 m-4 rounded-xl bg-slate-800/70 border border-slate-700/60">
                <div class="flex items-center gap-2 text-xs text-emerald-400 font-semibold mb-1">
                    <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                    Hub Active • GST Ready
                </div>
                <p class="text-xs text-slate-200 font-bold leading-snug">Apnamart24 B2B Wholesale Distribution Pvt. Ltd.</p>
                <p class="text-[11px] text-slate-400 mt-1 leading-relaxed">Urdhabpur, Urdhabpur, Egra, West Bengal, 721422</p>
                <p class="text-[11px] text-slate-400 mt-1">GSTIN: 19AABCA2489M1Z5</p>
            </div>
        </aside>

        <!-- Main Workspace Content -->
        <main class="flex-1 flex flex-col min-w-0 overflow-hidden">

            <!-- Top Header Bar -->
            <header class="bg-white border-b border-slate-200 px-4 sm:px-6 py-3.5 flex flex-wrap items-center justify-between gap-4">
                <div class="flex items-center gap-3">
                    <h2 id="page-title" class="text-lg sm:text-xl font-bold text-slate-800">Create B2B Tax Invoice</h2>
                    <span id="header-inv-badge" class="hidden sm:inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold bg-brand-50 text-brand-700 border border-brand-100">
                        INV-2026-8492
                    </span>
                </div>

                <div class="flex items-center gap-2 sm:gap-3">
                    <div class="flex items-center gap-2 bg-slate-100 px-3 py-1.5 rounded-lg text-xs font-semibold text-slate-700">
                        <svg class="w-4 h-4 text-brand-600" viewBox="0 0 24 24" fill="none">
                            <rect x="3" y="4.5" width="18" height="16.5" rx="3" fill="#4f46e5" fill-opacity="0.14" stroke="#4f46e5" stroke-width="1.8"/>
                            <path d="M3 9.5h18M8 2.5v4M16 2.5v4" stroke="#4f46e5" stroke-width="1.8" stroke-linecap="round"/>
                            <circle cx="12" cy="14.5" r="1.8" fill="#f97316"/>
                        </svg>
                        <span id="current-date"></span>
                    </div>
                </div>
            </header>

            <!-- TAB 1: NEW B2B BILLING POS -->
            <div id="tab-billing" class="tab-content flex-1 flex flex-col xl:flex-row overflow-y-auto xl:overflow-hidden">

                <!-- Left Catalog & Search Section -->
                <div class="flex-1 flex flex-col p-4 sm:p-6 overflow-y-auto">

                    <!-- Retailer Selection Card -->
                    <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm mb-5">
                        <div class="flex flex-col gap-3">
                            <div class="flex flex-wrap items-center justify-between gap-2">
                                <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400">B2B Retailer / Kirana Store Details</label>
                                <div class="inline-flex rounded-xl bg-slate-100 p-1 border border-slate-200/80">
                                    <button type="button" id="btn-ret-mode-select" onclick="setRetailerEntryMode('select')" class="px-3 py-1 rounded-lg text-xs font-bold bg-white text-brand-700 shadow-sm transition">
                                        Saved Retailer
                                    </button>
                                    <button type="button" id="btn-ret-mode-manual" onclick="setRetailerEntryMode('manual')" class="px-3 py-1 rounded-lg text-xs font-semibold text-slate-600 hover:text-slate-900 transition">
                                        Manual Type
                                    </button>
                                </div>
                            </div>

                            <!-- Mode A: Select Saved Retailer -->
                            <div id="retailer-select-wrapper" class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                                <div class="relative flex-1">
                                    <select id="retailer-select" onchange="updateSelectedRetailer()" class="w-full appearance-none bg-slate-50 border border-slate-200 text-slate-800 text-sm font-semibold rounded-xl px-4 py-2.5 pr-10 focus:outline-none focus:ring-2 focus:ring-brand-500">
                                        <!-- Populated via JS -->
                                    </select>
                                    <svg class="w-4 h-4 text-slate-500 absolute right-3.5 top-3 pointer-events-none" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                                        <path d="M6 9l6 6 6-6"/>
                                    </svg>
                                </div>
                                <div id="retailer-meta" class="flex flex-wrap items-center gap-3 sm:text-right bg-slate-50 px-3.5 py-2 rounded-xl border border-slate-100">
                                    <!-- Populated via JS -->
                                </div>
                            </div>

                            <!-- Mode B: Manual Type Buyer Details -->
                            <div id="retailer-manual-wrapper" class="hidden grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-2.5 pt-1">
                                <div>
                                    <label class="block text-[10px] font-bold uppercase text-slate-400 mb-1">Store / Firm Name *</label>
                                    <input type="text" id="manual-ret-shop" placeholder="e.g., Dutta Variety Store" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-xs font-semibold text-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500">
                                </div>
                                <div>
                                    <label class="block text-[10px] font-bold uppercase text-slate-400 mb-1">Owner & Phone</label>
                                    <input type="text" id="manual-ret-owner" placeholder="e.g., Bikash • 98300XXXXX" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-xs font-semibold text-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500">
                                </div>
                                <div>
                                    <label class="block text-[10px] font-bold uppercase text-slate-400 mb-1">GSTIN (Optional / Unregistered)</label>
                                    <input type="text" id="manual-ret-gstin" maxlength="15" placeholder="19ABCDE1234F1Z5 or URP" class="w-full uppercase bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-xs font-mono font-semibold text-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500">
                                </div>
                                <div>
                                    <label class="block text-[10px] font-bold uppercase text-slate-400 mb-1">Store Address</label>
                                    <input type="text" id="manual-ret-address" placeholder="e.g., Egra Bazar, Purba Medinipur" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-xs font-semibold text-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500">
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Search & Category Filters -->
                    <div class="flex flex-col sm:flex-row gap-3 mb-4">
                        <div class="relative flex-1 flex gap-2">
                            <div class="relative flex-1">
                                <svg class="w-4 h-4 text-brand-600 absolute left-3.5 top-3.5" viewBox="0 0 24 24" fill="none">
                                    <circle cx="11" cy="11" r="6.5" fill="#4f46e5" fill-opacity="0.12" stroke="currentColor" stroke-width="2"/>
                                    <path d="M16 16l4.5 4.5" stroke="#f97316" stroke-width="2.2" stroke-linecap="round"/>
                                </svg>
                                <input type="text" id="product-search" oninput="filterProducts()" onkeydown="handleSearchKeydown(event)" placeholder="Scan barcode or type SKU / product name to add..." class="w-full bg-white border border-slate-200 rounded-xl pl-10 pr-4 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500 shadow-sm">
                            </div>
                            <button onclick="openBarcodeScanner()" title="Open Barcode Scanner" class="px-3.5 py-2.5 rounded-xl bg-slate-900 hover:bg-brand-600 text-white text-xs font-bold flex items-center gap-1.5 shadow-sm transition whitespace-nowrap">
                                <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none">
                                    <path d="M4 7V5a1 1 0 0 1 1-1h3M20 7V5a1 1 0 0 0-1-1h-3M4 17v2a1 1 0 0 0 1 1h3M20 17v2a1 1 0 0 1-1 1h-3" stroke="#f59e0b" stroke-width="2" stroke-linecap="round"/>
                                    <path d="M7 8v8M10 8v8M14 8v8M17 8v8" stroke="#ffffff" stroke-width="1.8" stroke-linecap="round"/>
                                    <path d="M3 12h18" stroke="#f43f5e" stroke-width="1.8" stroke-linecap="round"/>
                                </svg>
                                <span class="hidden md:inline">Scan Barcode</span>
                            </button>
                        </div>
                    </div>

                    <!-- Wholesale Product Grid (Hidden by default until searched) -->
                    <div id="product-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3.5 pb-6">
                        <!-- Populated via JS -->
                    </div>
                </div>

                <!-- Right Cart & Tax Summary Panel -->
                <div class="w-full xl:w-[440px] bg-white border-t xl:border-t-0 xl:border-l border-slate-200 flex flex-col justify-between shadow-xl xl:shadow-none">

                    <!-- Cart Header -->
                    <div class="p-4 border-b border-slate-100 flex items-center justify-between">
                        <div class="flex items-center gap-2">
                            <svg class="w-5 h-5 text-brand-600" viewBox="0 0 24 24" fill="none">
                                <path d="M3 4h2.2l2.1 10.5a1.5 1.5 0 0 0 1.47 1.2h8.93a1.5 1.5 0 0 0 1.45-1.12L21 7.5H6" fill="#4f46e5" fill-opacity="0.14" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"/>
                                <circle cx="9.5" cy="19.5" r="1.6" fill="#f97316"/>
                                <circle cx="17.5" cy="19.5" r="1.6" fill="#f97316"/>
                            </svg>
                            <h3 class="font-bold text-slate-800">Order Cart</h3>
                            <span id="cart-count-badge" class="px-2 py-0.5 text-xs font-bold bg-brand-100 text-brand-700 rounded-full">0</span>
                        </div>
                        <button onclick="clearCart()" class="text-xs font-semibold text-rose-600 hover:text-rose-700 flex items-center gap-1 px-2 py-1 rounded-lg hover:bg-rose-50 transition">
                            <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                                <path d="M4 7h16M9 7V4.5A1.5 1.5 0 0 1 10.5 3h3A1.5 1.5 0 0 1 15 4.5V7"/>
                                <path d="M6.5 7l1 13a1.5 1.5 0 0 0 1.5 1.4h6a1.5 1.5 0 0 0 1.5-1.4l1-13" fill="currentColor" fill-opacity="0.12"/>
                            </svg>
                            Clear
                        </button>
                    </div>

                    <!-- Cart Items List -->
                    <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3 max-h-[360px] xl:max-h-none">
                        <!-- Populated via JS -->
                    </div>

                    <!-- Billing Summary & Checkout Footer -->
                    <div class="p-4 bg-slate-50 border-t border-slate-200 space-y-3">
                        <!-- Trade Discount & Payment Mode -->
                        <div class="grid grid-cols-2 gap-2.5">
                            <div>
                                <label class="block text-[11px] font-semibold text-slate-500 uppercase mb-1">Extra Scheme Disc (₹)</label>
                                <input type="number" id="extra-discount" value="0" min="0" oninput="renderCart()" class="w-full bg-white border border-slate-200 rounded-xl px-3 py-1.5 text-sm font-semibold text-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500">
                            </div>
                            <div>
                                <label class="block text-[11px] font-semibold text-slate-500 uppercase mb-1">Payment Terms</label>
                                <select id="payment-mode" onchange="handlePaymentModeChange()" class="w-full bg-white border border-slate-200 rounded-xl px-3 py-1.5 text-sm font-semibold text-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500">
                                    <option value="UPI">UPI</option>
                                    <option value="Cash">Cash</option>
                                </select>
                            </div>
                        </div>

                        <!-- Dynamic UPI QR Code Card (Auto-generates for amit7074525@ibl when UPI is selected) -->
                        <div id="upi-qr-panel" class="bg-white p-3 rounded-xl border border-brand-200 shadow-sm flex items-center gap-3.5 transition-all">
                            <div id="upi-qr-code-box" class="w-24 h-24 rounded-xl bg-white p-1.5 border border-slate-200 flex items-center justify-center flex-shrink-0 overflow-hidden"></div>
                            <div class="min-w-0 flex-1">
                                <div class="flex items-center gap-1.5">
                                    <span class="px-2 py-0.5 rounded-md bg-brand-50 text-brand-700 text-[10px] font-extrabold uppercase">Scan &amp; Pay UPI</span>
                                </div>
                                <p class="text-xs font-extrabold text-slate-900 truncate mt-1">amit7074525@ibl</p>
                                <p class="text-[11px] text-slate-500 mt-0.5">Payable: <span id="upi-qr-amount-label" class="font-bold text-emerald-700">₹0.00</span></p>
                                <p class="text-[10px] text-slate-400 mt-0.5">GPay • PhonePe • Paytm • BHIM</p>
                            </div>
                        </div>

                        <!-- Tax & Amount Breakdown -->
                        <div class="bg-white p-3.5 rounded-xl border border-slate-200 space-y-1.5 text-xs">
                            <div class="flex justify-between text-slate-500">
                                <span>Taxable Subtotal</span>
                                <span id="summary-subtotal" class="font-semibold text-slate-700">₹0.00</span>
                            </div>
                            <div class="flex justify-between text-slate-500">
                                <span>CGST + SGST (Input Credit)</span>
                                <span id="summary-gst" class="font-semibold text-slate-700">₹0.00</span>
                            </div>
                            <div class="flex justify-between text-emerald-600">
                                <span>Wholesale Margin Saved</span>
                                <span id="summary-savings" class="font-semibold">₹0.00</span>
                            </div>
                            <div class="flex justify-between text-rose-600" id="discount-row">
                                <span>Scheme Discount</span>
                                <span id="summary-discount" class="font-semibold">-₹0.00</span>
                            </div>
                            <div class="pt-2 border-t border-slate-100 flex justify-between items-center">
                                <span class="text-sm font-bold text-slate-800">Grand Total</span>
                                <span id="summary-total" class="text-xl font-extrabold text-brand-600">₹0.00</span>
                            </div>
                        </div>

                        <!-- Generate Invoice Button -->
                        <button onclick="generateInvoice()" class="w-full py-3.5 px-4 rounded-xl bg-brand-600 hover:bg-brand-700 active:scale-[0.99] text-white font-bold text-sm shadow-lg shadow-brand-600/25 flex items-center justify-center gap-2 transition">
                            <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none">
                                <path d="M7 3h7l5 5v12a1 1 0 0 1-1 1H7a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1Z" fill="#ffffff" fill-opacity="0.18" stroke="#ffffff" stroke-width="1.8" stroke-linejoin="round"/>
                                <path d="M14 3v5h5" stroke="#ffffff" stroke-width="1.8" stroke-linejoin="round"/>
                                <path d="M9.5 14l2 2 3.8-4" stroke="#fbbf24" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"/>
                            </svg>
                            <span>Generate GST Tax Invoice</span>
                        </button>
                    </div>
                </div>
            </div>

            <!-- TAB 2: RETAILER LEDGER (KHATA) -->
            <div id="tab-retailers" class="tab-content hidden flex-1 p-4 sm:p-6 overflow-y-auto">
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mb-6">
                    <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm">
                        <p class="text-xs font-semibold text-slate-400 uppercase">Total Active Retailers</p>
                        <p class="text-2xl font-extrabold text-slate-800 mt-1" id="stat-total-retailers">4</p>
                    </div>
                    <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm">
                        <p class="text-xs font-semibold text-slate-400 uppercase">Total Market Credit Due</p>
                        <p class="text-2xl font-extrabold text-amber-600 mt-1" id="stat-total-credit">₹48,500</p>
                    </div>
                    <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm">
                        <p class="text-xs font-semibold text-slate-400 uppercase">GST Verified Stores</p>
                        <p class="text-2xl font-extrabold text-emerald-600 mt-1">100%</p>
                    </div>
                </div>

                <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
                    <div class="p-4 border-b border-slate-100 flex justify-between items-center">
                        <h3 class="font-bold text-slate-800">Registered Kirana & B2B Buyers</h3>
                        <button onclick="openAddRetailerModal()" class="px-3 py-1.5 rounded-xl bg-brand-600 text-white text-xs font-semibold hover:bg-brand-700">+ Add Buyer</button>
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse">
                            <thead>
                                <tr class="bg-slate-50 text-slate-500 text-xs uppercase border-b border-slate-200">
                                    <th class="py-3 px-4">Store Name & Owner</th>
                                    <th class="py-3 px-4">GSTIN</th>
                                    <th class="py-3 px-4">Location</th>
                                    <th class="py-3 px-4">Credit Limit</th>
                                    <th class="py-3 px-4">Pending Balance</th>
                                    <th class="py-3 px-4 text-right">Action</th>
                                </tr>
                            </thead>
                            <tbody id="retailers-table-body" class="divide-y divide-slate-100 text-sm">
                                <!-- Populated via JS -->
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>

            <!-- TAB 3: INVOICE HISTORY -->
            <div id="tab-history" class="tab-content hidden flex-1 p-4 sm:p-6 overflow-y-auto">
                <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
                    <div class="p-4 border-b border-slate-100 flex justify-between items-center">
                        <h3 class="font-bold text-slate-800">Generated B2B Tax Invoices</h3>
                        <span class="text-xs text-slate-500">Click any invoice to view or print</span>
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse">
                            <thead>
                                <tr class="bg-slate-50 text-slate-500 text-xs uppercase border-b border-slate-200">
                                    <th class="py-3 px-4">Invoice #</th>
                                    <th class="py-3 px-4">Date</th>
                                    <th class="py-3 px-4">Retailer Store</th>
                                    <th class="py-3 px-4">Items</th>
                                    <th class="py-3 px-4">Payment Mode</th>
                                    <th class="py-3 px-4">Total Amount</th>
                                    <th class="py-3 px-4 text-right">Receipt</th>
                                </tr>
                            </thead>
                            <tbody id="history-table-body" class="divide-y divide-slate-100 text-sm">
                                <!-- Populated via JS -->
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>

            <!-- TAB 4: WHOLESALE STOCK -->
            <div id="tab-inventory" class="tab-content hidden flex-1 p-4 sm:p-6 overflow-y-auto">
                <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
                    <div class="p-4 border-b border-slate-100 flex flex-wrap justify-between items-center gap-3">
                        <div>
                            <h3 class="font-bold text-slate-800">Warehouse SKU Inventory &amp; HSN Rates</h3>
                            <p class="text-xs text-slate-400">Search, filter by bay/brand, view photos, edit slabs, or restock packs</p>
                        </div>
                        <div class="flex flex-wrap items-center gap-2">
                            <span id="inv-total-badge" class="px-2.5 py-1 rounded-lg bg-emerald-50 text-emerald-700 text-xs font-semibold">Live Stock Sync</span>
                            <button onclick="openPutStockScanner()" class="px-3.5 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold flex items-center gap-1.5 transition shadow-sm">
                                <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none">
                                    <path d="M4 7V5a1 1 0 0 1 1-1h3M20 7V5a1 1 0 0 0-1-1h-3M4 17v2a1 1 0 0 0 1 1h3" stroke="#fde047" stroke-width="2" stroke-linecap="round"/>
                                    <path d="M7 8v8M10.5 8v8M14 8v5" stroke="#ffffff" stroke-width="1.8" stroke-linecap="round"/>
                                    <circle cx="18" cy="17" r="4" fill="#064e3b"/>
                                    <path d="M18 15v4M16 17h4" stroke="#ffffff" stroke-width="1.8" stroke-linecap="round"/>
                                </svg>
                                <span>Put Stock (Scan)</span>
                            </button>
                            <button onclick="openInventoryModal()" class="px-3.5 py-1.5 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-xs font-bold flex items-center gap-1.5 transition shadow-sm">
                                <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none">
                                    <rect x="3" y="3" width="18" height="18" rx="5" fill="#ffffff" fill-opacity="0.2"/>
                                    <path d="M12 7.5v9M7.5 12h9" stroke="#ffffff" stroke-width="2.2" stroke-linecap="round"/>
                                </svg>
                                <span>Add New SKU</span>
                            </button>
                        </div>
                    </div>
                    <!-- Wholesale Inventory Search & Bay Filter Bar -->
                    <div class="p-3.5 bg-slate-50/70 border-b border-slate-100 flex flex-col sm:flex-row gap-2.5">
                        <div class="relative flex-1">
                            <svg class="w-4 h-4 text-brand-600 absolute left-3.5 top-2.5" viewBox="0 0 24 24" fill="none">
                                <circle cx="11" cy="11" r="6.5" fill="#4f46e5" fill-opacity="0.12" stroke="currentColor" stroke-width="2"/>
                                <path d="M16 16l4.5 4.5" stroke="#f97316" stroke-width="2.2" stroke-linecap="round"/>
                            </svg>
                            <input type="text" id="inventory-search" oninput="renderInventoryTable()" placeholder="Search SKU, Brand, Product Name, Bay or Barcode..." class="w-full bg-white border border-slate-200 rounded-xl pl-9 pr-3.5 py-2 text-xs font-medium text-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500">
                        </div>
                        <select id="inventory-stock-filter" onchange="renderInventoryTable()" class="bg-white border border-slate-200 rounded-xl px-3.5 py-2 text-xs font-semibold text-slate-700 focus:outline-none focus:ring-2 focus:ring-brand-500">
                            <option value="all">All Stock Status</option>
                            <option value="in">In Stock (&gt; 50 Packs)</option>
                            <option value="low">Low Stock (≤ 50 Packs)</option>
                        </select>
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse">
                            <thead>
                                <tr class="bg-slate-50 text-slate-500 text-xs uppercase border-b border-slate-200">
                                    <th class="py-3 px-4">SKU / Product &amp; Photos</th>
                                    <th class="py-3 px-4">Bay / HSN</th>
                                    <th class="py-3 px-4">Wt / Pack</th>
                                    <th class="py-3 px-4">Tier 2 &amp; Tier 3</th>
                                    <th class="py-3 px-4">Tier 1 Rate</th>
                                    <th class="py-3 px-4">GST %</th>
                                    <th class="py-3 px-4">Available Stock</th>
                                    <th class="py-3 px-4 text-right">Options</th>
                                </tr>
                            </thead>
                            <tbody id="inventory-table-body" class="divide-y divide-slate-100 text-sm">
                                <!-- Populated via JS -->
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>

        </main>
    </div>

    <!-- MODAL 1: PRINTABLE B2B TAX INVOICE PREVIEW -->
    <div id="invoice-modal" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4 overflow-y-auto">
        <div class="bg-white rounded-2xl max-w-2xl w-full shadow-2xl overflow-hidden my-8">
            <!-- Modal Top Controls -->
            <div class="bg-slate-900 text-white px-6 py-4 flex items-center justify-between">
                <div class="flex items-center gap-2">
                    <svg class="w-5 h-5 text-accent-500" viewBox="0 0 24 24" fill="none">
                        <path d="M7 3h7l5 5v12a1 1 0 0 1-1 1H7a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1Z" fill="#f59e0b" fill-opacity="0.2" stroke="currentColor" stroke-width="1.8"/>
                        <path d="M9 12h6M9 16h4" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/>
                    </svg>
                    <span class="font-bold text-sm">B2B GST Tax Invoice Preview</span>
                </div>
                <div class="flex items-center gap-2">
                    <button onclick="window.print()" class="px-3.5 py-1.5 rounded-xl bg-brand-600 hover:bg-brand-500 text-xs font-bold flex items-center gap-1.5 transition">
                        <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none">
                            <path d="M7 8V4h10v4M6 17H5a2 2 0 0 1-2-2v-4a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v4a2 2 0 0 1-2 2h-1" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/>
                            <rect x="7" y="14" width="10" height="6" rx="1" fill="#ffffff" fill-opacity="0.25" stroke="currentColor" stroke-width="1.8"/>
                        </svg>
                        Print / Save PDF
                    </button>
                    <button onclick="closeInvoiceModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800">
                        <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round">
                            <path d="M6 6l12 12M18 6L6 18"/>
                        </svg>
                    </button>
                </div>
            </div>

            <!-- Printable Invoice Document -->
            <div id="invoice-print-area" class="p-6 sm:p-8 bg-white text-slate-800">
                <!-- Header -->
                <div class="flex flex-col sm:flex-row justify-between items-start border-b-2 border-slate-800 pb-5 gap-4">
                    <div>
                        <div class="flex items-center gap-3">
                            <svg viewBox="0 0 320 135" class="h-11 w-auto" xmlns="http://www.w3.org/2000/svg" aria-label="Apnamart24 B2B Logo">
                                <g transform="translate(115, 6)">
                                    <text x="0" y="24" font-family="Inter, sans-serif" font-style="italic" font-weight="900" font-size="25" fill="#27272a" letter-spacing="-0.8">apna</text>
                                    <rect x="13" y="25" width="4.5" height="7" rx="1" fill="#f97316"/>
                                    <text x="61" y="24" font-family="Inter, sans-serif" font-style="italic" font-weight="900" font-size="25" fill="#ea580c" letter-spacing="-0.8">m</text>
                                    <g transform="translate(86, 6)">
                                        <path d="M2 3 H19 L17 11 H4 Z" fill="none" stroke="#ea580c" stroke-width="2.6" stroke-linejoin="round"/>
                                        <path d="M1 3 H4 L6 15 H18" fill="none" stroke="#ea580c" stroke-width="2.4" stroke-linecap="round"/>
                                        <circle cx="8" cy="19" r="2" fill="#27272a"/>
                                        <circle cx="16" cy="19" r="2" fill="#27272a"/>
                                    </g>
                                    <text x="108" y="24" font-family="Inter, sans-serif" font-style="italic" font-weight="900" font-size="25" fill="#ea580c" letter-spacing="-0.8">rt</text>
                                    <rect x="131" y="9" width="32" height="14" rx="2" fill="#f97316"/>
                                    <text x="147" y="20" text-anchor="middle" font-family="Inter, sans-serif" font-style="italic" font-weight="900" font-size="13" fill="#ffffff">24</text>
                                    <line x1="86" y1="29" x2="162" y2="29" stroke="#f59e0b" stroke-width="1.5"/>
                                </g>
                                <circle cx="66" cy="76" r="54" fill="#333333"/>
                                <text x="38" y="114" font-family="Inter, Arial Black, sans-serif" font-weight="900" font-size="102" fill="#ffffff" letter-spacing="-4">B</text>
                                <text x="122" y="114" font-family="Inter, Arial Black, sans-serif" font-weight="900" font-size="102" fill="#333333" letter-spacing="-4">2B</text>
                            </svg>
                            <span class="px-2 py-0.5 text-[10px] font-bold uppercase bg-slate-900 text-white rounded">Tax Invoice</span>
                        </div>
                        <p class="text-xs font-bold text-slate-700 mt-1.5">Apnamart24 B2B Wholesale Distribution Pvt. Ltd.</p>
                        <p class="text-xs text-slate-500">Urdhabpur, Urdhabpur, Egra, West Bengal, 721422</p>
                        <p class="text-xs font-semibold text-slate-700 mt-1">GSTIN: 19AABCA2489M1Z5 | FSSAI: 12824001000492</p>
                    </div>
                    <div class="sm:text-right">
                        <p class="text-xs text-slate-400 uppercase font-bold">Invoice Number</p>
                        <p id="inv-modal-number" class="text-base font-extrabold text-slate-900">INV-2026-8492</p>
                        <p class="text-xs text-slate-500 mt-1">Date: <span id="inv-modal-date" class="font-semibold text-slate-700">30 Nov 2026</span></p>
                        <p class="text-xs text-slate-500">Terms: <span id="inv-modal-terms" class="font-semibold text-brand-600">UPI</span></p>
                    </div>
                </div>

                <!-- Billed To Section -->
                <div class="my-5 p-4 bg-slate-50 rounded-xl border border-slate-200 flex flex-col sm:flex-row justify-between gap-4">
                    <div>
                        <p class="text-[10px] font-bold uppercase tracking-wider text-slate-400">Billed To (Retailer)</p>
                        <p id="inv-modal-store" class="text-sm font-bold text-slate-900 mt-0.5">Maa Tara Kirana Store</p>
                        <p id="inv-modal-owner" class="text-xs text-slate-600">Prop: Subhash Mondal • +91 98301 44210</p>
                        <p id="inv-modal-address" class="text-xs text-slate-500">Station Road, Barasat, West Bengal</p>
                    </div>
                    <div class="sm:text-right">
                        <p class="text-[10px] font-bold uppercase tracking-wider text-slate-400">Buyer GSTIN</p>
                        <p id="inv-modal-gstin" class="text-xs font-bold text-slate-800 mt-0.5">19AFKPM4321D1Z8</p>
                        <p class="text-[11px] text-emerald-600 font-semibold mt-1">Place of Supply: West Bengal (19)</p>
                    </div>
                </div>

                <!-- Line Items Table -->
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse text-xs">
                        <thead>
                            <tr class="border-y border-slate-300 bg-slate-100 text-slate-700 font-bold">
                                <th class="py-2 px-2">#</th>
                                <th class="py-2 px-2">Item Description</th>
                                <th class="py-2 px-2">HSN</th>
                                <th class="py-2 px-2 text-center">Qty</th>
                                <th class="py-2 px-2 text-right">B2B Rate</th>
                                <th class="py-2 px-2 text-right">GST</th>
                                <th class="py-2 px-2 text-right">Amount</th>
                            </tr>
                        </thead>
                        <tbody id="inv-modal-items" class="divide-y divide-slate-200">
                            <!-- Populated via JS -->
                        </tbody>
                    </table>
                </div>

                <!-- Invoice Totals -->
                <div class="mt-5 pt-4 border-t border-slate-200 flex flex-col sm:flex-row justify-between gap-6">
                    <div class="flex items-start gap-4 max-w-sm">
                        <div id="inv-modal-qr-wrap" class="hidden flex-col items-center p-2 rounded-xl border border-slate-200 bg-slate-50 flex-shrink-0">
                            <div id="inv-modal-qr-box" class="w-20 h-20 bg-white p-1 rounded-lg flex items-center justify-center"></div>
                            <span class="text-[9px] font-bold text-slate-700 mt-1">amit7074525@ibl</span>
                        </div>
                        <div class="text-xs text-slate-500 space-y-1">
                            <p class="font-bold text-slate-700">Declaration &amp; Terms:</p>
                            <p>1. Goods once sold will be returned only against manufacturing defect within 7 days.</p>
                            <p>2. Input Tax Credit (ITC) is eligible against valid GSTIN.</p>
                        </div>
                    </div>
                    <div class="w-full sm:w-64 space-y-1.5 text-xs">
                        <div class="flex justify-between">
                            <span class="text-slate-500">Taxable Value:</span>
                            <span id="inv-modal-subtotal" class="font-semibold">₹0.00</span>
                        </div>
                        <div class="flex justify-between">
                            <span class="text-slate-500">CGST (50%):</span>
                            <span id="inv-modal-cgst" class="font-semibold">₹0.00</span>
                        </div>
                        <div class="flex justify-between">
                            <span class="text-slate-500">SGST (50%):</span>
                            <span id="inv-modal-sgst" class="font-semibold">₹0.00</span>
                        </div>
                        <div class="flex justify-between text-rose-600">
                            <span>Scheme Discount:</span>
                            <span id="inv-modal-disc" class="font-semibold">-₹0.00</span>
                        </div>
                        <div class="flex justify-between text-base font-extrabold text-slate-900 pt-2 border-t-2 border-slate-800">
                            <span>Net Payable:</span>
                            <span id="inv-modal-total">₹0.00</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- MODAL 2: ADD NEW RETAILER -->
    <div id="add-retailer-modal" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl">
            <div class="flex items-center justify-between mb-4">
                <h3 class="text-lg font-bold text-slate-800">Register B2B Retailer</h3>
                <button onclick="closeAddRetailerModal()" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100">
                    <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round">
                        <path d="M6 6l12 12M18 6L6 18"/>
                    </svg>
                </button>
            </div>
            <form onsubmit="saveNewRetailer(event)" class="space-y-3.5">
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">Shop / Firm Name *</label>
                    <input type="text" id="new-ret-shop" required placeholder="e.g., Laxmi Super Mart" class="w-full border border-slate-200 rounded-xl px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Owner Name *</label>
                        <input type="text" id="new-ret-owner" required placeholder="e.g., Rajesh Saha" class="w-full border border-slate-200 rounded-xl px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Phone Number *</label>
                        <input type="tel" id="new-ret-phone" required placeholder="98300XXXXX" class="w-full border border-slate-200 rounded-xl px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                    </div>
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">GSTIN (15-Digit) *</label>
                    <input type="text" id="new-ret-gst" required maxlength="15" placeholder="19ABCDE1234F1Z5" class="w-full uppercase border border-slate-200 rounded-xl px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">Store Address *</label>
                    <input type="text" id="new-ret-addr" required placeholder="Market Road, Egra" class="w-full border border-slate-200 rounded-xl px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                </div>
                <div class="pt-2 flex justify-end gap-2">
                    <button type="button" onclick="closeAddRetailerModal()" class="px-4 py-2 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100">Cancel</button>
                    <button type="submit" class="px-5 py-2 rounded-xl text-sm font-bold bg-brand-600 hover:bg-brand-700 text-white shadow-md">Save Retailer</button>
                </div>
            </form>
        </div>
    </div>

    <!-- MODAL 3: BARCODE SCANNER (CAMERA + MANUAL/USB INPUT) -->
    <div id="barcode-modal" class="fixed inset-0 z-[60] hidden bg-slate-900/75 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full overflow-hidden shadow-2xl">
            <div class="bg-slate-900 text-white px-5 py-4 flex items-center justify-between">
                <div class="flex items-center gap-2">
                    <svg class="w-5 h-5 text-accent-500" viewBox="0 0 24 24" fill="none">
                        <path d="M4 7V5a1 1 0 0 1 1-1h3M20 7V5a1 1 0 0 0-1-1h-3M4 17v2a1 1 0 0 0 1 1h3M20 17v2a1 1 0 0 1-1 1h-3" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
                        <path d="M7 8v8M10 8v8M14 8v8M17 8v8" stroke="#ffffff" stroke-width="1.8" stroke-linecap="round"/>
                        <path d="M3 12h18" stroke="#f43f5e" stroke-width="1.8" stroke-linecap="round"/>
                    </svg>
                    <h3 class="text-sm font-bold">Wholesale Carton Barcode Scanner</h3>
                </div>
                <button onclick="closeBarcodeScanner()" class="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800">
                    <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round">
                        <path d="M6 6l12 12M18 6L6 18"/>
                    </svg>
                </button>
            </div>

            <div class="p-5 space-y-4">
                <!-- Camera Viewport -->
                <div class="relative rounded-2xl bg-slate-950 aspect-video overflow-hidden flex items-center justify-center border-2 border-slate-800">
                    <video id="scanner-video" autoplay playsinline class="w-full h-full object-cover hidden"></video>
                    <div id="scanner-placeholder" class="text-center p-4">
                        <svg class="w-11 h-11 text-slate-400 mx-auto mb-2" viewBox="0 0 24 24" fill="none">
                            <path d="M4 8a2 2 0 0 1 2-2h2l1.5-2h5L16 6h2a2 2 0 0 1 2 2v10a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V8Z" fill="#6366f1" fill-opacity="0.18" stroke="currentColor" stroke-width="1.7"/>
                            <circle cx="12" cy="13" r="3.5" stroke="#f59e0b" stroke-width="1.8"/>
                        </svg>
                        <p id="scanner-status-text" class="text-xs font-semibold text-slate-300">Starting automatic camera scanner...</p>
                    </div>
                    <!-- Auto Scan Status Badge -->
                    <div class="absolute top-3 left-3 px-2.5 py-1 rounded-full bg-slate-900/80 backdrop-blur text-[10px] font-bold text-emerald-400 flex items-center gap-1.5 border border-emerald-500/30">
                        <span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></span>
                        AUTO-SCAN ACTIVE
                    </div>
                    <!-- Laser Scan Line Overlay -->
                    <div class="absolute inset-x-8 top-1/2 -translate-y-1/2 h-0.5 bg-rose-500 shadow-[0_0_12px_2px_rgba(244,63,94,0.85)] animate-pulse pointer-events-none"></div>
                    <div class="absolute inset-6 border-2 border-white/30 rounded-xl pointer-events-none"></div>
                    <!-- Invalid / Valid Scan Feedback Banner inside Camera -->
                    <div id="scanner-feedback-banner" class="hidden absolute inset-x-4 top-12 px-3 py-2 rounded-xl text-xs font-extrabold text-center shadow-lg transition-all"></div>
                    <!-- Manual Trigger Scan Button inside Camera -->
                    <button type="button" onclick="triggerManualFrameScan()" class="absolute bottom-3 right-3 px-3.5 py-1.5 rounded-xl bg-brand-600 hover:bg-brand-500 active:scale-95 text-white text-xs font-bold shadow-lg flex items-center gap-1.5 transition">
                        <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none">
                            <circle cx="12" cy="12" r="8.5" stroke="currentColor" stroke-width="1.8"/>
                            <circle cx="12" cy="12" r="3.2" fill="#fbbf24"/>
                        </svg>
                        <span>Scan Now</span>
                    </button>
                </div>

                <!-- Manual / USB Gun Barcode Input (Auto-triggers on scan) -->
                <form onsubmit="handleManualBarcodeSubmit(event)" class="flex gap-2">
                    <input type="text" id="manual-barcode-input" oninput="handleAutoBarcodeInput(this)" placeholder="Auto-detects USB gun or type EAN/SKU..." class="flex-1 border border-slate-200 rounded-xl px-3.5 py-2 text-sm font-mono focus:outline-none focus:ring-2 focus:ring-brand-500">
                    <button type="submit" class="px-4 py-2 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-xs font-bold transition">
                        Add Item
                    </button>
                </form>
            </div>
        </div>
    </div>

    <!-- MODAL 4: EDIT / ADD INVENTORY SKU -->
    <div id="inventory-modal" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4 overflow-y-auto">
        <div class="bg-white rounded-3xl max-w-xl w-full p-6 sm:p-7 shadow-2xl my-6 border border-slate-100">
            <!-- Header -->
            <div class="flex items-center justify-between pb-4 mb-5 border-b border-slate-100">
                <h3 id="inv-modal-title" class="text-xl font-extrabold text-slate-900 tracking-tight">Add New Wholesale SKU</h3>
                <button type="button" onclick="closeInventoryModal()" class="w-9 h-9 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 flex items-center justify-center transition">
                    <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round">
                        <path d="M6 6l12 12M18 6L6 18"/>
                    </svg>
                </button>
            </div>

            <form id="inventory-sku-form" onsubmit="saveInventoryItem(event)" class="space-y-4">
                <input type="hidden" id="edit-sku-index" value="-1">

                <!-- Row 1: Brand Name & Warehouse Bay -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                    <div>
                        <label class="block text-xs font-bold text-slate-800 mb-1.5">Brand Name <span class="text-rose-500">*</span></label>
                        <input type="text" id="edit-sku-brand" required placeholder="e.g. Tata, Fortune, Aashirvaad" class="w-full bg-slate-50/70 border border-slate-200 rounded-2xl px-4 py-2.5 text-sm font-medium text-slate-800 placeholder:text-slate-400 focus:bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 transition">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-800 mb-1.5">Warehouse Bay <span class="text-rose-500">*</span></label>
                        <input type="text" id="edit-sku-bay" required placeholder="Bay A-01" class="w-full bg-slate-50/70 border border-slate-200 rounded-2xl px-4 py-2.5 text-sm font-medium text-slate-800 placeholder:text-slate-400 focus:bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 transition">
                    </div>
                </div>

                <!-- Row 2: Product Name & Pack Size -->
                <div>
                    <label class="block text-xs font-bold text-slate-800 mb-1.5">Product Name &amp; Pack Size <span class="text-rose-500">*</span></label>
                    <input type="text" id="edit-sku-name" required placeholder="e.g. Miniket Super Fine Rice (25kg Sack)" class="w-full bg-slate-50/70 border border-slate-200 rounded-2xl px-4 py-2.5 text-sm font-medium text-slate-800 placeholder:text-slate-400 focus:bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 transition">
                </div>

                <!-- Row 3: Stock (Packs) & Wt (kg) -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                    <div>
                        <label class="block text-xs font-bold text-slate-800 mb-1.5">Stock (Packs) <span class="text-rose-500">*</span></label>
                        <input type="number" id="edit-sku-stock" required min="0" placeholder="e.g. 50" class="w-full bg-slate-50/70 border border-slate-200 rounded-2xl px-4 py-2.5 text-sm font-medium text-slate-800 placeholder:text-slate-400 focus:bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 transition">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-800 mb-1.5">Wt (kg)</label>
                        <input type="number" id="edit-sku-wt" min="0" step="0.01" placeholder="e.g. 25" class="w-full bg-slate-50/70 border border-slate-200 rounded-2xl px-4 py-2.5 text-sm font-medium text-slate-800 placeholder:text-slate-400 focus:bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 transition">
                    </div>
                </div>

                <!-- Row 4: Barcode & GST/HSN Quick Bar -->
                <div class="grid grid-cols-1 sm:grid-cols-12 gap-2.5">
                    <div class="sm:col-span-6">
                        <label class="block text-xs font-bold text-slate-800 mb-1.5">Barcode (EAN) <span class="text-rose-500">*</span></label>
                        <div class="flex gap-1.5">
                            <input type="text" id="edit-sku-barcode" required onkeydown="handleSkuBarcodeKeydown(event)" placeholder="Scan or type..." class="w-full bg-slate-50/70 border border-slate-200 rounded-2xl px-3.5 py-2 text-xs font-mono font-semibold text-slate-800 focus:bg-white focus:outline-none focus:ring-2 focus:ring-blue-500">
                            <button type="button" onclick="openInventoryBarcodeScanner()" title="Scan Barcode via Camera" class="px-2.5 py-2 rounded-2xl bg-slate-900 hover:bg-orange-600 text-white flex items-center justify-center transition flex-shrink-0">
                                <svg class="w-4 h-4 text-amber-400" viewBox="0 0 24 24" fill="none">
                                    <path d="M4 7V5a1 1 0 0 1 1-1h3M20 7V5a1 1 0 0 0-1-1h-3M4 17v2a1 1 0 0 0 1 1h3M20 17v2a1 1 0 0 1-1 1h-3" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
                                    <path d="M7 8v8M11 8v8M14 8v8M17 8v8" stroke="#ffffff" stroke-width="1.8" stroke-linecap="round"/>
                                </svg>
                            </button>
                            <button type="button" onclick="generateRandomBarcode()" title="Auto-Generate EAN" class="px-2.5 py-2 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold transition flex-shrink-0">
                                Auto
                            </button>
                        </div>
                    </div>
                    <div class="sm:col-span-3">
                        <label class="block text-xs font-bold text-slate-800 mb-1.5">HSN Code</label>
                        <input type="text" id="edit-sku-hsn" placeholder="1006" class="w-full bg-slate-50/70 border border-slate-200 rounded-2xl px-3 py-2 text-xs font-mono font-semibold text-slate-800 focus:bg-white focus:outline-none focus:ring-2 focus:ring-blue-500">
                    </div>
                    <div class="sm:col-span-3">
                        <label class="block text-xs font-bold text-slate-800 mb-1.5">GST %</label>
                        <select id="edit-sku-gst" class="w-full bg-slate-50/70 border border-slate-200 rounded-2xl px-3 py-2 text-xs font-semibold text-slate-800 focus:bg-white focus:outline-none focus:ring-2 focus:ring-blue-500">
                            <option value="0">0%</option>
                            <option value="5" selected>5%</option>
                            <option value="12">12%</option>
                            <option value="18">18%</option>
                            <option value="28">28%</option>
                        </select>
                    </div>
                </div>
                <input type="hidden" id="edit-sku-id">

                <!-- Row 5: Tiered Slab Pricing Card (Tier 1, Tier 2, Tier 3) -->
                <div class="p-4 rounded-2xl bg-slate-50/80 border border-slate-200/90">
                    <div class="grid grid-cols-3 gap-3">
                        <div>
                            <label class="block text-[11px] font-extrabold text-slate-700 mb-1.5">Tier 1 (2–5) ₹ <span class="text-rose-500">*</span></label>
                            <input type="number" id="edit-sku-tier1" required min="0.01" step="0.01" placeholder="e.g. 7.50" class="w-full bg-white border border-slate-200 rounded-xl px-3 py-2 text-sm font-semibold text-slate-800 placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-blue-500">
                        </div>
                        <div>
                            <label class="block text-[11px] font-extrabold text-orange-600 mb-1.5">Tier 2 (6–15) ₹ <span class="text-rose-500">*</span></label>
                            <input type="number" id="edit-sku-tier2" required min="0.01" step="0.01" placeholder="e.g. 6.50" class="w-full bg-white border border-slate-200 rounded-xl px-3 py-2 text-sm font-semibold text-slate-800 placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-blue-500">
                        </div>
                        <div>
                            <label class="block text-[11px] font-extrabold text-emerald-700 mb-1.5">Tier 3 (16+) ₹ <span class="text-rose-500">*</span></label>
                            <input type="number" id="edit-sku-tier3" required min="0.01" step="0.01" placeholder="e.g. 6.15" class="w-full bg-white border border-slate-200 rounded-xl px-3 py-2 text-sm font-semibold text-slate-800 placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-blue-500">
                        </div>
                    </div>
                </div>

                <!-- Row 6: Product Photos (Multiple Supported) -->
                <div class="p-4 rounded-2xl bg-slate-50/80 border border-slate-200/90 space-y-3">
                    <div class="flex items-center justify-between gap-2">
                        <span class="text-xs font-extrabold text-slate-800">Product Photos (Multiple Supported)</span>
                        <label class="cursor-pointer px-3.5 py-2 rounded-xl bg-orange-600 hover:bg-orange-700 text-white text-xs font-bold flex items-center gap-1.5 shadow-sm transition">
                            <span>+ Upload Photos</span>
                            <input type="file" id="edit-sku-image-file" accept="image/*" multiple onchange="handleSkuMultipleImageUpload(event)" class="hidden">
                        </label>
                    </div>

                    <!-- Thumbnails Strip -->
                    <div id="edit-sku-photos-list" class="flex flex-wrap items-center gap-2.5 min-h-[56px]">
                        <!-- Populated via JS -->
                    </div>

                    <!-- Paste Image URL Input + Add URL Button -->
                    <div class="flex gap-2">
                        <input type="text" id="edit-sku-image-url-input" placeholder="Or paste image URL..." class="flex-1 bg-white border border-slate-200 rounded-2xl px-3.5 py-2 text-xs font-medium text-slate-800 placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-blue-500">
                        <button type="button" onclick="addSkuPhotoFromUrl()" class="px-4 py-2 rounded-2xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold transition whitespace-nowrap">
                            Add URL
                        </button>
                    </div>
                </div>

                <!-- Footer Action Buttons -->
                <div class="pt-2 flex justify-end items-center gap-2.5">
                    <button type="button" onclick="closeInventoryModal()" class="px-5 py-2.5 rounded-2xl bg-slate-100 hover:bg-slate-200 text-sm font-bold text-slate-700 transition">
                        Cancel
                    </button>
                    <button type="submit" class="px-6 py-2.5 rounded-2xl bg-orange-600 hover:bg-orange-700 text-white text-sm font-extrabold shadow-lg shadow-orange-600/25 transition">
                        Save SKU &amp; Slabs
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- MODAL 5: PUT PRODUCT INTO STOCK (QUANTITY PROMPT AFTER SCAN OR BUTTON CLICK) -->
    <div id="put-stock-modal" class="fixed inset-0 z-[70] hidden bg-slate-900/70 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl border border-slate-100">
            <div class="flex items-center justify-between pb-3 mb-4 border-b border-slate-100">
                <div class="flex items-center gap-2">
                    <div class="w-9 h-9 rounded-xl bg-emerald-100 text-emerald-700 flex items-center justify-center">
                        <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none">
                            <path d="M12 3l8 4.5v9L12 21l-8-4.5v-9L12 3Z" fill="#10b981" fill-opacity="0.2" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/>
                            <path d="M12 12l8-4.5M12 12v9M12 12L4 7.5" stroke="currentColor" stroke-width="1.6"/>
                            <circle cx="18" cy="18" r="4" fill="#059669"/>
                            <path d="M18 16.2v3.6M16.2 18h3.6" stroke="#ffffff" stroke-width="1.8" stroke-linecap="round"/>
                        </svg>
                    </div>
                    <div>
                        <h3 class="text-base font-extrabold text-slate-900">Put Product into Stock</h3>
                        <p class="text-[11px] text-slate-400">Enter quantity of packs to add to warehouse</p>
                    </div>
                </div>
                <button type="button" onclick="closePutStockModal()" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 flex items-center justify-center">
                    <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round">
                        <path d="M6 6l12 12M18 6L6 18"/>
                    </svg>
                </button>
            </div>

            <form onsubmit="confirmPutStock(event)" class="space-y-4">
                <input type="hidden" id="put-stock-sku-index" value="-1">

                <div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-200/80 flex items-center gap-3">
                    <img id="put-stock-img" src="https://placehold.co/120x120/d1fae5/047857?text=SKU" alt="Product" class="w-12 h-12 rounded-xl object-cover border border-slate-200 bg-white flex-shrink-0">
                    <div class="min-w-0 flex-1">
                        <div class="flex items-center gap-1.5">
                            <span id="put-stock-bay" class="px-2 py-0.5 rounded bg-emerald-100 text-emerald-800 text-[10px] font-extrabold">Bay A-01</span>
                            <span id="put-stock-barcode" class="text-[11px] font-mono text-slate-400">BAR: 890101</span>
                    <div class="pt-1 flex justify-end gap-2">
                        <button type="button" onclick="closePutStockModal()" class="px-4 py-2.5 rounded-2xl bg-slate-100 hover:bg-slate-200 text-xs font-bold text-slate-700 transition">Cancel</button>
                        <button type="submit" class="px-5 py-2.5 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-extrabold shadow-lg shadow-emerald-600/25 transition">
                            Confirm Put Stock
                        </button>
                    </div>
                </form>
            </div>
        </div>

        <!-- MODAL 6: CONFIRM REMOVE RETAILER -->
        <div id="remove-retailer-modal" class="fixed inset-0 z-[70] hidden bg-slate-900/70 backdrop-blur-sm flex items-center justify-center p-4">
            <div class="bg-white rounded-3xl max-w-sm w-full p-6 shadow-2xl border border-slate-100">
                <div class="flex items-center gap-3 mb-3">
                    <div class="w-10 h-10 rounded-2xl bg-rose-100 text-rose-600 flex items-center justify-center flex-shrink-0">
                        <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                            <path d="M4 7h16M9 7V4.5A1.5 1.5 0 0 1 10.5 3h3A1.5 1.5 0 0 1 15 4.5V7"/>
                            <path d="M6.5 7l1 13a1.5 1.5 0 0 0 1.5 1.4h6a1.5 1.5 0 0 0 1.5-1.4l1-13" fill="currentColor" fill-opacity="0.14"/>
                        </svg>
                    </div>
                    <div>
                        <h3 class="text-base font-extrabold text-slate-900">Remove Buyer?</h3>
                        <p class="text-xs text-slate-500">This buyer will be removed from your ledger.</p>
                    </div>
                </div>
                <div class="p-3 rounded-2xl bg-slate-50 border border-slate-200/80 mb-4">
                    <p id="remove-ret-name" class="text-sm font-bold text-slate-800">Store Name</p>
                    <p id="remove-ret-gstin" class="text-xs font-mono text-slate-500 mt-0.5">GSTIN</p>
                </div>
                <input type="hidden" id="remove-ret-index" value="-1">
                <div class="flex justify-end gap-2">
                    <button type="button" onclick="closeRemoveRetailerModal()" class="px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-xs font-bold text-slate-700 transition">Cancel</button>
                    <button type="button" onclick="confirmRemoveRetailer()" class="px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold shadow-md transition">Remove Buyer</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Application Logic -->
    <script>
        // 1. Mock Wholesale Catalog Data (Indian B2B FMCG & Staples with Tiered Slabs)
        const productsData = [
            { id: 'SKU-101', barcode: '890101', brand: 'Aashirvaad', bay: 'Bay A-01', name: 'Aashirvaad Shudh Chakki Atta (5kg x 6 Packs)', category: 'Staples', pack: '5kg x 6 Packs', wt: 30, hsn: '1101', mrp: 1590, rate: 1340, tier1: 1340, tier2: 1310, tier3: 1280, gst: 5, stock: 85, moq: 1, image: 'https://placehold.co/160x160/fef3c7/b45309?text=Atta+5kg', images: ['https://placehold.co/160x160/fef3c7/b45309?text=Atta+5kg'] },
            { id: 'SKU-102', barcode: '890102', brand: 'Fortune', bay: 'Bay A-02', name: 'Fortune Sunlite Refined Sunflower Oil (1L x 15 Box)', category: 'Edible Oil', pack: '1L x 15 Pouches (Box)', wt: 15, hsn: '1512', mrp: 2250, rate: 1890, tier1: 1890, tier2: 1850, tier3: 1810, gst: 5, stock: 120, moq: 1, image: 'https://placehold.co/160x160/fef9c3/a16207?text=Sunflower+Oil', images: ['https://placehold.co/160x160/fef9c3/a16207?text=Sunflower+Oil'] },
            { id: 'SKU-103', barcode: '890103', brand: 'Tata Tea', bay: 'Bay B-01', name: 'Tata Tea Premium Leaf Wholesale Carton (250g x 40)', category: 'Beverages', pack: '250g x 40 Packs', wt: 10, hsn: '0902', mrp: 5600, rate: 4680, tier1: 4680, tier2: 4590, tier3: 4490, gst: 5, stock: 42, moq: 1, image: 'https://placehold.co/160x160/dcfce7/15803d?text=Tata+Tea', images: ['https://placehold.co/160x160/dcfce7/15803d?text=Tata+Tea'] },
            { id: 'SKU-104', barcode: '890104', brand: 'Nestle Maggi', bay: 'Bay B-04', name: 'Maggi 2-Minute Masala Noodles Master Case (70g x 96)', category: 'FMCG', pack: '70g x 96 Packs', wt: 6.72, hsn: '1902', mrp: 1344, rate: 1120, tier1: 1120, tier2: 1095, tier3: 1070, gst: 12, stock: 64, moq: 1, image: 'https://placehold.co/160x160/fee2e2/b91c1c?text=Maggi+Case', images: ['https://placehold.co/160x160/fee2e2/b91c1c?text=Maggi+Case'] },
            { id: 'SKU-105', barcode: '890105', brand: 'Surf Excel', bay: 'Bay C-01', name: 'Surf Excel Quick Wash Detergent Carton (1kg x 16)', category: 'FMCG', pack: '1kg x 16 Packs', wt: 16, hsn: '3402', mrp: 3520, rate: 2940, tier1: 2940, tier2: 2880, tier3: 2820, gst: 18, stock: 50, moq: 1, image: 'https://placehold.co/160x160/dbeafe/1d4ed8?text=Surf+Excel', images: ['https://placehold.co/160x160/dbeafe/1d4ed8?text=Surf+Excel'] },
            { id: 'SKU-106', barcode: '890106', brand: 'India Gate', bay: 'Bay A-03', name: 'India Gate Rozana Basmati Rice Sack (25kg Jute Bag)', category: 'Staples', pack: '25kg Jute Bag', wt: 25, hsn: '1006', mrp: 2450, rate: 2050, tier1: 2050, tier2: 1990, tier3: 1940, gst: 5, stock: 95, moq: 1, image: 'https://placehold.co/160x160/f3e8ff/6d28d9?text=Basmati+25kg', images: ['https://placehold.co/160x160/f3e8ff/6d28d9?text=Basmati+25kg'] },
            { id: 'SKU-107', barcode: '890107', brand: 'Engine', bay: 'Bay A-05', name: 'Engine Kachi Ghani Mustard Oil Jar Box (1L x 12)', category: 'Edible Oil', pack: '1L x 12 Bottles', wt: 12, hsn: '1514', mrp: 2160, rate: 1820, tier1: 1820, tier2: 1780, tier3: 1740, gst: 5, stock: 74, moq: 1, image: 'https://placehold.co/160x160/ffedd5/c2410c?text=Mustard+Oil', images: ['https://placehold.co/160x160/ffedd5/c2410c?text=Mustard+Oil'] },
            { id: 'SKU-108', barcode: '890108', brand: 'Britannia', bay: 'Bay C-03', name: 'Britannia Marie Gold Biscuit Wholesale Box (250g x 36)', category: 'FMCG', pack: '250g x 36 Packs', wt: 9, hsn: '1905', mrp: 1440, rate: 1190, tier1: 1190, tier2: 1160, tier3: 1130, gst: 18, stock: 110, moq: 1, image: 'https://placehold.co/160x160/fce7f3/be185d?text=Marie+Gold', images: ['https://placehold.co/160x160/fce7f3/be185d?text=Marie+Gold'] },
            { id: 'SKU-109', barcode: '890109', brand: 'Coca-Cola', bay: 'Bay D-02', name: 'Coca-Cola PET Bottle Wholesale Crate (750ml x 24)', category: 'Beverages', pack: '750ml x 24 Bottles', wt: 18, hsn: '2202', mrp: 960, rate: 780, tier1: 780, tier2: 760, tier3: 740, gst: 28, stock: 60, moq: 1, image: 'https://placehold.co/160x160/fee2e2/991b1b?text=Coca-Cola', images: ['https://placehold.co/160x160/fee2e2/991b1b?text=Coca-Cola'] }
        ];

        let currentSkuPhotos = [];

        function getEffectiveTierRate(item, qty) {
            const t1 = Number(item.tier1 || item.rate);
            const t2 = Number(item.tier2 || t1);
            const t3 = Number(item.tier3 || t2);
            if (qty >= 16) return t3;
            if (qty >= 6) return t2;
            return t1;
        }

        // 2. Registered B2B Retailers (Kirana & General Stores)
        const retailersData = [
            { id: 'RET-01', shop: 'Maa Tara Kirana Store', owner: 'Subhash Mondal', phone: '+91 98301 44210', gstin: '19AFKPM4321D1Z8', address: 'Station Road, Egra, Purba Medinipur', creditLimit: 75000, due: 18500 },
            { id: 'RET-02', shop: 'Shree Ganesh Super Mart', owner: 'Prakash Agarwal', phone: '+91 98312 77890', gstin: '19AABCS8812K1Z2', address: 'Contai Road, Egra, West Bengal', creditLimit: 150000, due: 22000 },
            { id: 'RET-03', shop: 'New Bengal Provision Store', owner: 'Tapas Chatterjee', phone: '+91 94330 11298', gstin: '19BGHPC9921L1Z4', address: 'College More, Egra, West Bengal', creditLimit: 50000, due: 8000 },
            { id: 'RET-04', shop: 'Annapurna Wholesale & Retail', owner: 'Sujit Das', phone: '+91 90512 66341', gstin: '19CNPPD5510M1Z9', address: 'Bazar Para, Egra, West Bengal', creditLimit: 100000, due: 0 }
        ];

        // 3. Initial Invoice History
        const invoiceHistory = [
            {
                invNo: 'INV-2026-8491',
                date: '29 Nov 2026',
                retailer: retailersData[0],
                terms: 'UPI',
                items: [
                    { ...productsData[0], qty: 5 },
                    { ...productsData[1], qty: 4 }
                ],
                subtotal: 14260,
                gst: 713,
                discount: 200,
                total: 14773
            }
        ];

        // App State
        let cart = [];
        let activeCategory = 'All';
        let retailerEntryMode = 'select';
        let invoiceCounter = 8492;

        // Format today's live date (e.g., "30 Nov 2026")
        function getFormattedToday() {
            const now = new Date();
            const months = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'];
            const day = String(now.getDate()).padStart(2, '0');
            const month = months[now.getMonth()];
            const year = now.getFullYear();
            return `${day} ${month} ${year}`;
        }

        function syncLiveDate() {
            const todayStr = getFormattedToday();
            const yearStr = new Date().getFullYear();
            const dateEl = document.getElementById('current-date');
            const badgeEl = document.getElementById('header-inv-badge');
            if (dateEl) dateEl.textContent = todayStr;
            if (badgeEl) badgeEl.textContent = `INV-${yearStr}-${invoiceCounter}`;
        }
        let scannerStream = null;
        let barcodeInterval = null;
        let zxingReader = null;
        let scannerTargetMode = 'pos';
        let lastScannedCode = '';
        let lastScanTimestamp = 0;
        let usbInputTimer = null;
        let feedbackTimer = null;

        function playBeep(isError = false) {
            try {
                const ctx = new (window.AudioContext || window.webkitAudioContext)();
                const osc = ctx.createOscillator();
                const gain = ctx.createGain();
                osc.type = isError ? 'sawtooth' : 'sine';
                osc.frequency.setValueAtTime(isError ? 220 : 880, ctx.currentTime);
                gain.gain.setValueAtTime(0.12, ctx.currentTime);
                osc.connect(gain);
                gain.connect(ctx.destination);
                osc.start();
                osc.stop(ctx.currentTime + (isError ? 0.25 : 0.1));
            } catch (e) {}
        }

        // Initialize UI on Load
        document.addEventListener('DOMContentLoaded', () => {
            lucide.createIcons();
            syncLiveDate();
            setInterval(syncLiveDate, 60000);
            renderRetailerDropdown();
            renderProducts();
            renderCart();
            renderRetailersTable();
            renderHistoryTable();
            renderInventoryTable();

            // Mobile sidebar toggle
            document.getElementById('mobile-menu-btn').addEventListener('click', () => {
                const nav = document.getElementById('sidebar-nav');
                nav.classList.toggle('hidden');
                nav.classList.toggle('flex');
            });
        });

        // Toast Helper
        function showToast(message, type = 'success') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            const bgColor = type === 'success' ? 'bg-slate-900 border-emerald-500' : 'bg-rose-900 border-rose-500';
            toast.className = `${bgColor} text-white text-xs font-semibold px-4 py-3 rounded-xl shadow-xl border-l-4 flex items-center gap-2 transition-all duration-300 transform translate-y-2 opacity-0`;
            toast.innerHTML = `<span>${message}</span>`;
            container.appendChild(toast);

            requestAnimationFrame(() => {
                toast.classList.remove('translate-y-2', 'opacity-0');
            });

            setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => toast.remove(), 300);
            }, 2800);
        }

        // Tab Navigation
        function switchTab(tabName) {
            document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
            document.getElementById(`tab-${tabName}`).classList.remove('hidden');

            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('bg-brand-600', 'text-white', 'font-semibold');
                btn.classList.add('text-slate-300', 'font-medium');
            });
            const activeBtn = document.getElementById(`nav-${tabName}`);
            activeBtn.classList.add('bg-brand-600', 'text-white', 'font-semibold');
            activeBtn.classList.remove('text-slate-300', 'font-medium');

            const titles = {
                billing: 'Create B2B Tax Invoice',
                retailers: 'Retailer Ledger & Credit Khata',
                history: 'Generated B2B Invoices',
                inventory: 'Wholesale Hub Inventory'
            };
            document.getElementById('page-title').textContent = titles[tabName];

            // Close mobile nav if open
            if (window.innerWidth < 1024) {
                document.getElementById('sidebar-nav').classList.add('hidden');
                document.getElementById('sidebar-nav').classList.remove('flex');
            }
        }

        // Render Retailer Selector
        function setRetailerEntryMode(mode) {
            retailerEntryMode = mode;
            const selectWrap = document.getElementById('retailer-select-wrapper');
            const manualWrap = document.getElementById('retailer-manual-wrapper');
            const btnSelect = document.getElementById('btn-ret-mode-select');
            const btnManual = document.getElementById('btn-ret-mode-manual');

            if (mode === 'manual') {
                selectWrap.classList.add('hidden');
                manualWrap.classList.remove('hidden');
                btnManual.classList.add('bg-white', 'text-brand-700', 'shadow-sm', 'font-bold');
                btnManual.classList.remove('text-slate-600', 'font-semibold');
                btnSelect.classList.remove('bg-white', 'text-brand-700', 'shadow-sm', 'font-bold');
                btnSelect.classList.add('text-slate-600', 'font-semibold');
                document.getElementById('manual-ret-shop').focus();
            } else {
                manualWrap.classList.add('hidden');
                selectWrap.classList.remove('hidden');
                btnSelect.classList.add('bg-white', 'text-brand-700', 'shadow-sm', 'font-bold');
                btnSelect.classList.remove('text-slate-600', 'font-semibold');
                btnManual.classList.remove('bg-white', 'text-brand-700', 'shadow-sm', 'font-bold');
                btnManual.classList.add('text-slate-600', 'font-semibold');
            }
        }

        function renderRetailerDropdown() {
            const select = document.getElementById('retailer-select');
            if (retailersData.length === 0) {
                select.innerHTML = `<option value="-1">No saved retailers — switch to Manual Type</option>`;
                document.getElementById('retailer-meta').innerHTML = `
                    <span class="text-xs font-semibold text-slate-500">No saved buyers available</span>
                `;
                return;
            }
            select.innerHTML = retailersData.map((r, idx) =>
                `<option value="${idx}">${r.shop} (${r.gstin})</option>`
            ).join('');
            updateSelectedRetailer();
        }

        function updateSelectedRetailer() {
            const idx = parseInt(document.getElementById('retailer-select').value, 10);
            const ret = retailersData[idx];
            const meta = document.getElementById('retailer-meta');
            if (!ret) {
                meta.innerHTML = `<span class="text-xs font-semibold text-slate-500">Select or manually type a buyer</span>`;
                return;
            }
            const availableCredit = ret.creditLimit - ret.due;

            meta.innerHTML = `
                <div>
                    <span class="block text-[10px] uppercase font-bold text-slate-400">GSTIN Verified</span>
                    <span class="text-xs font-bold text-slate-700">${ret.gstin}</span>
                </div>
                <div class="h-6 w-px bg-slate-200 hidden sm:block"></div>
                <div>
                    <span class="block text-[10px] uppercase font-bold text-slate-400">Available Credit</span>
                    <span class="text-xs font-bold ${availableCredit > 10000 ? 'text-emerald-600' : 'text-amber-600'}">₹${availableCredit.toLocaleString('en-IN')}</span>
                </div>
            `;
        }

        // Category Filter
        function setCategory(cat) {
            activeCategory = cat;
            document.querySelectorAll('.cat-pill').forEach(pill => {
                if (pill.textContent.includes(cat) || (cat === 'All' && pill.textContent === 'All Items')) {
                    pill.classList.add('bg-slate-900', 'text-white');
                    pill.classList.remove('bg-white', 'border', 'border-slate-200', 'text-slate-600');
                } else {
                    pill.classList.remove('bg-slate-900', 'text-white');
                    pill.classList.add('bg-white', 'border', 'border-slate-200', 'text-slate-600');
                }
            });
            renderProducts();
        }

        function filterProducts() {
            renderProducts();
        }

        // Render Wholesale Products Grid
        function renderProducts() {
            const query = document.getElementById('product-search').value.trim().toLowerCase();
            const grid = document.getElementById('product-grid');

            if (!query) {
                grid.innerHTML = `
                    <div class="col-span-full py-14 px-6 text-center bg-white rounded-2xl border border-dashed border-slate-300 flex flex-col items-center justify-center">
                        <div class="w-12 h-12 rounded-2xl bg-brand-50 text-brand-600 flex items-center justify-center mb-3">
                            <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none">
                                <path d="M4 7V5a1 1 0 0 1 1-1h3M20 7V5a1 1 0 0 0-1-1h-3M4 17v2a1 1 0 0 0 1 1h3M20 17v2a1 1 0 0 1-1 1h-3" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
                                <path d="M7 8v8M10.5 8v8M14 8v8M17 8v8" stroke="#1e293b" stroke-width="1.8" stroke-linecap="round"/>
                                <path d="M3 12h18" stroke="#f97316" stroke-width="2" stroke-linecap="round"/>
                            </svg>
                        </div>
                        <p class="text-sm font-bold text-slate-800">Ready for Barcode Scan or SKU Search</p>
                        <p class="text-xs text-slate-400 mt-1 max-w-sm">Products are hidden on the billing screen. Scan a carton barcode or type an item name/SKU above to add it to the invoice.</p>
                        <button type="button" onclick="openBarcodeScanner('pos')" class="mt-4 px-4 py-2 rounded-xl bg-slate-900 hover:bg-brand-600 text-white text-xs font-bold inline-flex items-center gap-1.5 transition shadow-sm">
                            <svg class="w-4 h-4 text-amber-400" viewBox="0 0 24 24" fill="none">
                                <path d="M4 7V5a1 1 0 0 1 1-1h3M20 7V5a1 1 0 0 0-1-1h-3M4 17v2a1 1 0 0 0 1 1h3M20 17v2a1 1 0 0 1-1 1h-3" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
                                <path d="M3 12h18" stroke="#f43f5e" stroke-width="2" stroke-linecap="round"/>
                            </svg>
                            <span>Open Barcode Scanner</span>
                        </button>
                    </div>
                `;
                lucide.createIcons();
                return;
            }

            const filtered = productsData.filter(p => {
                const matchesQuery = p.name.toLowerCase().includes(query) ||
                                     p.id.toLowerCase().includes(query) ||
                                     p.barcode.toLowerCase().includes(query) ||
                                     p.hsn.includes(query);
                return matchesQuery;
            });

            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-full py-12 text-center bg-white rounded-2xl border border-dashed border-slate-300">
                        <p class="text-sm font-semibold text-slate-600">No wholesale SKUs match "${query}".</p>
                        <p class="text-xs text-slate-400 mt-1">Try another barcode, SKU code, or product name.</p>
                    </div>
                `;
                return;
            }

            grid.innerHTML = filtered.map(p => {
                const marginPercent = Math.round(((p.mrp - p.rate) / p.mrp) * 100);
                const inCart = cart.find(c => c.id === p.id);
                const fallbackImg = `https://placehold.co/160x160/eef2ff/4f46e5?text=${encodeURIComponent(p.id)}`;
                const imgSrc = p.image || fallbackImg;

                return `
                <div class="bg-white rounded-2xl border border-slate-200 p-4 flex flex-col justify-between hover:border-brand-500 hover:shadow-md transition">
                    <div>
                        <div class="flex items-center justify-between gap-2 mb-2.5">
                            <span class="px-2 py-0.5 rounded-md bg-slate-100 text-slate-600 text-[10px] font-bold">${p.id} • BAR: ${p.barcode}</span>
                            <span class="px-2 py-0.5 rounded-md bg-emerald-50 text-emerald-700 text-[10px] font-bold">${marginPercent}% Margin</span>
                        </div>
                        <div class="flex items-start gap-3">
                            <img src="${imgSrc}" alt="${p.name}" onerror="this.src='${fallbackImg}'" class="w-14 h-14 rounded-xl object-cover border border-slate-100 bg-slate-50 flex-shrink-0">
                            <div class="min-w-0 flex-1">
                                <h4 class="font-bold text-sm text-slate-800 leading-snug line-clamp-2">${p.name}</h4>
                                <p class="text-xs text-slate-500 mt-1">${p.pack}</p>
                            </div>
                        </div>
                    </div>

                    <div class="mt-4 pt-3 border-t border-slate-100 flex items-end justify-between">
                        <div>
                            <div class="flex items-center gap-1.5">
                                <span class="text-base font-extrabold text-slate-900">₹${p.rate.toLocaleString('en-IN')}</span>
                                <span class="text-xs text-slate-400 line-through">₹${p.mrp}</span>
                            </div>
                            <span class="text-[10px] font-medium text-slate-500">+ ${p.gst}% GST • Stock: ${p.stock}</span>
                        </div>

                        ${inCart ? `
                            <div class="flex items-center bg-brand-50 border border-brand-200 rounded-xl overflow-hidden">
                                <button onclick="updateQty('${p.id}', -1)" class="px-2.5 py-1.5 text-brand-700 hover:bg-brand-100 font-bold text-sm">-</button>
                                <span class="px-2 text-xs font-extrabold text-brand-900">${inCart.qty}</span>
                                <button onclick="updateQty('${p.id}', 1)" class="px-2.5 py-1.5 text-brand-700 hover:bg-brand-100 font-bold text-sm">+</button>
                            </div>
                        ` : `
                            <button onclick="addToCart('${p.id}')" class="px-3.5 py-2 rounded-xl bg-slate-900 hover:bg-brand-600 text-white text-xs font-bold transition shadow-sm">
                                + Add Case
                            </button>
                        `}
                    </div>
                </div>
                `;
            }).join('');
        }

        // Cart Actions
        function addToCart(productId) {
            const product = productsData.find(p => p.id === productId);
            const existing = cart.find(c => c.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            renderProducts();
            renderCart();
            showToast(`Added ${product.name} to order`);
        }

        function updateQty(productId, delta) {
            const index = cart.findIndex(c => c.id === productId);
            if (index > -1) {
                cart[index].qty += delta;
                if (cart[index].qty <= 0) {
                    cart.splice(index, 1);
                }
            }
            renderProducts();
            renderCart();
        }

        function clearCart() {
            cart = [];
            document.getElementById('extra-discount').value = 0;
            renderProducts();
            renderCart();
        }

        // Render Order Cart & GST Totals
        function renderCart() {
            const container = document.getElementById('cart-items-container');
            const badge = document.getElementById('cart-count-badge');
            const totalUnits = cart.reduce((acc, item) => acc + item.qty, 0);
            badge.textContent = totalUnits;

            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="h-full flex flex-col items-center justify-center text-center py-10 px-4">
                        <div class="w-12 h-12 rounded-2xl bg-slate-100 flex items-center justify-center text-slate-400 mb-3">
                            <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none">
                                <path d="M12 3l8.5 4.5-8.5 4.5-8.5-4.5L12 3Z" fill="#6366f1" fill-opacity="0.16" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/>
                                <path d="M3.5 7.5v9L12 21l8.5-4.5v-9" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/>
                                <path d="M12 12v9" stroke="#f97316" stroke-width="1.8" stroke-linecap="round"/>
                            </svg>
                        </div>
                        <p class="text-sm font-bold text-slate-700">Your B2B Order Cart is Empty</p>
                        <p class="text-xs text-slate-400 mt-1">Scan a carton barcode or search an SKU to start generating a GST invoice.</p>
                    </div>
                `;
                lucide.createIcons();
            } else {
                container.innerHTML = cart.map(item => {
                    const unitRate = getEffectiveTierRate(item, item.qty);
                    item.rate = unitRate;
                    const slabTag = item.qty >= 16 ? 'Tier 3 (16+)' : (item.qty >= 6 ? 'Tier 2 (6–15)' : 'Tier 1');
                    const lineTaxable = unitRate * item.qty;
                    const lineGst = (lineTaxable * item.gst) / 100;
                    return `
                    <div class="p-3 rounded-xl bg-slate-50 border border-slate-200/80 flex items-center justify-between gap-3">
                        <div class="min-w-0 flex-1">
                            <p class="text-xs font-bold text-slate-800 truncate">${item.name}</p>
                            <p class="text-[11px] text-slate-500 mt-0.5">₹${unitRate} × ${item.qty} (${slabTag}) • GST ${item.gst}% (+₹${lineGst.toFixed(0)})</p>
                        </div>
                        <div class="flex items-center gap-2">
                            <div class="flex items-center bg-white border border-slate-200 rounded-lg">
                                <button onclick="updateQty('${item.id}', -1)" class="px-2 py-1 text-slate-600 hover:bg-slate-100 font-bold text-xs">-</button>
                                <span class="px-2 text-xs font-bold text-slate-800">${item.qty}</span>
                                <button onclick="updateQty('${item.id}', 1)" class="px-2 py-1 text-slate-600 hover:bg-slate-100 font-bold text-xs">+</button>
                            </div>
                            <span class="text-xs font-extrabold text-slate-900 w-16 text-right">₹${lineTaxable.toLocaleString('en-IN')}</span>
                        </div>
                    </div>
                    `;
                }).join('');
            }

            // Calculate Financial Summary
            let subtotal = 0;
            let totalGst = 0;
            let mrpTotal = 0;

            cart.forEach(item => {
                const unitRate = getEffectiveTierRate(item, item.qty);
                const lineVal = unitRate * item.qty;
                subtotal += lineVal;
                totalGst += (lineVal * item.gst) / 100;
                mrpTotal += (item.mrp || unitRate * 1.15) * item.qty;
            });

            const discount = Math.max(0, parseFloat(document.getElementById('extra-discount').value) || 0);
            const savings = Math.max(0, mrpTotal - subtotal);
            const grandTotal = Math.max(0, subtotal + totalGst - discount);

            document.getElementById('summary-subtotal').textContent = `₹${subtotal.toLocaleString('en-IN', { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`;
            document.getElementById('summary-gst').textContent = `₹${totalGst.toLocaleString('en-IN', { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`;
            document.getElementById('summary-savings').textContent = `₹${savings.toLocaleString('en-IN', { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`;
            document.getElementById('summary-discount').textContent = `-₹${discount.toLocaleString('en-IN', { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`;
            document.getElementById('summary-total').textContent = `₹${grandTotal.toLocaleString('en-IN', { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`;

            updateUpiQrDisplay(grandTotal);
        }

        function buildUpiUri(amount) {
            const amtStr = Number(amount || 0).toFixed(2);
            const base = `upi://pay?pa=amit7074525@ibl&pn=${encodeURIComponent('Apnamart24 B2B')}&cu=INR`;
            return Number(amount) > 0 ? `${base}&am=${amtStr}` : base;
        }

        function renderQrIntoElement(containerEl, text, size = 84) {
            if (!containerEl) return;
            containerEl.innerHTML = '';
            if (typeof QRCode !== 'undefined') {
                new QRCode(containerEl, {
                    text: text,
                    width: size,
                    height: size,
                    colorDark: '#0f172a',
                    colorLight: '#ffffff',
                    correctLevel: QRCode.CorrectLevel.M
                });
            } else {
                const img = document.createElement('img');
                img.src = `https://api.qrserver.com/v1/create-qr-code/?size=${size}x${size}&data=${encodeURIComponent(text)}`;
                img.alt = 'UPI QR amit7074525@ibl';
                img.className = 'w-full h-full object-contain';
                containerEl.appendChild(img);
            }
        }

        function updateUpiQrDisplay(amountOverride = null) {
            const mode = document.getElementById('payment-mode')?.value || 'UPI';
            const panel = document.getElementById('upi-qr-panel');
            if (!panel) return;

            if (mode !== 'UPI') {
                panel.classList.add('hidden');
                return;
            }

            panel.classList.remove('hidden');
            let amount = amountOverride;
            if (amount === null) {
                const totalText = (document.getElementById('summary-total')?.textContent || '0').replace(/[^0-9.]/g, '');
                amount = parseFloat(totalText) || 0;
            }

            const amtLabel = document.getElementById('upi-qr-amount-label');
            if (amtLabel) {
                amtLabel.textContent = `₹${amount.toLocaleString('en-IN', { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`;
            }

            const upiUri = buildUpiUri(amount);
            renderQrIntoElement(document.getElementById('upi-qr-code-box'), upiUri, 84);
        }

        function handlePaymentModeChange() {
            updateUpiQrDisplay();
            const mode = document.getElementById('payment-mode')?.value;
            if (mode === 'UPI') {
                showToast('UPI QR generated for amit7074525@ibl');
            }
        }

        // Generate B2B Tax Invoice
        function generateInvoice() {
            if (cart.length === 0) {
                showToast('Please scan or add at least one product before generating an invoice!', 'error');
                return;
            }

            let retailer;
            if (retailerEntryMode === 'manual') {
                const shopName = document.getElementById('manual-ret-shop').value.trim();
                if (!shopName) {
                    showToast('Please enter the Retailer / Store Name!', 'error');
                    document.getElementById('manual-ret-shop').focus();
                    return;
                }
                const ownerRaw = document.getElementById('manual-ret-owner').value.trim() || 'Walk-in Buyer';
                const gstinRaw = document.getElementById('manual-ret-gstin').value.trim().toUpperCase() || 'UNREGISTERED (B2C/URP)';
                const addrRaw = document.getElementById('manual-ret-address').value.trim() || 'Egra, Purba Medinipur, West Bengal';

                retailer = {
                    id: 'MANUAL',
                    shop: shopName,
                    owner: ownerRaw,
                    phone: '',
                    gstin: gstinRaw,
                    address: addrRaw,
                    creditLimit: 0,
                    due: 0
                };
            } else {
                const retIdx = document.getElementById('retailer-select').value;
                retailer = retailersData[retIdx];
            }

            const terms = document.getElementById('payment-mode').value;
            const discount = Math.max(0, parseFloat(document.getElementById('extra-discount').value) || 0);

            let subtotal = 0;
            let totalGst = 0;
            cart.forEach(item => {
                const unitRate = getEffectiveTierRate(item, item.qty);
                item.rate = unitRate;
                const lineVal = unitRate * item.qty;
                subtotal += lineVal;
                totalGst += (lineVal * item.gst) / 100;
            });
            const grandTotal = Math.max(0, subtotal + totalGst - discount);
            const liveDate = getFormattedToday();
            const liveYear = new Date().getFullYear();

            const invObj = {
                invNo: `INV-${liveYear}-${invoiceCounter++}`,
                date: liveDate,
                retailer: retailer,
                terms: terms,
                items: JSON.parse(JSON.stringify(cart)),
                subtotal: subtotal,
                gst: totalGst,
                discount: discount,
                total: grandTotal
            };

            syncLiveDate();

            // Update retailer credit due if Credit selected for a saved retailer
            if (retailerEntryMode === 'select' && terms.includes('Credit')) {
                retailer.due += Math.round(grandTotal);
                renderRetailersTable();
                updateSelectedRetailer();
            }

            invoiceHistory.unshift(invObj);
            renderHistoryTable();
            openInvoicePreview(invObj);
            clearCart();
            showToast(`Invoice ${invObj.invNo} generated successfully!`);
        }

        // Open Invoice Modal
        function openInvoicePreview(inv) {
            document.getElementById('inv-modal-number').textContent = inv.invNo;
            document.getElementById('inv-modal-date').textContent = inv.date;
            document.getElementById('inv-modal-terms').textContent = inv.terms;
            document.getElementById('inv-modal-store').textContent = inv.retailer.shop;
            document.getElementById('inv-modal-owner').textContent = inv.retailer.phone
                ? `Prop: ${inv.retailer.owner} • ${inv.retailer.phone}`
                : `Prop / Contact: ${inv.retailer.owner}`;
            document.getElementById('inv-modal-address').textContent = inv.retailer.address;
            document.getElementById('inv-modal-gstin').textContent = inv.retailer.gstin;

            const itemsBody = document.getElementById('inv-modal-items');
            itemsBody.innerHTML = inv.items.map((item, idx) => {
                const taxable = item.rate * item.qty;
                const gstAmt = (taxable * item.gst) / 100;
                const totalLine = taxable + gstAmt;
                return `
                <tr>
                    <td class="py-2 px-2">${idx + 1}</td>
                    <td class="py-2 px-2 font-semibold text-slate-800">${item.name} <span class="block text-[10px] font-normal text-slate-500">${item.pack}</span></td>
                    <td class="py-2 px-2">${item.hsn}</td>
                    <td class="py-2 px-2 text-center font-bold">${item.qty}</td>
                    <td class="py-2 px-2 text-right">₹${item.rate.toFixed(2)}</td>
                    <td class="py-2 px-2 text-right">${item.gst}%</td>
                    <td class="py-2 px-2 text-right font-bold">₹${totalLine.toFixed(2)}</td>
                </tr>
                `;
            }).join('');

            const halfGst = inv.gst / 2;
            document.getElementById('inv-modal-subtotal').textContent = `₹${inv.subtotal.toFixed(2)}`;
            document.getElementById('inv-modal-cgst').textContent = `₹${halfGst.toFixed(2)}`;
            document.getElementById('inv-modal-sgst').textContent = `₹${halfGst.toFixed(2)}`;
            document.getElementById('inv-modal-disc').textContent = `-₹${inv.discount.toFixed(2)}`;
            document.getElementById('inv-modal-total').textContent = `₹${inv.total.toLocaleString('en-IN', { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`;

            const invQrWrap = document.getElementById('inv-modal-qr-wrap');
            if (invQrWrap) {
                if (inv.terms === 'UPI') {
                    invQrWrap.classList.remove('hidden');
                    invQrWrap.classList.add('flex');
                    renderQrIntoElement(document.getElementById('inv-modal-qr-box'), buildUpiUri(inv.total), 72);
                } else {
                    invQrWrap.classList.add('hidden');
                    invQrWrap.classList.remove('flex');
                }
            }

            document.getElementById('invoice-modal').classList.remove('hidden');
        }

        function closeInvoiceModal() {
            document.getElementById('invoice-modal').classList.add('hidden');
        }

        // Render Retailers Table
        function renderRetailersTable() {
            const tbody = document.getElementById('retailers-table-body');
            let totalDue = 0;

            tbody.innerHTML = retailersData.map((r, idx) => {
                totalDue += r.due;
                return `
                <tr class="hover:bg-slate-50">
                    <td class="py-3 px-4">
                        <p class="font-bold text-slate-800">${r.shop}</p>
                        <p class="text-xs text-slate-500">${r.owner} • ${r.phone}</p>
                    </td>
                    <td class="py-3 px-4 font-mono text-xs font-semibold text-slate-700">${r.gstin}</td>
                    <td class="py-3 px-4 text-xs text-slate-600">${r.address}</td>
                    <td class="py-3 px-4 text-xs font-semibold text-slate-700">₹${r.creditLimit.toLocaleString('en-IN')}</td>
                    <td class="py-3 px-4">
                        <span class="px-2.5 py-1 rounded-full text-xs font-bold ${r.due > 0 ? 'bg-amber-50 text-amber-700' : 'bg-emerald-50 text-emerald-700'}">
                            ₹${r.due.toLocaleString('en-IN')}
                        </span>
                    </td>
                    <td class="py-3 px-4 text-right">
                        <div class="inline-flex items-center justify-end gap-1.5">
                            <button onclick="selectRetailerForBilling(${idx})" class="px-3 py-1.5 rounded-lg bg-brand-50 hover:bg-brand-100 text-brand-700 text-xs font-bold transition">
                                Bill Now
                            </button>
                            <button onclick="openRemoveRetailerModal(${idx})" title="Remove Buyer" class="px-2.5 py-1.5 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-600 text-xs font-bold inline-flex items-center gap-1 transition">
                                <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                                    <path d="M4 7h16M9 7V4.5A1.5 1.5 0 0 1 10.5 3h3A1.5 1.5 0 0 1 15 4.5V7"/>
                                    <path d="M6.5 7l1 13a1.5 1.5 0 0 0 1.5 1.4h6a1.5 1.5 0 0 0 1.5-1.4l1-13" fill="currentColor" fill-opacity="0.12"/>
                                </svg>
                                <span>Remove</span>
                            </button>
                        </div>
                    </td>
                </tr>
                `;
            }).join('');

            if (retailersData.length === 0) {
                tbody.innerHTML = `
                    <tr>
                        <td colspan="6" class="py-10 text-center text-xs text-slate-400">
                            No registered Kirana or B2B buyers found. Click "+ Add Buyer" to register one.
                        </td>
                    </tr>
                `;
            }

            document.getElementById('stat-total-retailers').textContent = retailersData.length;
            document.getElementById('stat-total-credit').textContent = `₹${totalDue.toLocaleString('en-IN')}`;
        }

        function openRemoveRetailerModal(idx) {
            const ret = retailersData[idx];
            if (!ret) return;
            document.getElementById('remove-ret-index').value = idx;
            document.getElementById('remove-ret-name').textContent = `${ret.shop} (${ret.owner})`;
            document.getElementById('remove-ret-gstin').textContent = `GSTIN: ${ret.gstin} • Due: ₹${ret.due.toLocaleString('en-IN')}`;
            document.getElementById('remove-retailer-modal').classList.remove('hidden');
        }

        function closeRemoveRetailerModal() {
            document.getElementById('remove-retailer-modal').classList.add('hidden');
        }

        function confirmRemoveRetailer() {
            const idx = parseInt(document.getElementById('remove-ret-index').value, 10);
            const ret = retailersData[idx];
            if (!ret) return;
            const removedName = ret.shop;
            retailersData.splice(idx, 1);
            renderRetailerDropdown();
            renderRetailersTable();
            closeRemoveRetailerModal();
            if (retailersData.length === 0 && retailerEntryMode === 'select') {
                setRetailerEntryMode('manual');
            }
            showToast(`Removed ${removedName} from Registered Buyers`);
        }

        function selectRetailerForBilling(idx) {
            document.getElementById('retailer-select').value = idx;
            updateSelectedRetailer();
            switchTab('billing');
        }

        // Render Invoice History Table
        function renderHistoryTable() {
            const tbody = document.getElementById('history-table-body');
            tbody.innerHTML = invoiceHistory.map((inv, idx) => `
                <tr class="hover:bg-slate-50">
                    <td class="py-3 px-4 font-bold text-brand-600">${inv.invNo}</td>
                    <td class="py-3 px-4 text-xs text-slate-600">${inv.date}</td>
                    <td class="py-3 px-4">
                        <p class="font-bold text-slate-800">${inv.retailer.shop}</p>
                        <p class="text-[11px] text-slate-400">${inv.retailer.gstin}</p>
                    </td>
                    <td class="py-3 px-4 text-xs font-semibold text-slate-700">${inv.items.length} SKUs</td>
                    <td class="py-3 px-4 text-xs font-medium text-slate-600">${inv.terms}</td>
                    <td class="py-3 px-4 font-extrabold text-slate-900">₹${inv.total.toLocaleString('en-IN', { minimumFractionDigits: 2 })}</td>
                    <td class="py-3 px-4 text-right">
                        <button onclick="openInvoicePreview(invoiceHistory[${idx}])" class="px-3 py-1.5 rounded-lg bg-slate-900 hover:bg-brand-600 text-white text-xs font-semibold transition">
                            View / Print
                        </button>
                    </td>
                </tr>
            `).join('');
        }

        // Render Inventory Table
        function renderInventoryTable() {
            const tbody = document.getElementById('inventory-table-body');
            const query = (document.getElementById('inventory-search')?.value || '').trim().toLowerCase();
            const stockFilter = document.getElementById('inventory-stock-filter')?.value || 'all';
            const badge = document.getElementById('inv-total-badge');

            const filteredWithIdx = productsData
                .map((p, idx) => ({ p, idx }))
                .filter(({ p }) => {
                    const matchesQuery = !query ||
                        p.name.toLowerCase().includes(query) ||
                        (p.brand || '').toLowerCase().includes(query) ||
                        (p.bay || '').toLowerCase().includes(query) ||
                        p.id.toLowerCase().includes(query) ||
                        p.barcode.toLowerCase().includes(query);
                    const matchesStock = stockFilter === 'all' ||
                        (stockFilter === 'in' && p.stock > 50) ||
                        (stockFilter === 'low' && p.stock <= 50);
                    return matchesQuery && matchesStock;
                });

            if (badge) {
                badge.textContent = `${filteredWithIdx.length} of ${productsData.length} SKUs`;
            }

            if (filteredWithIdx.length === 0) {
                tbody.innerHTML = `
                    <tr>
                        <td colspan="8" class="py-10 text-center text-xs text-slate-400">
                            No matching SKUs found in Wholesale Hub Inventory.
                        </td>
                    </tr>
                `;
                return;
            }

            tbody.innerHTML = filteredWithIdx.map(({ p, idx }) => {
                const fallbackImg = `https://placehold.co/120x120/ffedd5/ea580c?text=${encodeURIComponent(p.id)}`;
                const photoList = (Array.isArray(p.images) && p.images.length > 0) ? p.images : [p.image || fallbackImg];
                const imgSrc = photoList[0];
                const extraPhotos = photoList.length > 1 ? `<span class="absolute -bottom-1 -right-1 px-1.5 py-0.2 bg-slate-900 text-white text-[9px] font-bold rounded-full">+${photoList.length - 1}</span>` : '';
                const t1 = p.tier1 || p.rate;
                const t2 = p.tier2 || t1;
                const t3 = p.tier3 || t2;
                return `
                <tr class="hover:bg-slate-50">
                    <td class="py-3 px-4">
                        <div class="flex items-center gap-3">
                            <div class="relative flex-shrink-0">
                                <img src="${imgSrc}" alt="${p.name}" onerror="this.src='${fallbackImg}'" class="w-12 h-12 rounded-xl object-cover border border-slate-200 bg-slate-50">
                                ${extraPhotos}
                            </div>
                            <div>
                                <div class="flex items-center gap-1.5">
                                    <span class="px-1.5 py-0.5 rounded bg-orange-50 text-orange-700 text-[10px] font-extrabold">${p.brand || 'Wholesale'}</span>
                                    <span class="text-[10px] font-mono text-slate-400">${p.id}</span>
                                </div>
                                <p class="font-bold text-slate-800 mt-0.5">${p.name}</p>
                                <p class="text-[11px] text-slate-400 font-mono">BAR: ${p.barcode}</p>
                            </div>
                        </div>
                    </td>
                    <td class="py-3 px-4 text-xs">
                        <span class="block font-bold text-slate-700">${p.bay || 'Bay A-01'}</span>
                        <span class="font-mono text-[11px] text-slate-400">HSN: ${p.hsn || '1006'}</span>
                    </td>
                    <td class="py-3 px-4 text-xs font-semibold text-slate-600">${p.wt ? p.wt + ' kg' : p.pack}</td>
                    <td class="py-3 px-4 text-[11px] text-slate-500">
                        <span class="block font-semibold text-orange-600">T2 (6-15): ₹${t2}</span>
                        <span class="block font-semibold text-emerald-700">T3 (16+): ₹${t3}</span>
                    </td>
                    <td class="py-3 px-4 font-extrabold text-slate-900">₹${t1}</td>
                    <td class="py-3 px-4 text-xs font-semibold text-brand-600">${p.gst}%</td>
                    <td class="py-3 px-4">
                        <span class="px-2.5 py-1 rounded-full text-xs font-bold ${p.stock > 50 ? 'bg-emerald-50 text-emerald-700' : 'bg-amber-50 text-amber-700'}">
                            ${p.stock} Packs
                        </span>
                    </td>
                    <td class="py-3 px-4 text-right">
                        <div class="inline-flex items-center gap-1.5">
                            <button onclick="openPutStockModal(${idx})" title="Put Product into Stock" class="px-2.5 py-1.5 rounded-lg bg-emerald-50 hover:bg-emerald-100 text-emerald-700 text-xs font-bold transition">
                                + Put Stock
                            </button>
                            <button onclick="openInventoryModal(${idx})" class="px-3 py-1.5 rounded-lg bg-brand-50 hover:bg-brand-100 text-brand-700 text-xs font-bold transition">
                                Edit
                            </button>
                            <button onclick="deleteInventoryItem(${idx})" class="p-1.5 rounded-lg text-rose-500 hover:bg-rose-50 transition" title="Delete SKU">
                                <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                                    <path d="M4 7h16M9 7V4.5A1.5 1.5 0 0 1 10.5 3h3A1.5 1.5 0 0 1 15 4.5V7"/>
                                    <path d="M6.5 7l1 13a1.5 1.5 0 0 0 1.5 1.4h6a1.5 1.5 0 0 0 1.5-1.4l1-13" fill="currentColor" fill-opacity="0.12"/>
                                </svg>
                            </button>
                        </div>
                    </td>
                </tr>
                `;
            }).join('');
            lucide.createIcons();
        }

        function openPutStockScanner() {
            openBarcodeScanner('putstock');
        }

        function openPutStockModal(idx) {
            const item = productsData[idx];
            if (!item) return;
            document.getElementById('put-stock-sku-index').value = idx;
            document.getElementById('put-stock-name').textContent = item.name;
            document.getElementById('put-stock-bay').textContent = item.bay || 'Bay A-01';
            document.getElementById('put-stock-barcode').textContent = `BAR: ${item.barcode}`;
            const fallbackImg = `https://placehold.co/120x120/d1fae5/047857?text=${encodeURIComponent(item.id)}`;
            document.getElementById('put-stock-img').src = (item.images && item.images[0]) || item.image || fallbackImg;
            document.getElementById('put-stock-current').textContent = `${item.stock} Packs`;
            const qtyInput = document.getElementById('put-stock-qty');
            qtyInput.value = 1;
            updatePutStockPreview();
            document.getElementById('put-stock-modal').classList.remove('hidden');
            lucide.createIcons();
            setTimeout(() => {
                qtyInput.focus();
                qtyInput.select();
            }, 80);
        }

        function closePutStockModal() {
            document.getElementById('put-stock-modal').classList.add('hidden');
        }

        function updatePutStockPreview() {
            const idx = parseInt(document.getElementById('put-stock-sku-index').value, 10);
            const item = productsData[idx];
            if (!item) return;
            const addQty = Math.max(0, parseInt(document.getElementById('put-stock-qty').value, 10) || 0);
            document.getElementById('put-stock-new-total').textContent = `${item.stock + addQty} Packs`;
        }

        function addPutStockPreset(val) {
            const input = document.getElementById('put-stock-qty');
            const current = Math.max(0, parseInt(input.value, 10) || 0);
            input.value = current + val;
            updatePutStockPreview();
            input.focus();
        }

        function confirmPutStock(e) {
            e.preventDefault();
            const idx = parseInt(document.getElementById('put-stock-sku-index').value, 10);
            const item = productsData[idx];
            const addQty = parseInt(document.getElementById('put-stock-qty').value, 10);
            if (!item || !addQty || addQty <= 0) {
                showToast('Please enter a valid pack quantity!', 'error');
                return;
            }
            item.stock += addQty;
            renderInventoryTable();
            renderProducts();
            closePutStockModal();
            playBeep(false);
            showToast(`Added +${addQty} packs to ${item.name} (Total: ${item.stock})`);
        }

        function quickRestockItem(idx, addQty = 10) {
            const item = productsData[idx];
            if (!item) return;
            item.stock += addQty;
            renderInventoryTable();
            renderProducts();
            showToast(`Restocked +${addQty} packs for ${item.name} (Total: ${item.stock})`);
        }

        function renderSkuPhotoThumbnails() {
            const list = document.getElementById('edit-sku-photos-list');
            if (!list) return;
            if (currentSkuPhotos.length === 0) {
                list.innerHTML = `
                    <div class="w-14 h-14 rounded-2xl bg-orange-50 border border-orange-200/80 flex items-center justify-center text-[10px] font-extrabold text-orange-600 select-none">
                        New SKU
                    </div>
                `;
                return;
            }
            list.innerHTML = currentSkuPhotos.map((src, i) => `
                <div class="relative w-14 h-14 group">
                    <img src="${src}" alt="SKU Photo ${i + 1}" onerror="this.src='https://placehold.co/120x120/ffedd5/ea580c?text=SKU'" class="w-14 h-14 rounded-2xl object-cover border border-slate-200 bg-white shadow-sm">
                    <button type="button" onclick="removeSkuPhoto(${i})" title="Remove photo" class="absolute -top-1.5 -right-1.5 w-5 h-5 rounded-full bg-rose-600 hover:bg-rose-700 text-white text-[11px] font-extrabold flex items-center justify-center shadow">
                        ×
                    </button>
                </div>
            `).join('');
        }

        function removeSkuPhoto(idx) {
            currentSkuPhotos.splice(idx, 1);
            renderSkuPhotoThumbnails();
        }

        function addSkuPhotoFromUrl() {
            const input = document.getElementById('edit-sku-image-url-input');
            const url = input.value.trim();
            if (!url) {
                showToast('Please paste an image URL first', 'error');
                input.focus();
                return;
            }
            currentSkuPhotos.push(url);
            input.value = '';
            renderSkuPhotoThumbnails();
            showToast('Image URL added!');
        }

        function handleSkuMultipleImageUpload(event) {
            const files = Array.from(event.target.files || []);
            if (files.length === 0) return;

            let processedCount = 0;
            files.forEach(file => {
                const reader = new FileReader();
                reader.onload = function(e) {
                    const img = new Image();
                    img.onload = function() {
                        const canvas = document.createElement('canvas');
                        const maxDim = 260;
                        let w = img.width;
                        let h = img.height;
                        if (w > h && w > maxDim) {
                            h = Math.round((h * maxDim) / w);
                            w = maxDim;
                        } else if (h > maxDim) {
                            w = Math.round((w * maxDim) / h);
                            h = maxDim;
                        }
                        canvas.width = w;
                        canvas.height = h;
                        canvas.getContext('2d').drawImage(img, 0, 0, w, h);
                        currentSkuPhotos.push(canvas.toDataURL('image/jpeg', 0.84));
                        processedCount++;
                        if (processedCount === files.length) {
                            renderSkuPhotoThumbnails();
                            showToast(`Uploaded ${files.length} photo(s)!`);
                        }
                    };
                    img.src = e.target.result;
                };
                reader.readAsDataURL(file);
            });
            event.target.value = '';
        }

        function deleteInventoryItem(idx) {
            const item = productsData[idx];
            if (!item) return;
            productsData.splice(idx, 1);
            cart = cart.filter(c => c.id !== item.id);
            renderInventoryTable();
            renderProducts();
            renderCart();
            showToast(`Deleted ${item.name}`);
        }

        // Inventory Edit & Add Modal Controls
        function openInventoryModal(idx = -1) {
            const modal = document.getElementById('inventory-modal');
            const title = document.getElementById('inv-modal-title');
            document.getElementById('edit-sku-index').value = idx;
            document.getElementById('edit-sku-image-file').value = '';
            document.getElementById('edit-sku-image-url-input').value = '';

            if (idx >= 0) {
                const p = productsData[idx];
                title.textContent = `Edit Wholesale SKU (${p.id})`;
                document.getElementById('edit-sku-id').value = p.id;
                document.getElementById('edit-sku-brand').value = p.brand || '';
                document.getElementById('edit-sku-bay').value = p.bay || 'Bay A-01';
                document.getElementById('edit-sku-name').value = p.name;
                document.getElementById('edit-sku-stock').value = p.stock;
                document.getElementById('edit-sku-wt').value = p.wt || '';
                document.getElementById('edit-sku-barcode').value = p.barcode;
                document.getElementById('edit-sku-hsn').value = p.hsn || '1006';
                document.getElementById('edit-sku-gst').value = p.gst;
                document.getElementById('edit-sku-tier1').value = p.tier1 || p.rate;
                document.getElementById('edit-sku-tier2').value = p.tier2 || p.rate;
                document.getElementById('edit-sku-tier3').value = p.tier3 || p.rate;
                currentSkuPhotos = Array.isArray(p.images) ? [...p.images] : (p.image ? [p.image] : []);
            } else {
                const nextNum = 101 + productsData.length;
                title.textContent = 'Add New Wholesale SKU';
                document.getElementById('edit-sku-id').value = `SKU-${nextNum}`;
                document.getElementById('edit-sku-brand').value = '';
                document.getElementById('edit-sku-bay').value = 'Bay A-01';
                document.getElementById('edit-sku-name').value = '';
                document.getElementById('edit-sku-stock').value = '';
                document.getElementById('edit-sku-wt').value = '';
                document.getElementById('edit-sku-barcode').value = `890${nextNum}`;
                document.getElementById('edit-sku-hsn').value = '1006';
                document.getElementById('edit-sku-gst').value = '5';
                document.getElementById('edit-sku-tier1').value = '';
                document.getElementById('edit-sku-tier2').value = '';
                document.getElementById('edit-sku-tier3').value = '';
                currentSkuPhotos = [];
            }
            renderSkuPhotoThumbnails();
            modal.classList.remove('hidden');
            lucide.createIcons();
        }

        function closeInventoryModal() {
            document.getElementById('inventory-modal').classList.add('hidden');
        }

        function saveInventoryItem(e) {
            e.preventDefault();
            const idx = parseInt(document.getElementById('edit-sku-index').value, 10);
            const newBarcode = document.getElementById('edit-sku-barcode').value.trim();

            // Prevent duplicate barcodes across different SKUs
            const duplicateBarcode = productsData.find((p, i) => i !== idx && p.barcode.trim().toUpperCase() === newBarcode.toUpperCase());
            if (duplicateBarcode) {
                playBeep(true);
                showToast(`Barcode "${newBarcode}" is already assigned to ${duplicateBarcode.name}!`, 'error');
                document.getElementById('edit-sku-barcode').focus();
                return;
            }

            const skuId = (document.getElementById('edit-sku-id').value || `SKU-${101 + productsData.length}`).trim().toUpperCase();
            const brand = document.getElementById('edit-sku-brand').value.trim();
            const bay = document.getElementById('edit-sku-bay').value.trim();
            const fullName = document.getElementById('edit-sku-name').value.trim();
            const stockVal = parseInt(document.getElementById('edit-sku-stock').value, 10) || 0;
            const wtVal = parseFloat(document.getElementById('edit-sku-wt').value) || 0;
            const tier1Val = parseFloat(document.getElementById('edit-sku-tier1').value);
            const tier2Val = parseFloat(document.getElementById('edit-sku-tier2').value);
            const tier3Val = parseFloat(document.getElementById('edit-sku-tier3').value);
            const primaryImg = currentSkuPhotos[0] || `https://placehold.co/160x160/ffedd5/ea580c?text=${encodeURIComponent(brand || skuId)}`;

            const existingMrp = idx >= 0 ? productsData[idx].mrp : Math.round(tier1Val * 1.18);

            const itemObj = {
                id: skuId,
                barcode: newBarcode,
                brand: brand,
                bay: bay,
                name: fullName,
                image: primaryImg,
                images: [...currentSkuPhotos],
                category: idx >= 0 ? productsData[idx].category : 'Wholesale',
                pack: wtVal > 0 ? `${wtVal} kg Pack` : 'Wholesale Pack',
                wt: wtVal,
                hsn: document.getElementById('edit-sku-hsn').value.trim() || '1006',
                mrp: existingMrp,
                rate: tier1Val,
                tier1: tier1Val,
                tier2: tier2Val,
                tier3: tier3Val,
                gst: parseInt(document.getElementById('edit-sku-gst').value, 10) || 5,
                stock: stockVal,
                moq: 1
            };

            if (idx >= 0) {
                const oldId = productsData[idx].id;
                productsData[idx] = itemObj;
                const cartIdx = cart.findIndex(c => c.id === oldId);
                if (cartIdx > -1) {
                    cart[cartIdx] = { ...itemObj, qty: cart[cartIdx].qty };
                }
                showToast(`Updated ${itemObj.name} & slabs`);
            } else {
                productsData.push(itemObj);
                showToast(`Added ${itemObj.name} & slabs to inventory`);
            }

            renderInventoryTable();
            renderProducts();
            renderCart();
            closeInventoryModal();
        }

        function handleSkuBarcodeKeydown(e) {
            // Prevent USB barcode scanner's trailing Enter key from prematurely submitting the form
            if (e.key === 'Enter') {
                e.preventDefault();
                playBeep(false);
                document.getElementById('edit-sku-name').focus();
            }
        }

        function showScannerBanner(text, isError = false) {
            const banner = document.getElementById('scanner-feedback-banner');
            if (!banner) return;
            clearTimeout(feedbackTimer);
            banner.textContent = text;
            banner.className = `absolute inset-x-4 top-12 px-3 py-2 rounded-xl text-xs font-extrabold text-center shadow-lg transition-all ${
                isError
                    ? 'bg-rose-600 text-white border border-rose-300'
                    : 'bg-emerald-600 text-white border border-emerald-300'
            }`;
            feedbackTimer = setTimeout(() => {
                banner.classList.add('hidden');
            }, 2200);
        }

        function processScannedCode(code, isAuto = false) {
            const cleanCode = code.trim().toUpperCase();
            if (!cleanCode) return false;

            // Cooldown guard so continuous auto-camera doesn't double-trigger on the same barcode within 1.8s
            const now = Date.now();
            if (isAuto && cleanCode === lastScannedCode && (now - lastScanTimestamp) < 1800) {
                return false;
            }
            lastScannedCode = cleanCode;
            lastScanTimestamp = now;

            // In Inventory Edit/Add mode, allow capturing any barcode to assign to a SKU
            if (scannerTargetMode === 'inventory') {
                playBeep(false);
                document.getElementById('edit-sku-barcode').value = cleanCode;
                showToast(`Captured barcode: ${cleanCode}`);
                closeBarcodeScanner();
                return true;
            }

            // In Put-Stock mode, look up the scanned inventory SKU and prompt for quantity to put
            if (scannerTargetMode === 'putstock') {
                const skuIdx = productsData.findIndex(
                    p => p.barcode.trim().toUpperCase() === cleanCode || p.id.trim().toUpperCase() === cleanCode
                );
                if (skuIdx > -1) {
                    playBeep(false);
                    closeBarcodeScanner();
                    openPutStockModal(skuIdx);
                    return true;
                } else {
                    playBeep(true);
                    showScannerBanner(`✕ Invalid Barcode (${cleanCode}) — Not in Inventory!`, true);
                    showToast(`Barcode "${cleanCode}" not found in Wholesale Inventory!`, 'error');
                    return false;
                }
            }

            // In POS Billing mode, strictly check if barcode exists in Wholesale Inventory
            const product = productsData.find(
                p => p.barcode.trim().toUpperCase() === cleanCode || p.id.trim().toUpperCase() === cleanCode
            );

            if (product) {
                playBeep(false);
                addToCart(product.id);
                showScannerBanner(`✓ Added: ${product.name}`, false);
                return true;
            } else {
                // Wrong / Unregistered Barcode: Block scan and show Invalid Barcode alert
                playBeep(true);
                showScannerBanner(`✕ Invalid Barcode (${cleanCode}) — Not in Inventory!`, true);
                showToast(`Invalid Barcode "${cleanCode}"! Only inventory barcodes are allowed.`, 'error');
                return false;
            }
        }

        function handleAutoBarcodeInput(inputEl) {
            clearTimeout(usbInputTimer);
            const val = inputEl.value.trim();
            if (val.length >= 6) {
                usbInputTimer = setTimeout(() => {
                    processScannedCode(val, true);
                    inputEl.value = '';
                }, 220);
            }
        }

        function handleSearchKeydown(e) {
            if (e.key === 'Enter') {
                const val = e.target.value.trim();
                if (val) {
                    if (processScannedCode(val)) {
                        e.target.value = '';
                        renderProducts();
                    }
                }
            }
        }

        function handleManualBarcodeSubmit(e) {
            e.preventDefault();
            const input = document.getElementById('manual-barcode-input');
            if (input.value.trim()) {
                processScannedCode(input.value, false);
                input.value = '';
                input.focus();
            }
        }

        async function triggerManualFrameScan() {
            const video = document.getElementById('scanner-video');
            if (!video || video.readyState < 2) {
                showToast('Camera warming up—hold barcode steady or type below', 'error');
                return;
            }
            try {
                // Try native BarcodeDetector first
                if ('BarcodeDetector' in window) {
                    const detector = new BarcodeDetector({ formats: ['ean_13', 'ean_8', 'code_128', 'code_39', 'qr_code', 'upc_a', 'upc_e'] });
                    const codes = await detector.detect(video);
                    if (codes.length > 0) {
                        processScannedCode(codes[0].rawValue, false);
                        return;
                    }
                }
                // Try ZXing snapshot decode from video frame
                if (window.ZXing && window.ZXing.BrowserMultiFormatReader) {
                    const canvas = document.createElement('canvas');
                    canvas.width = video.videoWidth || 640;
                    canvas.height = video.videoHeight || 480;
                    canvas.getContext('2d').drawImage(video, 0, 0, canvas.width, canvas.height);
                    const img = new Image();
                    img.src = canvas.toDataURL('image/png');
                    await new Promise(res => { img.onload = res; });
                    const snapReader = new window.ZXing.BrowserMultiFormatReader();
                    const res = await snapReader.decodeFromImageElement(img);
                    if (res && res.text) {
                        processScannedCode(res.text, false);
                        return;
                    }
                }
                showToast('No barcode detected in frame—adjust distance or lighting', 'error');
            } catch (err) {
                showToast('Hold barcode closer to the red laser line & tap Scan Now', 'error');
            }
        }

        async function openBarcodeScanner(mode = 'pos') {
            scannerTargetMode = mode;
            lastScannedCode = '';
            const modal = document.getElementById('barcode-modal');

            modal.classList.remove('hidden');
            lucide.createIcons();
            setTimeout(() => document.getElementById('manual-barcode-input').focus(), 100);

            const video = document.getElementById('scanner-video');
            const placeholder = document.getElementById('scanner-placeholder');
            const statusText = document.getElementById('scanner-status-text');

            try {
                // Start HD rear camera stream with autofocus
                if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
                    scannerStream = await navigator.mediaDevices.getUserMedia({
                        video: {
                            facingMode: { ideal: 'environment' },
                            width: { ideal: 1280 },
                            height: { ideal: 720 }
                        }
                    });
                    video.srcObject = scannerStream;
                    await video.play();
                    video.classList.remove('hidden');
                    placeholder.classList.add('hidden');

                    // Configure ZXing with TRY_HARDER hint for reliable 1D & 2D auto-scan
                    let zxingContinuousReader = null;
                    if (window.ZXing && window.ZXing.BrowserMultiFormatReader) {
                        const hints = new Map();
                        if (window.ZXing.DecodeHintType) {
                            hints.set(window.ZXing.DecodeHintType.TRY_HARDER, true);
                        }
                        zxingContinuousReader = new window.ZXing.BrowserMultiFormatReader(hints);
                        zxingReader = zxingContinuousReader;
                    }

                    const nativeDetector = ('BarcodeDetector' in window)
                        ? new BarcodeDetector({ formats: ['ean_13', 'ean_8', 'code_128', 'code_39', 'qr_code', 'upc_a', 'upc_e'] })
                        : null;

                    const offCanvas = document.createElement('canvas');
                    const offCtx = offCanvas.getContext('2d');

                    barcodeInterval = setInterval(async () => {
                        if (!scannerStream || video.readyState < 2) return;
                        try {
                            // 1. Fast native hardware detector
                            if (nativeDetector) {
                                const barcodes = await nativeDetector.detect(video);
                                if (barcodes.length > 0) {
                                    processScannedCode(barcodes[0].rawValue, true);
                                    return;
                                }
                            }
                            // 2. ZXing continuous frame scan fallback
                            if (zxingContinuousReader) {
                                offCanvas.width = video.videoWidth || 640;
                                offCanvas.height = video.videoHeight || 480;
                                offCtx.drawImage(video, 0, 0, offCanvas.width, offCanvas.height);
                                const dataUrl = offCanvas.toDataURL('image/jpeg', 0.85);
                                const res = await zxingContinuousReader.decodeFromImageUrl(dataUrl);
                                if (res && res.text) {
                                    processScannedCode(res.text, true);
                                }
                            }
                        } catch (err) {
                            // Ignore empty frames between barcode detections
                        }
                    }, 350);
                }
            } catch (err) {
                video.classList.add('hidden');
                placeholder.classList.remove('hidden');
                statusText.textContent = 'Camera unavailable/blocked. Use USB barcode scanner or type EAN/SKU above.';
            }
        }

        function closeBarcodeScanner() {
            document.getElementById('barcode-modal').classList.add('hidden');
            scannerTargetMode = 'pos';
            if (zxingReader) {
                zxingReader.reset();
                zxingReader = null;
            }
            if (barcodeInterval) {
                clearInterval(barcodeInterval);
                barcodeInterval = null;
            }
            if (scannerStream) {
                scannerStream.getTracks().forEach(track => track.stop());
                scannerStream = null;
            }
            const video = document.getElementById('scanner-video');
            video.classList.add('hidden');
            document.getElementById('scanner-placeholder').classList.remove('hidden');
        }

        function openInventoryBarcodeScanner() {
            openBarcodeScanner('inventory');
        }

        function generateRandomBarcode() {
            const randomEan = '890' + Math.floor(1000000000 + Math.random() * 9000000000);
            document.getElementById('edit-sku-barcode').value = randomEan;
            playBeep(false);
            showToast(`Generated EAN: ${randomEan}`);
        }

        // Add Retailer Modal Controls
        function openAddRetailerModal() {
            document.getElementById('add-retailer-modal').classList.remove('hidden');
        }

        function closeAddRetailerModal() {
            document.getElementById('add-retailer-modal').classList.add('hidden');
        }
        // Save Retailer Modal Controls
        function saveNewRetailer(e) {
            e.preventDefault();
            const newRet = {
                id: `RET-0${retailersData.length + 1}`,
                shop: document.getElementById('new-ret-shop').value.trim(),
                owner: document.getElementById('new-ret-owner').value.trim(),
                phone: `+91 ${document.getElementById('new-ret-phone').value.trim()}`,
                gstin: document.getElementById('new-ret-gst').value.trim().toUpperCase(),
                address: document.getElementById('new-ret-addr').value.trim(),
                creditLimit: 60000,
                due: 0
            };
            retailersData.push(newRet);
            renderRetailerDropdown();
            document.getElementById('retailer-select').value = retailersData.length - 1;
            updateSelectedRetailer();
            renderRetailersTable();
            closeAddRetailerModal();
            e.target.reset();
            showToast(`Registered ${newRet.shop} successfully!`);
        }
    </script>
</body>
</html>
