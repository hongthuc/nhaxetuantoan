<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Vận Tải Tuấn Toàn - Công Ty TNHH MTV Vận Tải Thiện Thiên An | nhaxetuantoan.com</title>
    <meta name="description" content="CÔNG TY TNHH MỘT THÀNH VIÊN VẬN TẢI THIỆN THIÊN AN (Vận tải Tuấn Toàn) - Chuyên thuê xe tải chở đồ, chuyển trọ trọn gói, chuyển nhà Đà Nẵng và chuyên tuyến Đà Nẵng - Quảng Ngãi. Hotline: 0905.805.634.">

    <!-- Meta Open Graph & Thumbnail Logo khi chia sẻ link website -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://nhaxetuantoan.com/">
    <meta property="og:site_name" content="Vận Tải Tuấn Toàn - nhaxetuantoan.com">
    <meta property="og:title" content="Vận Tải Tuấn Toàn | Thuê Xe Tải, Chuyển Trọ Trọn Gói & Tuyến Đà Nẵng - Quảng Ngãi">
    <meta property="og:description" content="CÔNG TY TNHH MTV VẬN TẢI THIỆN THIÊN AN - 113 Hoà Phú 10, Hòa Khánh, Đà Nẵng. Hotline: 0905.805.634.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1Ia6oX3BdwbSilf-7F5sPu_yQCDLhJiAh">
    <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1Ia6oX3BdwbSilf-7F5sPu_yQCDLhJiAh">
    <meta property="og:image:width" content="600">
    <meta property="og:image:height" content="600">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1Ia6oX3BdwbSilf-7F5sPu_yQCDLhJiAh">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1Ia6oX3BdwbSilf-7F5sPu_yQCDLhJiAh">

    <!-- Google Fonts: Inter chuẩn rõ nét tương tự font Flatsome -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <style>
        /* =========================================================
           THIẾT LẬP MÀU SẮC CHỦ ĐẠO THEO LOGO & CHUẨN FLATSOME
           (Dễ dàng đổi màu tại biến CSS khi đưa sang UX Builder)
           ========================================================= */
        :root {
            --brand-primary: #0B3578;       /* Xanh dương đậm vận tải */
            --brand-primary-dark: #072352;  /* Xanh đậm nền banner & menu */
            --brand-accent: #E65100;        /* Cam đỏ nổi bật giá & nút */
            --brand-accent-hover: #C64300;
            --brand-bg: #F5F7FA;
            --text-main: #222222;
            --text-muted: #666666;
        }

        *, *::before, *::after {
            box-sizing: border-box;
        }

        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            color: var(--text-main);
            background-color: #ffffff;
            scroll-behavior: smooth;
        }

        /* Khung chuẩn 98% chiều ngang trên máy tính, không tràn viền, không lệch phải */
        .site-container {
            width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }

        @media (min-width: 1024px) {
            .site-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* =========================================================
           BANNER TỰ TRƯỢT CHUYÊN NGHIỆP
           - Điện thoại: tỷ lệ 300 x 250 px
           - Máy tính: tỷ lệ 1920 x 1000 px
           ========================================================= */
        .hero-slider-wrapper {
            position: relative;
            width: 100%;
            overflow: hidden;
            background-color: #071B3D;
        }

        .hero-slider-track {
            display: flex;
            width: 100%;
            transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
            will-change: transform;
        }

        .hero-slide {
            position: relative;
            flex: 0 0 100%;
            width: 100%;
            /* Tỷ lệ điện thoại đúng 300 x 250 */
            aspect-ratio: 300 / 250;
            min-height: 250px;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        @media (min-width: 768px) {
            .hero-slide {
                /* Tỷ lệ máy tính đúng 1920 x 1000 */
                aspect-ratio: 1920 / 1000;
                min-height: 420px;
            }
        }

        .hero-slide-bg {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            object-fit: cover;
            object-position: center;
            z-index: 1;
        }

        /* Nền phủ đậm giúp chữ nổi bật và dễ đọc trên mọi ảnh */
        .hero-slide-overlay {
            position: absolute;
            inset: 0;
            background: linear-gradient(135deg, rgba(6, 24, 58, 0.88) 0%, rgba(11, 53, 120, 0.82) 55%, rgba(6, 24, 58, 0.90) 100%);
            z-index: 2;
        }

        /* Khung chữ nằm gọn bên trong và cách xa viền banner */
        .hero-slide-content {
            position: relative;
            z-index: 3;
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 28px 34px; /* Cách xa viền trên điện thoại */
        }

        @media (min-width: 768px) {
            .hero-slide-content {
                padding: 64px 96px; /* Cách xa viền rộng rãi trên máy tính */
            }
        }

        /* =========================================================
           MENU DANH MỤC CHUẨN FLATSOME (KHÔNG XUỐNG DÒNG TÊN DANH MỤC)
           ========================================================= */
        .desktop-nav-list {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: center;
            gap: 2px 6px;
            margin: 0;
            padding: 0;
            list-style: none;
        }

        .desktop-nav-item {
            position: relative;
        }

        .desktop-nav-link {
            display: inline-flex;
            align-items: center;
            gap: 5px;
            white-space: nowrap; /* Tuyệt đối không bẻ dòng tên danh mục */
            font-size: 12.5px;
            font-weight: 600;
            letter-spacing: 0.01em;
            color: #ffffff;
            padding: 10px 10px;
            text-decoration: none;
            transition: background-color 0.2s, color 0.2s;
            border-radius: 4px;
        }

        @media (min-width: 1280px) {
            .desktop-nav-link {
                font-size: 13px;
                padding: 11px 13px;
            }
        }

        .desktop-nav-link:hover,
        .desktop-nav-item.active > .desktop-nav-link {
            background-color: rgba(255, 255, 255, 0.14);
            color: #FFD54F;
        }

        /* Dropdown menu trên máy tính */
        .nav-dropdown {
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 265px;
            background: #ffffff;
            border: 1px solid #e5e7eb;
            border-top: 3px solid var(--brand-accent);
            border-radius: 0 0 8px 8px;
            box-shadow: 0 12px 28px rgba(0, 0, 0, 0.15);
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
            z-index: 60;
            padding: 6px 0;
        }

        .desktop-nav-item:hover .nav-dropdown,
        .desktop-nav-item:focus-within .nav-dropdown,
        .desktop-nav-item.open .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        .nav-dropdown a {
            display: block;
            padding: 9px 16px;
            font-size: 13px;
            font-weight: 500;
            color: #333333;
            text-decoration: none;
            white-space: nowrap;
            transition: background 0.15s, color 0.15s, padding-left 0.15s;
        }

        .nav-dropdown a:hover {
            background-color: #F3F6FB;
            color: var(--brand-primary);
            padding-left: 20px;
        }

        /* =========================================================
           THẺ SẢN PHẨM / DỊCH VỤ CHUẨN THEME FLATSOME
           ========================================================= */
        .flatsome-section-title {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #ececec;
            margin-bottom: 18px;
            padding-bottom: 8px;
        }

        .flatsome-section-title h2 {
            position: relative;
            font-size: 15px;
            font-weight: 700;
            text-transform: uppercase;
            color: var(--brand-primary);
            margin: 0;
            padding-bottom: 8px;
            margin-bottom: -10px;
            border-bottom: 2px solid var(--brand-accent);
        }

        @media (min-width: 768px) {
            .flatsome-section-title h2 {
                font-size: 18px;
            }
        }

        .flatsome-card {
            background: #ffffff;
            border: 1px solid #eaeaea;
            border-radius: 6px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: box-shadow 0.25s ease, transform 0.25s ease;
            height: 100%;
        }

        .flatsome-card:hover {
            box-shadow: 0 8px 22px rgba(11, 53, 120, 0.12);
            transform: translateY(-2px);
        }

        .flatsome-img-box {
            position: relative;
            width: 100%;
            aspect-ratio: 4 / 3;
            overflow: hidden;
            background-color: #f1f5f9;
        }

        .flatsome-img-box img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.4s ease;
        }

        .flatsome-card:hover .flatsome-img-box img {
            transform: scale(1.05);
        }

        /* Vòng tròn % giảm giá góc trái bên trên chuẩn Flatsome */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 5;
            width: 40px;
            height: 40px;
            border-radius: 9999px;
            background-color: var(--brand-accent);
            color: #ffffff;
            font-size: 11px;
            font-weight: 700;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.22);
            line-height: 1;
        }

        /* Tên sản phẩm chữ nhỏ gọn chuẩn Flatsome, không tràn viền, không mất chữ */
        .flatsome-product-cat {
            font-size: 10px;
            text-transform: uppercase;
            color: #888888;
            letter-spacing: 0.03em;
            margin-bottom: 3px;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .flatsome-product-title {
            font-size: 12.5px;
            line-height: 1.4;
            font-weight: 500;
            color: #222222;
            margin: 0 0 6px 0;
            word-wrap: break-word;
            overflow-wrap: break-word;
        }

        @media (min-width: 768px) {
            .flatsome-product-title {
                font-size: 13.5px;
            }
        }

        /* Giá & giảm giá chuẩn Flatsome */
        .flatsome-price-wrap {
            display: flex;
            flex-wrap: wrap;
            align-items: baseline;
            gap: 4px 6px;
            margin-top: auto;
            padding-top: 4px;
        }

        .flatsome-price-old {
            font-size: 11px;
            color: #8e8e8e;
            text-decoration: line-through;
            font-weight: 400;
        }

        .flatsome-price-sale {
            font-size: 13.5px;
            color: var(--brand-accent);
            font-weight: 700;
        }

        @media (min-width: 768px) {
            .flatsome-price-sale {
                font-size: 15px;
            }
        }

        /* =========================================================
           CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE)
           ========================================================= */
        @keyframes pulseRing {
            0% { box-shadow: 0 0 0 0 rgba(230, 81, 0, 0.55); }
            70% { box-shadow: 0 0 0 10px rgba(230, 81, 0, 0); }
            100% { box-shadow: 0 0 0 0 rgba(230, 81, 0, 0); }
        }

        .hotline-pulse {
            animation: pulseRing 2s infinite;
        }

        /* Chừa khoảng trống cho thanh liên hệ cố định trên điện thoại */
        @media (max-width: 767px) {
            body {
                padding-bottom: 62px;
            }
        }

        /* Bảng giá responsive gọn gàng */
        .pricing-table th {
            background-color: var(--brand-primary);
            color: #ffffff;
            font-weight: 600;
            font-size: 12.5px;
            padding: 10px 12px;
            text-align: left;
        }

        .pricing-table td {
            font-size: 13px;
            padding: 10px 12px;
            border-bottom: 1px solid #e5e7eb;
        }

        .pricing-table tr:nth-child(even) td {
            background-color: #f9fafb;
        }

        /* Mobile dropdown accordion */
        .mobile-submenu {
            display: none;
        }
        .mobile-submenu.open {
            display: block;
        }
    </style>
</head>
<body class="antialiased">

    <!-- =========================================================
         HEADER: HÀNG TRÊN (LOGO, TÌM KIẾM, GIỎ HÀNG - KHÔNG NÚT GỌI NGAY)
                 HÀNG DƯỚI (DANH MỤC GỌN ĐẸP CÓ DROPDOWN)
         ========================================================= -->
    <header class="sticky top-0 z-50 bg-white shadow-sm border-b border-gray-200 w-full">
        <!-- Hàng trên: Logo - Thanh tìm kiếm - Giỏ dịch vụ -->
        <div class="site-container py-2 sm:py-2.5">
            <div class="flex items-center justify-between gap-2 sm:gap-4">
                <!-- Nút mở menu trên điện thoại + Logo gọn nhỏ -->
                <div class="flex items-center gap-2 shrink-0">
                    <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục" class="lg:hidden flex items-center justify-center w-9 h-9 rounded-md border border-gray-300 text-[#0B3578] hover:bg-gray-100">
                        <i class="fa-solid fa-bars text-base"></i>
                    </button>

                    <a href="#trang-chu" class="flex items-center gap-2 no-underline">
                        <img
                            src="https://lh3.googleusercontent.com/d/1Ia6oX3BdwbSilf-7F5sPu_yQCDLhJiAh"
                            alt="Logo Vận Tải Tuấn Toàn - Thiện Thiên An"
                            class="h-9 sm:h-11 w-auto max-w-[110px] sm:max-w-[140px] object-contain rounded"
                            onerror="if(!this.dataset.fb){this.dataset.fb=1;this.src='https://drive.google.com/thumbnail?id=1Ia6oX3BdwbSilf-7F5sPu_yQCDLhJiAh&sz=w300';}else{this.src='https://placehold.co/140x48/0B3578/FFFFFF?text=TUAN+TOAN';}"
                        >
                        <div class="hidden sm:flex flex-col leading-tight">
                            <span class="text-sm font-extrabold tracking-tight text-[#0B3578]">VẬN TẢI TUẤN TOÀN</span>
                            <span class="text-[10.5px] font-medium text-gray-500">nhaxetuantoan.com</span>
                        </div>
                    </a>
                </div>

                <!-- Thanh tìm kiếm ở giữa hàng trên -->
                <form id="headerSearchForm" class="flex-1 max-w-xl mx-1 sm:mx-4">
                    <div class="relative flex items-center w-full">
                        <input
                            id="headerSearchInput"
                            type="text"
                            placeholder="Tìm dịch vụ xe tải, chuyển trọ, gửi hàng..."
                            class="w-full h-9 sm:h-10 pl-3 pr-10 text-xs sm:text-sm bg-gray-50 border border-gray-300 rounded-full focus:outline-none focus:border-[#0B3578] focus:bg-white transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm" class="absolute right-1 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-[#0B3578] text-white flex items-center justify-center hover:bg-[#072352] transition">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </div>
                </form>

                <!-- Nút giỏ hàng / giỏ dịch vụ bên phải hàng trên -->
                <div class="flex items-center shrink-0">
                    <button id="cartOpenBtn" type="button" class="relative flex items-center gap-1.5 px-2.5 sm:px-3.5 py-2 rounded-full border border-[#0B3578] text-[#0B3578] hover:bg-[#0B3578] hover:text-white transition text-xs sm:text-sm font-semibold">
                        <i class="fa-solid fa-cart-shopping text-sm"></i>
                        <span class="hidden md:inline">Giỏ dịch vụ</span>
                        <span id="cartCountBadge" class="inline-flex items-center justify-center min-w-[18px] h-[18px] px-1 text-[10px] font-bold rounded-full bg-[#E65100] text-white">0</span>
                    </button>
                </div>
            </div>
        </div>

        <!-- Hàng dưới: Thanh danh mục máy tính (gọn trên 1 hàng, không xuống dòng tên danh mục, có dropdown) -->
        <nav class="hidden lg:block bg-[#0B3578] w-full border-t border-white/10" aria-label="Danh mục chính">
            <div class="site-container">
                <ul class="desktop-nav-list">
                    <li class="desktop-nav-item active">
                        <a href="#trang-chu" class="desktop-nav-link">TRANG CHỦ</a>
                    </li>

                    <!-- Dropdown Dịch vụ -->
                    <li class="desktop-nav-item">
                        <a href="#dich-vu" class="desktop-nav-link">
                            <span>DỊCH VỤ</span>
                            <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </a>
                        <div class="nav-dropdown">
                            <a href="#dich-vu" onclick="filterCategory('thue-xe-tai')">Thuê xe tải chở đồ</a>
                            <a href="#dich-vu" onclick="filterCategory('chuyen-tro-tron-goi')">Chuyển trọ trọn gói (A-Z)</a>
                            <a href="#dich-vu" onclick="filterCategory('chuyen-tro-sinh-vien')">Chuyển phòng trọ sinh viên (Giá rẻ)</a>
                            <a href="#dich-vu" onclick="filterCategory('chuyen-nha-chung-cu')">Chuyển nhà / Căn hộ chung cư</a>
                            <a href="#dich-vu" onclick="filterCategory('chuyen-van-phong')">Chuyển văn phòng nhỏ</a>
                            <a href="#dich-vu" onclick="filterCategory('boc-xep-thao-lap')">Dịch vụ bốc xếp / Tháo lắp nội thất</a>
                        </div>
                    </li>

                    <!-- Danh mục Chuyên tuyến Đà Nẵng - Quảng Ngãi -->
                    <li class="desktop-nav-item">
                        <a href="#tuyen-da-nang-quang-ngai" class="desktop-nav-link">CHUYÊN TUYẾN ĐÀ NẴNG - QUẢNG NGÃI</a>
                    </li>

                    <!-- Dropdown Bảng giá -->
                    <li class="desktop-nav-item">
                        <a href="#bang-gia" class="desktop-nav-link">
                            <span>BẢNG GIÁ</span>
                            <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </a>
                        <div class="nav-dropdown">
                            <a href="#bang-gia" onclick="switchPriceTab('tab-xe')">Bảng giá thuê xe theo tải trọng</a>
                            <a href="#bang-gia" onclick="switchPriceTab('tab-goi')">Bảng giá gói chuyển trọ trọn gói</a>
                            <a href="#bang-gia" onclick="switchPriceTab('tab-phuphi')">Phụ phí (phí chờ, đi tỉnh, lên lầu)</a>
                        </div>
                    </li>

                    <li class="desktop-nav-item">
                        <a href="#quy-trinh" class="desktop-nav-link">QUY TRÌNH</a>
                    </li>

                    <li class="desktop-nav-item">
                        <a href="#tin-tuc" class="desktop-nav-link">TIN TỨC</a>
                    </li>

                    <li class="desktop-nav-item">
                        <a href="#lien-he" class="desktop-nav-link">LIÊN HỆ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục nhanh nhỏ gọn cho điện thoại (có nút dropdown mở danh sách gọn đẹp) -->
        <div class="lg:hidden bg-[#0B3578] text-white border-t border-white/10">
            <div class="site-container py-1.5 flex items-center justify-between gap-2">
                <button id="mobileQuickDropdownBtn" type="button" class="flex items-center gap-1.5 text-xs font-semibold text-white py-1 px-2 rounded bg-white/10">
                    <i class="fa-solid fa-list-ul text-[11px]"></i>
                    <span>DANH MỤC DỊCH VỤ</span>
                    <i id="mobileQuickArrow" class="fa-solid fa-chevron-down text-[10px] transition-transform"></i>
                </button>
                <a href="#tuyen-da-nang-quang-ngai" class="text-[11px] font-semibold text-[#FFD54F] whitespace-nowrap truncate">
                    Tuyến Đà Nẵng - Quảng Ngãi
                </a>
            </div>
            <!-- Dropdown gọn ngay dưới thanh danh mục điện thoại -->
            <div id="mobileQuickDropdown" class="hidden bg-white text-gray-800 border-t border-gray-200 shadow-lg px-3 py-2">
                <div class="flex flex-col divide-y divide-gray-100 text-xs font-semibold">
                    <a href="#trang-chu" onclick="closeMobileMenus()" class="py-2.5 text-[#0B3578]">TRANG CHỦ</a>

                    <!-- Accordion Dịch vụ -->
                    <div class="py-1.5">
                        <button type="button" onclick="toggleSubmenu('mobSubService', 'mobIconService')" class="w-full flex items-center justify-between py-1 text-left text-[#0B3578] font-semibold">
                            <span>DỊCH VỤ</span>
                            <i id="mobIconService" class="fa-solid fa-chevron-down text-[10px] transition-transform"></i>
                        </button>
                        <div id="mobSubService" class="mobile-submenu pl-3 mt-1 space-y-1.5 pb-1 text-gray-600 font-medium">
                            <a href="#dich-vu" onclick="filterCategory('thue-xe-tai'); closeMobileMenus();" class="block py-1">• Thuê xe tải chở đồ</a>
                            <a href="#dich-vu" onclick="filterCategory('chuyen-tro-tron-goi'); closeMobileMenus();" class="block py-1">• Chuyển trọ trọn gói (A-Z)</a>
                            <a href="#dich-vu" onclick="filterCategory('chuyen-tro-sinh-vien'); closeMobileMenus();" class="block py-1">• Chuyển phòng trọ sinh viên (Giá rẻ)</a>
                            <a href="#dich-vu" onclick="filterCategory('chuyen-nha-chung-cu'); closeMobileMenus();" class="block py-1">• Chuyển nhà / Căn hộ chung cư</a>
                            <a href="#dich-vu" onclick="filterCategory('chuyen-van-phong'); closeMobileMenus();" class="block py-1">• Chuyển văn phòng nhỏ</a>
                            <a href="#dich-vu" onclick="filterCategory('boc-xep-thao-lap'); closeMobileMenus();" class="block py-1">• Dịch vụ bốc xếp / Tháo lắp nội thất</a>
                        </div>
                    </div>

                    <a href="#tuyen-da-nang-quang-ngai" onclick="closeMobileMenus()" class="py-2.5 text-[#E65100]">CHUYÊN TUYẾN ĐÀ NẴNG - QUẢNG NGÃI</a>

                    <!-- Accordion Bảng giá -->
                    <div class="py-1.5">
                        <button type="button" onclick="toggleSubmenu('mobSubPrice', 'mobIconPrice')" class="w-full flex items-center justify-between py-1 text-left text-[#0B3578] font-semibold">
                            <span>BẢNG GIÁ</span>
                            <i id="mobIconPrice" class="fa-solid fa-chevron-down text-[10px] transition-transform"></i>
                        </button>
                        <div id="mobSubPrice" class="mobile-submenu pl-3 mt-1 space-y-1.5 pb-1 text-gray-600 font-medium">
                            <a href="#bang-gia" onclick="switchPriceTab('tab-xe'); closeMobileMenus();" class="block py-1">• Bảng giá thuê xe theo tải trọng</a>
                            <a href="#bang-gia" onclick="switchPriceTab('tab-goi'); closeMobileMenus();" class="block py-1">• Bảng giá gói chuyển trọ trọn gói</a>
                            <a href="#bang-gia" onclick="switchPriceTab('tab-phuphi'); closeMobileMenus();" class="block py-1">• Phụ phí (chờ xe, đi tỉnh, lên lầu)</a>
                        </div>
                    </div>

                    <a href="#quy-trinh" onclick="closeMobileMenus()" class="py-2.5 text-[#0B3578]">QUY TRÌNH ĐẶT XE & VẬN CHUYỂN</a>
                    <a href="#tin-tuc" onclick="closeMobileMenus()" class="py-2.5 text-[#0B3578]">TIN TỨC</a>
                    <a href="#lien-he" onclick="closeMobileMenus()" class="py-2.5 text-[#0B3578]">LIÊN HỆ & BÁO GIÁ</a>
                </div>
            </div>
        </div>
    </header>

    <!-- =========================================================
         2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY / LẦN)
         - Máy tính: tỷ lệ 1920 x 1000 px
         - Điện thoại: tỷ lệ 300 x 250 px
         - Nền đậm dễ đọc chữ, chữ nổi bật cách xa viền banner
         ========================================================= -->
    <section id="trang-chu" class="w-full bg-[#071B3D]">
        <div class="site-container !px-0 lg:!px-0">
            <div class="hero-slider-wrapper" id="heroSlider">
                <div class="hero-slider-track" id="heroSliderTrack">

                    <!-- BANNER 1 -->
                    <div class="hero-slide">
                        <img
                            src="https://lh3.googleusercontent.com/d/1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
                            alt="Vận Tải Tuấn Toàn - Chuyên tuyến Đà Nẵng Quảng Ngãi"
                            class="hero-slide-bg"
                            onerror="if(!this.dataset.fb){this.dataset.fb=1;this.src='https://drive.google.com/thumbnail?id=1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I&sz=w1600';}else{this.src='https://placehold.co/1920x1000/0B3578/FFFFFF?text=VAN+TAI+TUAN+TOAN';}"
                        >
                        <div class="hero-slide-overlay"></div>
                        <div class="hero-slide-content">
                            <p class="text-[11px] sm:text-sm md:text-base font-bold tracking-widest uppercase text-[#FFD54F] mb-1.5 sm:mb-3 max-w-3xl">
                                CÔNG TY TNHH MTV VẬN TẢI THIỆN THIÊN AN
                            </p>
                            <h1 class="text-base sm:text-3xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug sm:leading-tight mb-2 sm:mb-4 max-w-4xl drop-shadow">
                                VẬN TẢI TUẤN TOÀN<br>
                                CHUYÊN TUYẾN ĐÀ NẴNG ⇄ QUẢNG NGÃI
                            </h1>
                            <p class="text-[11px] sm:text-sm md:text-lg text-gray-100 leading-relaxed mb-3 sm:mb-6 max-w-2xl">
                                Xe tải 500kg – 2.5 tấn chạy cố định mỗi ngày. Giao nhận tận nơi, cước phí tiết kiệm, bảo đảm hàng hóa an toàn tuyệt đối.
                            </p>
                            <div class="flex flex-wrap items-center justify-center gap-2 sm:gap-3">
                                <a href="#form-bao-gia" class="px-4 py-2 sm:px-7 sm:py-3 rounded-md bg-[#E65100] hover:bg-[#C64300] text-white text-xs sm:text-sm md:text-base font-bold shadow-lg transition">
                                    Nhận Báo Giá Ngay
                                </a>
                                <a href="#bang-gia" class="px-4 py-2 sm:px-7 sm:py-3 rounded-md bg-white/15 hover:bg-white/25 border border-white/60 text-white text-xs sm:text-sm md:text-base font-semibold transition">
                                    Xem Bảng Giá
                                </a>
                            </div>
                        </div>
                    </div>

                    <!-- BANNER 2 -->
                    <div class="hero-slide">
                        <img
                            src="https://lh3.googleusercontent.com/d/1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0"
                            alt="Dịch vụ chuyển trọ trọn gói chuyển nhà Đà Nẵng Tuấn Toàn"
                            class="hero-slide-bg"
                            onerror="if(!this.dataset.fb){this.dataset.fb=1;this.src='https://drive.google.com/thumbnail?id=1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0&sz=w1600';}else{this.src='https://placehold.co/1920x1000/072352/FFFFFF?text=CHUYEN+TRO+TRON+GOI';}"
                        >
                        <div class="hero-slide-overlay"></div>
                        <div class="hero-slide-content">
                            <p class="text-[11px] sm:text-sm md:text-base font-bold tracking-widest uppercase text-[#FFD54F] mb-1.5 sm:mb-3 max-w-3xl">
                                DỊCH VỤ CHUYỂN NHÀ & CHUYỂN TRỌ ĐÀ NẴNG
                            </p>
                            <h2 class="text-base sm:text-3xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug sm:leading-tight mb-2 sm:mb-4 max-w-4xl drop-shadow">
                                CHUYỂN TRỌ TRỌN GÓI (A-Z)<br>
                                GIÁ RẺ CHO SINH VIÊN & GIA ĐÌNH
                            </h2>
                            <p class="text-[11px] sm:text-sm md:text-lg text-gray-100 leading-relaxed mb-3 sm:mb-6 max-w-2xl">
                                Đội ngũ bốc xếp cẩn thận, hỗ trợ tháo lắp nội thất nhanh chóng, không phát sinh chi phí. Có mặt sau 20 phút đặt xe.
                            </p>
                            <div class="flex flex-wrap items-center justify-center gap-2 sm:gap-3">
                                <a href="#dich-vu" class="px-4 py-2 sm:px-7 sm:py-3 rounded-md bg-[#E65100] hover:bg-[#C64300] text-white text-xs sm:text-sm md:text-base font-bold shadow-lg transition">
                                    Xem Các Gói Dịch Vụ
                                </a>
                                <a href="tel:0905805634" class="px-4 py-2 sm:px-7 sm:py-3 rounded-md bg-white/15 hover:bg-white/25 border border-white/60 text-white text-xs sm:text-sm md:text-base font-semibold transition">
                                    Hotline: 0905.805.634
                                </a>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Nút điều hướng slider trái / phải -->
                <button type="button" id="prevSlideBtn" aria-label="Banner trước" class="absolute left-2 sm:left-4 top-1/2 -translate-y-1/2 z-10 w-8 h-8 sm:w-11 sm:h-11 rounded-full bg-black/40 hover:bg-[#E65100] text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-left text-xs sm:text-base"></i>
                </button>
                <button type="button" id="nextSlideBtn" aria-label="Banner tiếp theo" class="absolute right-2 sm:right-4 top-1/2 -translate-y-1/2 z-10 w-8 h-8 sm:w-11 sm:h-11 rounded-full bg-black/40 hover:bg-[#E65100] text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-right text-xs sm:text-base"></i>
                </button>

                <!-- Chấm tròn chỉ báo vị trí banner -->
                <div class="absolute bottom-2.5 sm:bottom-5 left-1/2 -translate-x-1/2 z-10 flex items-center gap-2">
                    <button type="button" onclick="goToSlide(0)" class="slider-dot w-6 h-2 rounded-full bg-[#E65100] transition-all" aria-label="Slide 1"></button>
                    <button type="button" onclick="goToSlide(1)" class="slider-dot w-2.5 h-2 rounded-full bg-white/60 transition-all" aria-label="Slide 2"></button>
                </div>
            </div>
        </div>
    </section>

    <!-- =========================================================
         PHẦN DỊCH VỤ / SẢN PHẨM CHÍNH CHUẨN FLATSOME
         - 2 cột trên điện thoại, 4 cột trên máy tính
         - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không mất chữ
         - % giảm giá góc trái bên trên, giá cũ gạch ngang + giá khuyến mãi
         ========================================================= -->
    <main class="w-full py-7 sm:py-10 bg-white">
        <section id="dich-vu" class="site-container mb-10 sm:mb-14">
            <div class="flatsome-section-title">
                <h2>DỊCH VỤ VẬN TẢI &amp; CHUYỂN NHÀ</h2>
                <button type="button" onclick="filterCategory('all')" class="text-xs font-semibold text-[#0B3578] hover:text-[#E65100] transition">
                    Xem tất cả
                </button>
            </div>

            <!-- Thanh lọc danh mục nhỏ gọn tại trang chủ -->
            <div id="categoryFilterBar" class="flex flex-wrap items-center gap-1.5 sm:gap-2 mb-5">
                <button type="button" data-cat="all" onclick="filterCategory('all')" class="cat-pill px-3 py-1.5 rounded-full text-[11.5px] sm:text-xs font-semibold bg-[#0B3578] text-white transition">Tất cả dịch vụ</button>
                <button type="button" data-cat="thue-xe-tai" onclick="filterCategory('thue-xe-tai')" class="cat-pill px-3 py-1.5 rounded-full text-[11.5px] sm:text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Thuê xe tải</button>
                <button type="button" data-cat="chuyen-tro-tron-goi" onclick="filterCategory('chuyen-tro-tron-goi')" class="cat-pill px-3 py-1.5 rounded-full text-[11.5px] sm:text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Chuyển trọ A-Z</button>
                <button type="button" data-cat="chuyen-tro-sinh-vien" onclick="filterCategory('chuyen-tro-sinh-vien')" class="cat-pill px-3 py-1.5 rounded-full text-[11.5px] sm:text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Trọ sinh viên</button>
                <button type="button" data-cat="chuyen-nha-chung-cu" onclick="filterCategory('chuyen-nha-chung-cu')" class="cat-pill px-3 py-1.5 rounded-full text-[11.5px] sm:text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Nhà / Chung cư</button>
                <button type="button" data-cat="chuyen-van-phong" onclick="filterCategory('chuyen-van-phong')" class="cat-pill px-3 py-1.5 rounded-full text-[11.5px] sm:text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Văn phòng</button>
                <button type="button" data-cat="boc-xep-thao-lap" onclick="filterCategory('boc-xep-thao-lap')" class="cat-pill px-3 py-1.5 rounded-full text-[11.5px] sm:text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Bốc xếp &amp; Tháo lắp</button>
                <button type="button" data-cat="tuyen-dn-qn" onclick="filterCategory('tuyen-dn-qn')" class="cat-pill px-3 py-1.5 rounded-full text-[11.5px] sm:text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Đà Nẵng - Quảng Ngãi</button>
            </div>

            <!-- Lưới sản phẩm: 2 cột trên điện thoại, 3 cột tablet, 4 cột máy tính -->
            <div id="serviceGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
                <!-- Dữ liệu thẻ dịch vụ được render bằng JavaScript -->
            </div>

            <div id="emptySearchNotice" class="hidden text-center py-10 bg-gray-50 rounded-lg border border-gray-200 mt-4">
                <p class="text-sm text-gray-600 mb-3">Không tìm thấy dịch vụ phù hợp với từ khóa của bạn.</p>
                <button type="button" onclick="resetSearchAndFilter()" class="px-4 py-2 rounded bg-[#0B3578] text-white text-xs font-semibold">Xem lại tất cả dịch vụ</button>
            </div>
        </section>

        <!-- =========================================================
             DANH MỤC CHUYÊN TUYẾN ĐÀ NẴNG - QUẢNG NGÃI
             ========================================================= -->
        <section id="tuyen-da-nang-quang-ngai" class="w-full bg-[#F4F7FC] py-8 sm:py-12 mb-10 sm:mb-14 border-y border-gray-200">
            <div class="site-container">
                <div class="flatsome-section-title">
                    <h2>CHUYÊN TUYẾN ĐÀ NẴNG – QUẢNG NGÃI</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-[#E65100] hover:underline">Đặt lịch gửi hàng</a>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center">
                    <div class="lg:col-span-5">
                        <div class="rounded-lg overflow-hidden border border-gray-200 shadow-sm bg-white">
                            <img
                                src="https://lh3.googleusercontent.com/d/1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
                                alt="Xe tải chuyên tuyến Đà Nẵng - Quảng Ngãi Tuấn Toàn"
                                class="w-full aspect-[16/10] object-cover"
                                onerror="if(!this.dataset.fb){this.dataset.fb=1;this.src='https://drive.google.com/thumbnail?id=1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I&sz=w1000';}else{this.src='https://placehold.co/800x500/0B3578/FFFFFF?text=DA+NANG+-+QUANG+NGAI';}"
                            >
                        </div>
                    </div>

                    <div class="lg:col-span-7 space-y-4">
                        <h3 class="text-base sm:text-xl font-bold text-[#0B3578]">
                            Chành Xe &amp; Bao Xe Nguyên Chuyến Đà Nẵng ⇄ Quảng Ngãi Hằng Ngày
                        </h3>
                        <p class="text-xs sm:text-sm text-gray-700 leading-relaxed">
                            <strong>Vận tải Tuấn Toàn (Thiện Thiên An)</strong> nhận vận chuyển hàng ghép, hàng lẻ, xe máy, đồ gia dụng, hàng công trình và chuyển nhà liên tỉnh tuyến <strong>Đà Nẵng – Quảng Ngãi</strong> (TP. Quảng Ngãi, Bình Sơn, Dung Quất, KCN VSIP, Sơn Tịnh, Tư Nghĩa, Mộ Đức, Đức Phổ).
                        </p>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div class="bg-white p-3.5 rounded-lg border border-gray-200">
                                <div class="text-xs font-bold text-[#0B3578] mb-1"><i class="fa-solid fa-clock text-[#E65100] mr-1.5"></i>Lịch xe chạy cố định</div>
                                <p class="text-xs text-gray-600">2 – 3 chuyến/ngày (sáng &amp; chiều). Giao hàng trong ngày, đúng hẹn.</p>
                            </div>
                            <div class="bg-white p-3.5 rounded-lg border border-gray-200">
                                <div class="text-xs font-bold text-[#0B3578] mb-1"><i class="fa-solid fa-truck-fast text-[#E65100] mr-1.5"></i>Đa dạng hình thức gửi</div>
                                <p class="text-xs text-gray-600">Nhận gửi hàng lẻ chỉ từ 50.000₫ hoặc thuê xe tải nguyên chuyến giá ưu đãi.</p>
                            </div>
                            <div class="bg-white p-3.5 rounded-lg border border-gray-200">
                                <div class="text-xs font-bold text-[#0B3578] mb-1"><i class="fa-solid fa-location-dot text-[#E65100] mr-1.5"></i>Kho nhận hàng Đà Nẵng</div>
                                <p class="text-xs text-gray-600">113 Hoà Phú 10, Hòa Khánh, Đà Nẵng (Hỗ trợ xe trung chuyển lấy tận nhà).</p>
                            </div>
                            <div class="bg-white p-3.5 rounded-lg border border-gray-200">
                                <div class="text-xs font-bold text-[#0B3578] mb-1"><i class="fa-solid fa-shield-halved text-[#E65100] mr-1.5"></i>Cam kết an toàn</div>
                                <p class="text-xs text-gray-600">Biên nhận đầy đủ, chằng buộc kỹ càng, bồi thường 100% nếu hư hỏng do vận chuyển.</p>
                            </div>
                        </div>

                        <div class="pt-1 flex flex-wrap gap-2.5">
                            <a href="#form-bao-gia" onclick="prefillQuoteService('Chuyên tuyến Đà Nẵng - Quảng Ngãi')" class="px-5 py-2.5 rounded-md bg-[#E65100] hover:bg-[#C64300] text-white text-xs sm:text-sm font-bold transition">
                                Báo giá tuyến Đà Nẵng - Quảng Ngãi
                            </a>
                            <a href="tel:0905805634" class="px-5 py-2.5 rounded-md bg-[#0B3578] hover:bg-[#072352] text-white text-xs sm:text-sm font-semibold transition">
                                Gọi điều xe: 0905.805.634
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- =========================================================
             PHẦN BẢNG GIÁ (3 TAB CHUẨN UX BUILDER FLATSOME)
             ========================================================= -->
        <section id="bang-gia" class="site-container mb-10 sm:mb-14">
            <div class="flatsome-section-title">
                <h2>BẢNG GIÁ DỊCH VỤ MINH BẠCH</h2>
                <span class="text-[11px] sm:text-xs text-gray-500">Cập nhật mới nhất</span>
            </div>

            <!-- Nút chuyển đổi 3 bảng giá -->
            <div class="flex flex-wrap gap-2 mb-4">
                <button type="button" id="btn-tab-xe" onclick="switchPriceTab('tab-xe')" class="price-tab-btn px-3.5 py-2 rounded-md text-xs sm:text-sm font-semibold bg-[#0B3578] text-white transition">
                    1. Giá thuê xe theo tải trọng
                </button>
                <button type="button" id="btn-tab-goi" onclick="switchPriceTab('tab-goi')" class="price-tab-btn px-3.5 py-2 rounded-md text-xs sm:text-sm font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 transition">
                    2. Gói chuyển trọ trọn gói
                </button>
                <button type="button" id="btn-tab-phuphi" onclick="switchPriceTab('tab-phuphi')" class="price-tab-btn px-3.5 py-2 rounded-md text-xs sm:text-sm font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 transition">
                    3. Bảng phụ phí
                </button>
            </div>

            <!-- Tab 1: Bảng giá thuê xe theo tải trọng -->
            <div id="tab-xe" class="price-tab-panel overflow-x-auto rounded-lg border border-gray-200 shadow-sm">
                <table class="w-full pricing-table border-collapse min-w-[560px]">
                    <thead>
                        <tr>
                            <th>Loại xe tải</th>
                            <th>Kích thước thùng (D x R x C)</th>
                            <th>Giá mở cửa (4km đầu)</th>
                            <th>Km tiếp theo (5 - 20km)</th>
                            <th>Trên 20km / Đi tỉnh</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td class="font-semibold text-[#0B3578]">Xe tải 500kg</td>
                            <td>2.0m x 1.4m x 1.4m</td>
                            <td class="font-bold text-[#E65100]">220.000₫</td>
                            <td>14.000₫ / km</td>
                            <td>12.000₫ / km</td>
                        </tr>
                        <tr>
                            <td class="font-semibold text-[#0B3578]">Xe tải 1 tấn</td>
                            <td>3.0m x 1.6m x 1.6m</td>
                            <td class="font-bold text-[#E65100]">280.000₫</td>
                            <td>16.000₫ / km</td>
                            <td>13.500₫ / km</td>
                        </tr>
                        <tr>
                            <td class="font-semibold text-[#0B3578]">Xe tải 1.5 tấn</td>
                            <td>3.4m x 1.7m x 1.7m</td>
                            <td class="font-bold text-[#E65100]">350.000₫</td>
                            <td>18.000₫ / km</td>
                            <td>15.000₫ / km</td>
                        </tr>
                        <tr>
                            <td class="font-semibold text-[#0B3578]">Xe tải 2 tấn</td>
                            <td>4.3m x 1.8m x 1.8m</td>
                            <td class="font-bold text-[#E65100]">450.000₫</td>
                            <td>22.000₫ / km</td>
                            <td>17.000₫ / km</td>
                        </tr>
                        <tr>
                            <td class="font-semibold text-[#0B3578]">Xe tải 2.5 tấn (Thùng dài)</td>
                            <td>4.5m x 1.9m x 1.9m</td>
                            <td class="font-bold text-[#E65100]">520.000₫</td>
                            <td>24.000₫ / km</td>
                            <td>19.000₫ / km</td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <!-- Tab 2: Bảng giá gói chuyển trọ trọn gói -->
            <div id="tab-goi" class="price-tab-panel hidden overflow-x-auto rounded-lg border border-gray-200 shadow-sm">
                <table class="w-full pricing-table border-collapse min-w-[540px]">
                    <thead>
                        <tr>
                            <th>Gói dịch vụ trọn gói</th>
                            <th>Phù hợp với</th>
                            <th>Bao gồm</th>
                            <th>Giá trọn gói tham khảo</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td class="font-semibold text-[#0B3578]">Gói Sinh Viên Tiết Kiệm</td>
                            <td>Phòng trọ ít đồ (1-2 người)</td>
                            <td>Xe tải 500kg + Tài xế phụ xếp đồ gọn gàng</td>
                            <td class="font-bold text-[#E65100]">Từ 250.000₫</td>
                        </tr>
                        <tr>
                            <td class="font-semibold text-[#0B3578]">Gói Chuyển Trọ A-Z</td>
                            <td>Phòng trọ đầy đủ tủ lạnh, máy giặt, nệm</td>
                            <td>Xe tải 1 tấn + 2 nhân viên bốc xếp + bọc lót</td>
                            <td class="font-bold text-[#E65100]">Từ 550.000₫</td>
                        </tr>
                        <tr>
                            <td class="font-semibold text-[#0B3578]">Gói Căn Hộ / Nhà Nguyên Căn</td>
                            <td>Gia đình 2-3 phòng ngủ</td>
                            <td>Xe tải 1.5 - 2 tấn + 3-4 nhân viên + tháo lắp giường tủ</td>
                            <td class="font-bold text-[#E65100]">Từ 1.150.000₫</td>
                        </tr>
                        <tr>
                            <td class="font-semibold text-[#0B3578]">Gói Chuyển Văn Phòng Nhỏ</td>
                            <td>Công ty 5 - 15 nhân sự</td>
                            <td>Xe tải + đóng thùng hồ sơ + tháo lắp bàn ghế làm việc</td>
                            <td class="font-bold text-[#E65100]">Từ 1.350.000₫</td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <!-- Tab 3: Phụ phí -->
            <div id="tab-phuphi" class="price-tab-panel hidden overflow-x-auto rounded-lg border border-gray-200 shadow-sm">
                <table class="w-full pricing-table border-collapse min-w-[520px]">
                    <thead>
                        <tr>
                            <th>Loại phụ phí</th>
                            <th>Quy định áp dụng</th>
                            <th>Mức phí công khai</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td class="font-semibold text-[#0B3578]">Phí chờ bốc hàng</td>
                            <td>Miễn phí 45 phút đầu khi lên/xuống hàng. Sau 45 phút tính giờ chờ.</td>
                            <td class="font-bold text-[#E65100]">60.000₫ / giờ</td>
                        </tr>
                        <tr>
                            <td class="font-semibold text-[#0B3578]">Phí bưng bê lên lầu (không thang máy)</td>
                            <td>Tính theo tầng (từ tầng 2 trở lên) hoặc hẻm sâu xe tải không vào sát cửa.</td>
                            <td class="font-bold text-[#E65100]">50.000₫ – 100.000₫ / tầng</td>
                        </tr>
                        <tr>
                            <td class="font-semibold text-[#0B3578]">Phí đi tỉnh (Quảng Nam, Quảng Ngãi, Huế)</td>
                            <td>Cước tính trọn chuyến theo quãng đường, đã giảm 30% cho chiều về trong ngày.</td>
                            <td class="font-bold text-[#E65100]">Báo giá trọn gói trước khi chạy</td>
                        </tr>
                        <tr>
                            <td class="font-semibold text-[#0B3578]">Phí tháo lắp nội thất / thiết bị</td>
                            <td>Tháo lắp giường gỗ, tủ quần áo lớn, bàn làm việc, máy giặt, bình nóng lạnh.</td>
                            <td class="font-bold text-[#E65100]">Từ 100.000₫ / món</td>
                        </tr>
                    </tbody>
                </table>
            </div>
            <p class="text-[11.5px] text-gray-500 mt-2.5">
                * Lưu ý: Giá thực tế được báo chính xác và cố định trước khi thực hiện qua Hotline/Zalo <strong>0905.805.634</strong>, cam kết không phát sinh chi phí ẩn.
            </p>
        </section>

        <!-- =========================================================
             QUY TRÌNH ĐẶT XE & VẬN CHUYỂN (5 BƯỚC ĐƠN GIẢN)
             ========================================================= -->
        <section id="quy-trinh" class="w-full bg-[#F8FAFC] py-8 sm:py-12 mb-10 sm:mb-14 border-y border-gray-200">
            <div class="site-container">
                <div class="flatsome-section-title">
                    <h2>QUY TRÌNH ĐẶT XE &amp; VẬN CHUYỂN</h2>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3 sm:gap-4">
                    <div class="bg-white p-4 rounded-lg border border-gray-200 text-center flex flex-col items-center">
                        <div class="w-11 h-11 rounded-full bg-[#0B3578] text-white font-bold text-sm flex items-center justify-center mb-3">01</div>
                        <h3 class="text-xs sm:text-sm font-bold text-[#0B3578] mb-1.5">Tiếp nhận yêu cầu</h3>
                        <p class="text-xs text-gray-600 leading-relaxed">Khách hàng gọi 0905.805.634, nhắn Zalo hoặc điền form báo giá trên web.</p>
                    </div>
                    <div class="bg-white p-4 rounded-lg border border-gray-200 text-center flex flex-col items-center">
                        <div class="w-11 h-11 rounded-full bg-[#0B3578] text-white font-bold text-sm flex items-center justify-center mb-3">02</div>
                        <h3 class="text-xs sm:text-sm font-bold text-[#0B3578] mb-1.5">Tư vấn &amp; Báo giá</h3>
                        <p class="text-xs text-gray-600 leading-relaxed">Tư vấn đúng tải trọng xe tiết kiệm nhất và chốt giá trọn gói minh bạch.</p>
                    </div>
                    <div class="bg-white p-4 rounded-lg border border-gray-200 text-center flex flex-col items-center">
                        <div class="w-11 h-11 rounded-full bg-[#0B3578] text-white font-bold text-sm flex items-center justify-center mb-3">03</div>
                        <h3 class="text-xs sm:text-sm font-bold text-[#0B3578] mb-1.5">Đóng gói &amp; Bốc xếp</h3>
                        <p class="text-xs text-gray-600 leading-relaxed">Tháo lắp nội thất, bọc lót chống trầy xước và sắp xếp khoa học lên thùng xe.</p>
                    </div>
                    <div class="bg-white p-4 rounded-lg border border-gray-200 text-center flex flex-col items-center">
                        <div class="w-11 h-11 rounded-full bg-[#0B3578] text-white font-bold text-sm flex items-center justify-center mb-3">04</div>
                        <h3 class="text-xs sm:text-sm font-bold text-[#0B3578] mb-1.5">Vận chuyển an toàn</h3>
                        <p class="text-xs text-gray-600 leading-relaxed">Tài xế rành đường Đà Nẵng – Quảng Ngãi di chuyển đúng hẹn, cẩn thận.</p>
                    </div>
                    <div class="bg-white p-4 rounded-lg border border-gray-200 text-center flex flex-col items-center sm:col-span-2 lg:col-span-1">
                        <div class="w-11 h-11 rounded-full bg-[#E65100] text-white font-bold text-sm flex items-center justify-center mb-3">05</div>
                        <h3 class="text-xs sm:text-sm font-bold text-[#0B3578] mb-1.5">Nghiệm thu &amp; Thanh toán</h3>
                        <p class="text-xs text-gray-600 leading-relaxed">Khách kiểm tra nguyên vẹn tài sản, lắp đặt lại vị trí mong muốn rồi thanh toán.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- =========================================================
             DANH MỤC CÁC BÀI VIẾT TIN TỨC TRANG CHỦ
             (Sử dụng đúng 3 link ảnh Google Drive tin tức)
             ========================================================= -->
        <section id="tin-tuc" class="site-container mb-10 sm:mb-14">
            <div class="flatsome-section-title">
                <h2>TIN TỨC &amp; KINH NGHIỆM VẬN CHUYỂN</h2>
                <span class="text-xs text-gray-500">Cẩm nang chuyển nhà</span>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-4 sm:gap-5">
                <!-- Bài viết 1 -->
                <article class="flatsome-card cursor-pointer" onclick="openArticleModal(0)">
                    <div class="flatsome-img-box">
                        <img
                            src="https://lh3.googleusercontent.com/d/1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76"
                            alt="Kinh nghiệm thuê xe tải chuyển phòng trọ sinh viên tiết kiệm tại Đà Nẵng"
                            onerror="if(!this.dataset.fb){this.dataset.fb=1;this.src='https://drive.google.com/thumbnail?id=1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76&sz=w800';}else{this.src='https://placehold.co/600x450/0B3578/FFFFFF?text=TIN+TUC+1';}"
                        >
                    </div>
                    <div class="p-3.5 sm:p-4 flex flex-col flex-1">
                        <span class="text-[11px] text-gray-400 mb-1">Kinh nghiệm chuyển trọ • Vận tải Tuấn Toàn</span>
                        <h3 class="text-sm sm:text-[15px] font-bold text-[#222] hover:text-[#0B3578] leading-snug mb-2">
                            Kinh nghiệm thuê xe tải chuyển phòng trọ sinh viên tiết kiệm tại Đà Nẵng
                        </h3>
                        <p class="text-xs text-gray-600 leading-relaxed mb-3 flex-1">
                            Hướng dẫn cách phân loại đồ đạc, chọn tải trọng xe 500kg hay 1 tấn hợp lý và mẹo sắp xếp giúp tiết kiệm đến 30% chi phí chuyển trọ.
                        </p>
                        <span class="text-xs font-semibold text-[#E65100] inline-flex items-center gap-1">
                            Đọc chi tiết <i class="fa-solid fa-arrow-right text-[10px]"></i>
                        </span>
                    </div>
                </article>

                <!-- Bài viết 2 -->
                <article class="flatsome-card cursor-pointer" onclick="openArticleModal(1)">
                    <div class="flatsome-img-box">
                        <img
                            src="https://lh3.googleusercontent.com/d/1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0"
                            alt="Lịch chạy xe ghép hàng tuyến Đà Nẵng - Quảng Ngãi mới nhất"
                            onerror="if(!this.dataset.fb){this.dataset.fb=1;this.src='https://drive.google.com/thumbnail?id=1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0&sz=w800';}else{this.src='https://placehold.co/600x450/0B3578/FFFFFF?text=TIN+TUC+2';}"
                        >
                    </div>
                    <div class="p-3.5 sm:p-4 flex flex-col flex-1">
                        <span class="text-[11px] text-gray-400 mb-1">Chuyên tuyến liên tỉnh • Vận tải Tuấn Toàn</span>
                        <h3 class="text-sm sm:text-[15px] font-bold text-[#222] hover:text-[#0B3578] leading-snug mb-2">
                            Gửi hàng tuyến Đà Nẵng – Quảng Ngãi nhận trong ngày cần lưu ý gì?
                        </h3>
                        <p class="text-xs text-gray-600 leading-relaxed mb-3 flex-1">
                            Cập nhật khung giờ xuất bến hằng ngày từ Hòa Khánh (Đà Nẵng) đi TP. Quảng Ngãi, KCN VSIP, Dung Quất và cách đóng gói hàng dễ vỡ an toàn.
                        </p>
                        <span class="text-xs font-semibold text-[#E65100] inline-flex items-center gap-1">
                            Đọc chi tiết <i class="fa-solid fa-arrow-right text-[10px]"></i>
                        </span>
                    </div>
                </article>

                <!-- Bài viết 3 -->
                <article class="flatsome-card cursor-pointer" onclick="openArticleModal(2)">
                    <div class="flatsome-img-box">
                        <img
                            src="https://lh3.googleusercontent.com/d/1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt"
                            alt="Cách đóng gói đồ điện tử, tủ lạnh, máy giặt khi chuyển nhà chung cư"
                            onerror="if(!this.dataset.fb){this.dataset.fb=1;this.src='https://drive.google.com/thumbnail?id=1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt&sz=w800';}else{this.src='https://placehold.co/600x450/0B3578/FFFFFF?text=TIN+TUC+3';}"
                        >
                    </div>
                    <div class="p-3.5 sm:p-4 flex flex-col flex-1">
                        <span class="text-[11px] text-gray-400 mb-1">Chuyển nhà trọn gói • Vận tải Tuấn Toàn</span>
                        <h3 class="text-sm sm:text-[15px] font-bold text-[#222] hover:text-[#0B3578] leading-snug mb-2">
                            Lưu ý quan trọng khi vận chuyển tủ lạnh, máy giặt và nội thất gỗ
                        </h3>
                        <p class="text-xs text-gray-600 leading-relaxed mb-3 flex-1">
                            Quy trình xả đá tủ lạnh, cố định lồng máy giặt, quấn màng PE và tháo lắp giường tủ đúng kỹ thuật để không hư hỏng trong quá trình di dời.
                        </p>
                        <span class="text-xs font-semibold text-[#E65100] inline-flex items-center gap-1">
                            Đọc chi tiết <i class="fa-solid fa-arrow-right text-[10px]"></i>
                        </span>
                    </div>
                </article>
            </div>
        </section>

        <!-- =========================================================
             FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ + GOOGLE MAP + FANPAGE FACEBOOK
             ========================================================= -->
        <section id="lien-he" class="site-container">
            <div class="flatsome-section-title">
                <h2>YÊU CẦU BÁO GIÁ – BẢN ĐỒ &amp; FANPAGE CHÍNH THỨC</h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
                <!-- Cột 1: Form yêu cầu và báo giá trang chủ -->
                <div id="form-bao-gia" class="lg:col-span-5 bg-[#F8FAFC] p-4 sm:p-6 rounded-lg border border-gray-200">
                    <h3 class="text-sm sm:text-base font-bold text-[#0B3578] uppercase mb-1">
                        ĐĂNG KÝ YÊU CẦU &amp; NHẬN BÁO GIÁ NHANH
                    </h3>
                    <p class="text-xs text-gray-600 mb-4">
                        Để lại thông tin, Vận tải Tuấn Toàn sẽ gọi lại báo giá chính xác sau 5 phút.
                    </p>

                    <form id="quoteForm" class="space-y-3">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div>
                                <label for="qName" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                                <input id="qName" type="text" required placeholder="Nhập họ tên..." class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-gray-300 rounded-md focus:outline-none focus:border-[#0B3578]">
                            </div>
                            <div>
                                <label for="qPhone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                <input id="qPhone" type="tel" required placeholder="VD: 0905xxxxxx" class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-gray-300 rounded-md focus:outline-none focus:border-[#0B3578]">
                            </div>
                        </div>

                        <div>
                            <label for="qService" class="block text-xs font-semibold text-gray-700 mb-1">Dịch vụ cần báo giá</label>
                            <select id="qService" class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-gray-300 rounded-md focus:outline-none focus:border-[#0B3578]">
                                <option value="Thuê xe tải chở đồ">Thuê xe tải chở đồ (500kg - 2.5 tấn)</option>
                                <option value="Chuyển trọ trọn gói (A-Z)">Chuyển trọ trọn gói (A-Z)</option>
                                <option value="Chuyển phòng trọ sinh viên (Giá rẻ)">Chuyển phòng trọ sinh viên (Giá rẻ)</option>
                                <option value="Chuyển nhà / Căn hộ chung cư">Chuyển nhà / Căn hộ chung cư</option>
                                <option value="Chuyển văn phòng nhỏ">Chuyển văn phòng nhỏ</option>
                                <option value="Dịch vụ bốc xếp / Tháo lắp nội thất">Dịch vụ bốc xếp / Tháo lắp nội thất</option>
                                <option value="Chuyên tuyến Đà Nẵng - Quảng Ngãi">Chuyên tuyến Đà Nẵng - Quảng Ngãi</option>
                            </select>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div>
                                <label for="qFrom" class="block text-xs font-semibold text-gray-700 mb-1">Điểm đi (Nơi nhận đồ)</label>
                                <input id="qFrom" type="text" placeholder="VD: Hòa Khánh, Đà Nẵng" class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-gray-300 rounded-md focus:outline-none focus:border-[#0B3578]">
                            </div>
                            <div>
                                <label for="qTo" class="block text-xs font-semibold text-gray-700 mb-1">Điểm đến (Nơi giao đồ)</label>
                                <input id="qTo" type="text" placeholder="VD: Hải Châu / Quảng Ngãi" class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-gray-300 rounded-md focus:outline-none focus:border-[#0B3578]">
                            </div>
                        </div>

                        <div>
                            <label for="qNote" class="block text-xs font-semibold text-gray-700 mb-1">Mô tả đồ đạc / Thời gian dự kiến</label>
                            <textarea id="qNote" rows="3" placeholder="VD: 1 tủ lạnh, 1 máy giặt, 5 thùng đồ, cần xe 1 tấn sáng mai..." class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-gray-300 rounded-md focus:outline-none focus:border-[#0B3578]"></textarea>
                        </div>

                        <button type="submit" class="w-full py-2.5 rounded-md bg-[#E65100] hover:bg-[#C64300] text-white text-xs sm:text-sm font-bold uppercase tracking-wide shadow transition">
                            <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi Yêu Cầu Báo Giá Ngay
                        </button>
                    </form>
                </div>

                <!-- Cột 2: Bản đồ Google Map ngoài trang chủ -->
                <div class="lg:col-span-4 bg-white rounded-lg border border-gray-200 overflow-hidden flex flex-col">
                    <div class="p-3.5 bg-[#0B3578] text-white flex items-center justify-between">
                        <h3 class="text-xs sm:text-sm font-bold uppercase">
                            <i class="fa-solid fa-map-location-dot mr-1.5 text-[#FFD54F]"></i>Bản Đồ Bãi Xe
                        </h3>
                        <a href="https://www.google.com/maps/search/?api=1&query=113+H%C3%B2a+Ph%C3%BA+10,+H%C3%B2a+Kh%C3%A1nh,+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="text-[11px] text-[#FFD54F] hover:underline font-medium">
                            Chỉ đường <i class="fa-solid fa-up-right-from-square ml-0.5"></i>
                        </a>
                    </div>
                    <div class="flex-1 min-h-[280px] relative bg-gray-100">
                        <iframe
                            title="Bản đồ Vận tải Tuấn Toàn - 113 Hoà Phú 10, Hòa Khánh, Đà Nẵng"
                            src="https://maps.google.com/maps?q=113%20H%C3%B2a%20Ph%C3%BA%2010,%20H%C3%B2a%20Kh%C3%A1nh,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                            class="w-full h-full min-h-[280px] border-0"
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade"
                            allowfullscreen>
                        </iframe>
                    </div>
                    <div class="p-3 bg-gray-50 border-t border-gray-200 text-xs text-gray-700">
                        <strong>Địa chỉ:</strong> 113 Hoà Phú 10, Hòa Khánh, Đà Nẵng
                    </div>
                </div>

                <!-- Cột 3: Fanpage Facebook ngoài trang chủ -->
                <div class="lg:col-span-3 bg-white rounded-lg border border-gray-200 overflow-hidden flex flex-col">
                    <div class="p-3.5 bg-[#1877F2] text-white flex items-center justify-between">
                        <h3 class="text-xs sm:text-sm font-bold uppercase">
                            <i class="fa-brands fa-facebook mr-1.5"></i>Fanpage Facebook
                        </h3>
                        <a href="https://www.facebook.com/profile.php?id=61577907440197" target="_blank" rel="noopener noreferrer" class="text-[11px] text-white/95 hover:underline font-medium">
                            Mở trang
                        </a>
                    </div>

                    <!-- Khối hiển thị Fanpage trực tiếp + Card nhận diện chính chủ -->
                    <div class="p-3.5 flex flex-col flex-1 justify-between gap-3">
                        <div class="flex items-center gap-3 pb-3 border-b border-gray-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1Ia6oX3BdwbSilf-7F5sPu_yQCDLhJiAh"
                                alt="Fanpage Vận tải Tuấn Toàn"
                                class="w-12 h-12 rounded-full object-contain border border-gray-200 bg-white p-0.5 shrink-0"
                                onerror="this.src='https://placehold.co/64x64/0B3578/FFFFFF?text=TT';"
                            >
                            <div class="min-w-0">
                                <div class="text-xs sm:text-sm font-bold text-[#0B3578] truncate">Vận Tải Tuấn Toàn</div>
                                <div class="text-[11px] text-gray-500">Thiện Thiên An • Đà Nẵng</div>
                                <div class="text-[11px] text-[#1877F2] font-semibold mt-0.5">Phản hồi nhanh qua Messenger</div>
                            </div>
                        </div>

                        <!-- Facebook Page Plugin Iframe -->
                        <div class="w-full overflow-hidden rounded border border-gray-100 bg-gray-50">
                            <iframe
                                title="Fanpage Vận Tải Tuấn Toàn"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D61577907440197&tabs=timeline&width=340&height=210&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                class="w-full h-[210px] border-0 overflow-hidden"
                                scrolling="no"
                                frameborder="0"
                                allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                            </iframe>
                        </div>

                        <a href="https://www.facebook.com/profile.php?id=61577907440197" target="_blank" rel="noopener noreferrer" class="w-full py-2 rounded-md bg-[#1877F2] hover:bg-[#145DBF] text-white text-xs font-bold text-center transition">
                            <i class="fa-brands fa-facebook-f mr-1.5"></i>Theo Dõi &amp; Nhắn Tin Fanpage
                        </a>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- =========================================================
         FOOTER CHÂN TRANG CHUẨN DOANH NGHIỆP
         ========================================================= -->
    <footer class="w-full bg-[#072352] text-gray-200 pt-9 pb-6 border-t-4 border-[#E65100]">
        <div class="site-container">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 pb-7 border-b border-white/15">
                <!-- Cột thông tin công ty -->
                <div class="lg:col-span-2 space-y-2.5">
                    <div class="flex items-center gap-2.5">
                        <img
                            src="https://lh3.googleusercontent.com/d/1Ia6oX3BdwbSilf-7F5sPu_yQCDLhJiAh"
                            alt="Logo Vận Tải Tuấn Toàn"
                            class="h-10 w-auto bg-white rounded p-1 object-contain"
                            onerror="this.src='https://placehold.co/110x40/FFFFFF/0B3578?text=TUAN+TOAN';"
                        >
                        <div>
                            <div class="text-sm font-extrabold text-white uppercase">CÔNG TY TNHH MỘT THÀNH VIÊN VẬN TẢI THIỆN THIÊN AN</div>
                            <div class="text-xs text-[#FFD54F] font-semibold">Thương hiệu: Vận Tải Tuấn Toàn</div>
                        </div>
                    </div>
                    <p class="text-xs text-gray-300 leading-relaxed pt-1">
                        Đơn vị chuyên cho thuê xe tải chở đồ, chuyển trọ trọn gói sinh viên, chuyển nhà chung cư, văn phòng tại Đà Nẵng và chuyên tuyến gửi hàng Đà Nẵng – Quảng Ngãi uy tín, đúng hẹn.
                    </p>
                    <ul class="space-y-1.5 text-xs text-gray-200 pt-1">
                        <li><i class="fa-solid fa-location-dot text-[#FFD54F] w-4"></i> <strong>Địa chỉ:</strong> 113 Hoà Phú 10, Hòa Khánh, Đà Nẵng</li>
                        <li><i class="fa-solid fa-phone text-[#FFD54F] w-4"></i> <strong>Hotline / Zalo:</strong> <a href="tel:0905805634" class="text-[#FFD54F] font-bold hover:underline">0905.805.634</a></li>
                        <li><i class="fa-solid fa-globe text-[#FFD54F] w-4"></i> <strong>Website:</strong> nhaxetuantoan.com</li>
                        <li><i class="fa-solid fa-file-invoice text-[#FFD54F] w-4"></i> <strong>Mã số thuế:</strong> 4001327189</li>
                    </ul>
                </div>

                <!-- Cột dịch vụ nhanh -->
                <div>
                    <h4 class="text-xs font-bold uppercase text-white tracking-wider mb-3 border-b border-white/15 pb-1.5">Dịch Vụ Chính</h4>
                    <ul class="space-y-2 text-xs text-gray-300">
                        <li><a href="#dich-vu" onclick="filterCategory('thue-xe-tai')" class="hover:text-[#FFD54F]">Thuê xe tải chở đồ</a></li>
                        <li><a href="#dich-vu" onclick="filterCategory('chuyen-tro-tron-goi')" class="hover:text-[#FFD54F]">Chuyển trọ trọn gói (A-Z)</a></li>
                        <li><a href="#dich-vu" onclick="filterCategory('chuyen-tro-sinh-vien')" class="hover:text-[#FFD54F]">Chuyển phòng trọ sinh viên</a></li>
                        <li><a href="#dich-vu" onclick="filterCategory('chuyen-nha-chung-cu')" class="hover:text-[#FFD54F]">Chuyển nhà / Căn hộ chung cư</a></li>
                        <li><a href="#dich-vu" onclick="filterCategory('chuyen-van-phong')" class="hover:text-[#FFD54F]">Chuyển văn phòng nhỏ</a></li>
                        <li><a href="#dich-vu" onclick="filterCategory('boc-xep-thao-lap')" class="hover:text-[#FFD54F]">Bốc xếp / Tháo lắp nội thất</a></li>
                    </ul>
                </div>

                <!-- Cột liên kết hỗ trợ -->
                <div>
                    <h4 class="text-xs font-bold uppercase text-white tracking-wider mb-3 border-b border-white/15 pb-1.5">Hỗ Trợ Khách Hàng</h4>
                    <ul class="space-y-2 text-xs text-gray-300">
                        <li><a href="#tuyen-da-nang-quang-ngai" class="hover:text-[#FFD54F]">Chuyên tuyến Đà Nẵng – Quảng Ngãi</a></li>
                        <li><a href="#bang-gia" class="hover:text-[#FFD54F]">Bảng giá cước &amp; phụ phí</a></li>
                        <li><a href="#quy-trinh" class="hover:text-[#FFD54F]">Quy trình đặt xe 5 bước</a></li>
                        <li><a href="#tin-tuc" class="hover:text-[#FFD54F]">Tin tức vận chuyển</a></li>
                        <li><a href="#form-bao-gia" class="hover:text-[#FFD54F]">Đăng ký báo giá nhanh</a></li>
                    </ul>
                </div>
            </div>

            <div class="pt-4 text-center text-[11.5px] text-gray-400">
                © 2026 CÔNG TY TNHH MTV VẬN TẢI THIỆN THIÊN AN (Vận Tải Tuấn Toàn) – nhaxetuantoan.com. All rights reserved.
            </div>
        </div>
    </footer>

    <!-- =========================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
         1. Phiên bản MÁY TÍNH: Nổi dọc gọn bên góc phải
         2. Phiên bản ĐIỆN THOẠI: Thanh cố định 3 nút đáy màn hình
         ========================================================= -->
    <!-- Nút liên hệ nổi cho Máy tính (md trở lên) -->
    <div class="hidden md:flex fixed right-4 bottom-6 z-50 flex-col items-end gap-2.5">
        <a href="https://www.facebook.com/profile.php?id=61577907440197" target="_blank" rel="noopener noreferrer" title="Chat Facebook Fanpage" class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#145DBF] text-white px-3.5 py-2.5 rounded-full shadow-lg transition">
            <i class="fa-brands fa-facebook-f text-base w-5 text-center"></i>
            <span class="text-xs font-bold">Facebook</span>
        </a>
        <a href="https://zalo.me/0905805634" target="_blank" rel="noopener noreferrer" title="Chat Zalo 0905.805.634" class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0052CC] text-white px-3.5 py-2.5 rounded-full shadow-lg transition">
            <span class="font-extrabold text-xs bg-white text-[#0068FF] rounded-full w-5 h-5 flex items-center justify-center">Z</span>
            <span class="text-xs font-bold">Chat Zalo</span>
        </a>
        <a href="tel:0905805634" title="Gọi Hotline 0905.805.634" class="hotline-pulse flex items-center gap-2 bg-[#E65100] hover:bg-[#C64300] text-white px-4 py-2.5 rounded-full shadow-xl transition">
            <i class="fa-solid fa-phone-volume text-sm"></i>
            <span class="text-xs font-extrabold tracking-wide">0905.805.634</span>
        </a>
    </div>

    <!-- Thanh liên hệ nổi bật cho Điện thoại (dưới md) -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-gray-200 shadow-[0_-4px_14px_rgba(0,0,0,0.1)] grid grid-cols-3 gap-1.5 p-1.5">
        <a href="tel:0905805634" class="flex items-center justify-center gap-1.5 py-2.5 rounded-md bg-[#E65100] text-white text-xs font-bold shadow-sm">
            <i class="fa-solid fa-phone-volume"></i>
            <span>Hotline</span>
        </a>
        <a href="https://zalo.me/0905805634" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2.5 rounded-md bg-[#0068FF] text-white text-xs font-bold shadow-sm">
            <span class="font-extrabold text-[10px] bg-white text-[#0068FF] rounded-full w-4 h-4 flex items-center justify-center">Z</span>
            <span>Zalo</span>
        </a>
        <a href="https://www.facebook.com/profile.php?id=61577907440197" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2.5 rounded-md bg-[#1877F2] text-white text-xs font-bold shadow-sm">
            <i class="fa-brands fa-facebook-f"></i>
            <span>Facebook</span>
        </a>
    </div>

    <!-- =========================================================
         NGĂN KÉO GIỎ DỊCH VỤ (CART DRAWER)
         ========================================================= -->
    <div id="cartDrawerOverlay" class="hidden fixed inset-0 bg-black/50 z-[70]" onclick="closeCartDrawer()"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 h-full w-full max-w-sm bg-white z-[80] shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
        <div class="p-4 bg-[#0B3578] text-white flex items-center justify-between">
            <h3 class="text-sm font-bold uppercase"><i class="fa-solid fa-cart-shopping mr-2"></i>Giỏ Dịch Vụ Đã Chọn</h3>
            <button type="button" onclick="closeCartDrawer()" class="w-8 h-8 rounded-full hover:bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark text-base"></i>
            </button>
        </div>

        <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3">
            <!-- Danh sách dịch vụ trong giỏ -->
        </div>

        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-gray-700">Tạm tính ước lượng:</span>
                <span id="cartTotalPrice" class="font-extrabold text-[#E65100] text-base">0₫</span>
            </div>
            <button type="button" onclick="checkoutCartToQuote()" class="w-full py-2.5 rounded-md bg-[#E65100] hover:bg-[#C64300] text-white text-xs sm:text-sm font-bold uppercase transition">
                Chuyển Sang Form Báo Giá
            </button>
        </div>
    </aside>

    <!-- =========================================================
         MODAL CHI TIẾT DỊCH VỤ / BÀI VIẾT & THÔNG BÁO (KHÔNG DÙNG ALERT)
         ========================================================= -->
    <div id="detailModal" class="hidden fixed inset-0 z-[90] bg-black/60 flex items-center justify-center p-3" onclick="if(event.target===this) closeDetailModal()">
        <div class="bg-white rounded-lg max-w-lg w-full max-h-[88vh] overflow-y-auto shadow-2xl">
            <div class="p-3.5 bg-[#0B3578] text-white flex items-center justify-between sticky top-0 z-10">
                <h3 id="modalTitle" class="text-sm font-bold pr-2">Chi tiết</h3>
                <button type="button" onclick="closeDetailModal()" class="w-8 h-8 rounded-full hover:bg-white/15 flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div id="modalBody" class="p-4 text-xs sm:text-sm text-gray-700 space-y-3"></div>
        </div>
    </div>

    <!-- Hộp thông báo Toast gọn đẹp -->
    <div id="toastBox" class="fixed top-20 right-4 z-[100] hidden max-w-xs bg-[#0B3578] text-white text-xs sm:text-sm font-medium px-4 py-3 rounded-lg shadow-xl border-l-4 border-[#FFD54F]"></div>

    <!-- =========================================================
         JAVASCRIPT XỬ LÝ TƯƠNG TÁC, SLIDER 3 GIÂY, GIỎ HÀNG & LỌC
         ========================================================= -->
    <script>
        /* =========================================================
           1. DỮ LIỆU DỊCH VỤ / SẢN PHẨM CHUẨN FLATSOME
           (Sử dụng đúng bộ link ảnh Google Drive của khách hàng)
           ========================================================= */
        const SERVICES = [
            {
                id: 'svc-1',
                category: 'thue-xe-tai',
                categoryLabel: 'Thuê xe tải chở đồ',
                title: 'Thuê xe tải chở đồ nội thành Đà Nẵng (500kg – 2 tấn)',
                oldPrice: 280000,
                salePrice: 220000,
                discount: '-21%',
                unit: '/chuyến',
                driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
                desc: 'Dịch vụ cho thuê xe tải thùng kín, mui bạt tải trọng từ 500kg, 1 tấn, 1.5 tấn đến 2 tấn chở hàng nội thành Đà Nẵng. Xe sạch sẽ, có mặt nhanh sau 20 phút đặt.'
            },
            {
                id: 'svc-2',
                category: 'chuyen-tro-tron-goi',
                categoryLabel: 'Chuyển trọ trọn gói (A-Z)',
                title: 'Chuyển trọ trọn gói (A-Z) Đà Nẵng bao bốc xếp',
                oldPrice: 680000,
                salePrice: 550000,
                discount: '-19%',
                unit: '/gói',
                driveId: '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0',
                desc: 'Gói chuyển trọ trọn gói từ A đến Z gồm xe tải chuyên dụng, 2 nhân viên hỗ trợ đóng gói, khuân vác, bọc lót tủ lạnh/máy giặt và sắp xếp tận phòng mới.'
            },
            {
                id: 'svc-3',
                category: 'chuyen-tro-sinh-vien',
                categoryLabel: 'Chuyển trọ sinh viên',
                title: 'Chuyển phòng trọ sinh viên (Giá rẻ ưu đãi)',
                oldPrice: 320000,
                salePrice: 250000,
                discount: '-22%',
                unit: '/gói',
                driveId: '1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt',
                desc: 'Ưu đãi đặc biệt dành cho sinh viên khu vực Hòa Khánh, Liên Chiểu, Hải Châu, Sơn Trà, Ngũ Hành Sơn. Giá siêu tiết kiệm, tài xế nhiệt tình phụ bốc đồ.'
            },
            {
                id: 'svc-4',
                category: 'chuyen-nha-chung-cu',
                categoryLabel: 'Chuyển nhà / Chung cư',
                title: 'Chuyển nhà nguyên căn / Căn hộ chung cư trọn gói',
                oldPrice: 1400000,
                salePrice: 1150000,
                discount: '-18%',
                unit: '/gói',
                driveId: '1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n',
                desc: 'Chuyên chuyển nhà gia đình và căn hộ chung cư tại Đà Nẵng. Hỗ trợ đăng ký thang máy hầm chung cư, bọc màng PE chống trầy sofa, tivi, tủ gỗ.'
            },
            {
                id: 'svc-5',
                category: 'chuyen-van-phong',
                categoryLabel: 'Chuyển văn phòng nhỏ',
                title: 'Dịch vụ chuyển văn phòng nhỏ, thiết bị công ty',
                oldPrice: 1600000,
                salePrice: 1350000,
                discount: '-16%',
                unit: '/gói',
                driveId: '14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN',
                desc: 'Tháo lắp bàn ghế làm việc, đóng thùng hồ sơ chứng từ, vận chuyển máy tính, máy in an toàn và nhanh gọn kể cả ngoài giờ hành chính hoặc cuối tuần.'
            },
            {
                id: 'svc-6',
                category: 'boc-xep-thao-lap',
                categoryLabel: 'Bốc xếp / Tháo lắp',
                title: 'Dịch vụ bốc xếp hàng hóa & Tháo lắp nội thất',
                oldPrice: 350000,
                salePrice: 290000,
                discount: '-17%',
                unit: '/nhân công',
                driveId: '1WmhFO-N9owwlmwGlJu7yyVgqdJyw8k3D',
                desc: 'Đội ngũ bốc xếp khỏe mạnh, cẩn thận, có đầy đủ dụng cụ chuyên dụng tháo lắp giường gỗ, tủ quần áo, kệ tivi, bàn họp đúng kỹ thuật.'
            },
            {
                id: 'svc-7',
                category: 'tuyen-dn-qn',
                categoryLabel: 'Đà Nẵng - Quảng Ngãi',
                title: 'Gửi hàng ghép chành xe tuyến Đà Nẵng – Quảng Ngãi',
                oldPrice: 80000,
                salePrice: 50000,
                discount: '-37%',
                unit: '/kiện',
                driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
                desc: 'Nhận gửi hàng lẻ, hàng ghép, xe máy, đồ gia dụng tuyến Đà Nẵng ⇄ Quảng Ngãi hằng ngày. Giao nhận tận nơi tại Hòa Khánh và TP. Quảng Ngãi.'
            },
            {
                id: 'svc-8',
                category: 'tuyen-dn-qn',
                categoryLabel: 'Đà Nẵng - Quảng Ngãi',
                title: 'Thuê xe tải nguyên chuyến Đà Nẵng – Quảng Ngãi',
                oldPrice: 1750000,
                salePrice: 1450000,
                discount: '-17%',
                unit: '/chuyến',
                driveId: '1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n',
                desc: 'Bao xe tải nguyên chuyến 1 tấn – 2.5 tấn chạy thẳng Đà Nẵng ⇄ Quảng Ngãi (Bình Sơn, Dung Quất, VSIP, Đức Phổ). Không ghép hàng, giao ngay trong ngày.'
            }
        ];

        const ARTICLES = [
            {
                title: 'Kinh nghiệm thuê xe tải chuyển phòng trọ sinh viên tiết kiệm tại Đà Nẵng',
                driveId: '1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76',
                content: `
                    <p>Chuyển phòng trọ đối với sinh viên thường gặp nhiều khó khăn khi có nhiều đồ lặt vặt như sách vở, bàn học, quạt, bếp và quần áo. Để tiết kiệm chi phí tối đa, bạn nên áp dụng 4 mẹo sau:</p>
                    <ul class="list-disc pl-5 space-y-1.5">
                        <li><strong>Đóng gói gọn gàng trước khi xe tới:</strong> Cho quần áo vào bao tải sạch hoặc thùng carton, dán băng keo chắc chắn để giảm thời gian chờ xe.</li>
                        <li><strong>Chọn đúng tải trọng xe:</strong> Với phòng trọ 1-2 người ít đồ nội thất, xe tải 500kg hoặc 1 tấn của Vận tải Tuấn Toàn là lựa chọn tiết kiệm nhất.</li>
                        <li><strong>Chụp ảnh đồ gửi qua Zalo 0905.805.634:</strong> Giúp nhà xe báo đúng giá trọn gói ngay từ đầu, tránh phát sinh.</li>
                        <li><strong>Đặt xe trước 1 ngày:</strong> Giúp bạn chủ động khung giờ mát mẻ và tránh giờ cấm tải.</li>
                    </ul>
                `
            },
            {
                title: 'Gửi hàng tuyến Đà Nẵng – Quảng Ngãi nhận trong ngày cần lưu ý gì?',
                driveId: '1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0',
                content: `
                    <p>Tuyến vận tải <strong>Đà Nẵng – Quảng Ngãi</strong> của Công ty TNHH MTV Vận tải Thiện Thiên An (Vận tải Tuấn Toàn) khởi hành cố định mỗi ngày từ bãi xe 113 Hoà Phú 10, Hòa Khánh, Đà Nẵng.</p>
                    <ul class="list-disc pl-5 space-y-1.5">
                        <li><strong>Ghi rõ thông tin người nhận:</strong> Tên, số điện thoại và địa chỉ giao hàng (TP. Quảng Ngãi, KCN VSIP, Dung Quất, Đức Phổ...) trực tiếp lên kiện hàng.</li>
                        <li><strong>Đóng gói hàng dễ vỡ:</strong> Chèn xốp hoặc thùng carton dày và báo trước cho tài xế để ưu tiên xếp vị trí trên cùng.</li>
                        <li><strong>Hỗ trợ lấy hàng tận nơi:</strong> Với đơn hàng nhiều kiện hoặc hàng cồng kềnh, Tuấn Toàn điều xe tải nhỏ đến lấy trực tiếp tại nhà hoặc kho của quý khách.</li>
                    </ul>
                `
            },
            {
                title: 'Lưu ý quan trọng khi vận chuyển tủ lạnh, máy giặt và nội thất gỗ',
                driveId: '1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt',
                content: `
                    <p>Các thiết bị điện lạnh và nội thất gỗ có giá trị cao cần được xử lý đúng kỹ thuật khi di dời nhà ở hoặc chung cư:</p>
                    <ul class="list-disc pl-5 space-y-1.5">
                        <li><strong>Tủ lạnh:</strong> Rút điện trước 4 – 6 tiếng, xả sạch nước ngăn đá và để đứng thẳng trong quá trình vận chuyển. Sau khi tới nhà mới nên đợi 2 – 3 tiếng mới cắm điện lại.</li>
                        <li><strong>Máy giặt:</strong> Xả hết nước trong ống thoát, buộc gọn dây điện và bọc màng PE chống trầy xước vỏ máy.</li>
                        <li><strong>Giường, tủ gỗ công nghiệp:</strong> Nên tháo rời bằng máy bắn vít chuyên dụng, đánh dấu vị trí ốc vít để lắp lại chắc chắn như ban đầu.</li>
                    </ul>
                `
            }
        ];

        let cart = [];
        let currentCategory = 'all';

        function formatVND(amount) {
            return amount.toLocaleString('vi-VN') + '₫';
        }

        function getDriveImgUrl(id) {
            return `https://lh3.googleusercontent.com/d/${id}`;
        }

        function getDriveFallbackAttr(id, label) {
            const safeLabel = encodeURIComponent(label);
            return `if(!this.dataset.fb){this.dataset.fb=1;this.src='https://drive.google.com/thumbnail?id=${id}&sz=w800';}else{this.src='https://placehold.co/600x450/0B3578/FFFFFF?text=${safeLabel}';}`;
        }

        /* =========================================================
           2. RENDER LƯỚI SẢN PHẨM / DỊCH VỤ CHUẨN FLATSOME
           ========================================================= */
        function renderServices(list) {
            const grid = document.getElementById('serviceGrid');
            const emptyBox = document.getElementById('emptySearchNotice');

            if (!list.length) {
                grid.innerHTML = '';
                emptyBox.classList.remove('hidden');
                return;
            }

            emptyBox.classList.add('hidden');
            grid.innerHTML = list.map(item => `
                <article class="flatsome-card">
                    <div class="flatsome-img-box cursor-pointer" onclick="openServiceModal('${item.id}')">
                        <span class="flatsome-sale-badge">${item.discount}</span>
                        <img
                            src="${getDriveImgUrl(item.driveId)}"
                            alt="${item.title}"
                            loading="lazy"
                            onerror="${getDriveFallbackAttr(item.driveId, 'VAN+TAI+TUAN+TOAN')}"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3.5 flex flex-col flex-1">
                        <div class="flatsome-product-cat">${item.categoryLabel}</div>
                        <h3 class="flatsome-product-title cursor-pointer hover:text-[#0B3578]" onclick="openServiceModal('${item.id}')">
                            ${item.title}
                        </h3>
                        <div class="flatsome-price-wrap">
                            <span class="flatsome-price-old">${formatVND(item.oldPrice)}</span>
                            <span class="flatsome-price-sale">${formatVND(item.salePrice)}</span>
                        </div>
                        <div class="mt-2.5 pt-2 border-t border-gray-100 flex items-center gap-1.5">
                            <button type="button" onclick="addToCart('${item.id}')" class="flex-1 py-1.5 px-2 rounded bg-[#0B3578] hover:bg-[#072352] text-white text-[11px] sm:text-xs font-semibold transition text-center">
                                <i class="fa-solid fa-cart-plus mr-1"></i>Đặt xe
                            </button>
                            <button type="button" onclick="openServiceModal('${item.id}')" class="py-1.5 px-2.5 rounded border border-gray-300 hover:border-[#0B3578] text-gray-700 hover:text-[#0B3578] text-[11px] sm:text-xs font-medium transition">
                                Chi tiết
                            </button>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        function filterCategory(cat) {
            currentCategory = cat;
            document.querySelectorAll('.cat-pill').forEach(btn => {
                if (btn.dataset.cat === cat) {
                    btn.className = 'cat-pill px-3 py-1.5 rounded-full text-[11.5px] sm:text-xs font-semibold bg-[#0B3578] text-white transition';
                } else {
                    btn.className = 'cat-pill px-3 py-1.5 rounded-full text-[11.5px] sm:text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 transition';
                }
            });

            const filtered = cat === 'all' ? SERVICES : SERVICES.filter(s => s.category === cat);
            renderServices(filtered);
        }

        function resetSearchAndFilter() {
            document.getElementById('headerSearchInput').value = '';
            filterCategory('all');
        }

        /* Tìm kiếm trực tiếp từ thanh tìm kiếm trên Header */
        document.getElementById('headerSearchForm').addEventListener('submit', function (e) {
            e.preventDefault();
            const keyword = document.getElementById('headerSearchInput').value.trim().toLowerCase();
            if (!keyword) {
                filterCategory('all');
                return;
            }
            const results = SERVICES.filter(s =>
                s.title.toLowerCase().includes(keyword) ||
                s.categoryLabel.toLowerCase().includes(keyword) ||
                s.desc.toLowerCase().includes(keyword)
            );
            renderServices(results);
            document.getElementById('dich-vu').scrollIntoView({ behavior: 'smooth' });
        });

        /* =========================================================
           3. SLIDER 2 BANNER TỰ TRƯỢT SANG PHẢI MỖI 3 GIÂY
           ========================================================= */
        let currentSlide = 0;
        const totalSlides = 2;
        let sliderTimer = null;

        function updateSliderPosition() {
            const track = document.getElementById('heroSliderTrack');
            track.style.transform = `translateX(-${currentSlide * 100}%)`;

            const dots = document.querySelectorAll('.slider-dot');
            dots.forEach((dot, idx) => {
                if (idx === currentSlide) {
                    dot.classList.remove('w-2.5', 'bg-white/60');
                    dot.classList.add('w-6', 'bg-[#E65100]');
                } else {
                    dot.classList.remove('w-6', 'bg-[#E65100]');
                    dot.classList.add('w-2.5', 'bg-white/60');
                }
            });
        }

        function nextSlide() {
            currentSlide = (currentSlide + 1) % totalSlides;
            updateSliderPosition();
        }

        function prevSlide() {
            currentSlide = (currentSlide - 1 + totalSlides) % totalSlides;
            updateSliderPosition();
        }

        function goToSlide(index) {
            currentSlide = index;
            updateSliderPosition();
            restartAutoSlide();
        }

        function restartAutoSlide() {
            if (sliderTimer) clearInterval(sliderTimer);
            sliderTimer = setInterval(nextSlide, 3000); // Tự trượt đúng 3 giây
        }

        document.getElementById('nextSlideBtn').addEventListener('click', () => {
            nextSlide();
            restartAutoSlide();
        });

        document.getElementById('prevSlideBtn').addEventListener('click', () => {
            prevSlide();
            restartAutoSlide();
        });

        // Hỗ trợ vuốt cảm ứng trên điện thoại cho banner
        let touchStartX = 0;
        const heroEl = document.getElementById('heroSlider');
        heroEl.addEventListener('touchstart', (e) => {
            touchStartX = e.changedTouches[0].screenX;
        }, { passive: true });
        heroEl.addEventListener('touchend', (e) => {
            const diff = e.changedTouches[0].screenX - touchStartX;
            if (Math.abs(diff) > 40) {
                if (diff < 0) nextSlide();
                else prevSlide();
                restartAutoSlide();
            }
        }, { passive: true });

        /* =========================================================
           4. CHUYỂN TAB BẢNG GIÁ
           ========================================================= */
        function switchPriceTab(tabId) {
            document.querySelectorAll('.price-tab-panel').forEach(p => p.classList.add('hidden'));
            document.getElementById(tabId).classList.remove('hidden');

            document.querySelectorAll('.price-tab-btn').forEach(btn => {
                btn.className = 'price-tab-btn px-3.5 py-2 rounded-md text-xs sm:text-sm font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 transition';
            });
            const activeBtn = document.getElementById('btn-' + tabId);
            if (activeBtn) {
                activeBtn.className = 'price-tab-btn px-3.5 py-2 rounded-md text-xs sm:text-sm font-semibold bg-[#0B3578] text-white transition';
            }
        }

        /* =========================================================
           5. MENU DROPDOWN ĐIỆN THOẠI
           ========================================================= */
        const mobileDropdown = document.getElementById('mobileQuickDropdown');
        const mobileArrow = document.getElementById('mobileQuickArrow');

        function toggleMobileMenu() {
            const isHidden = mobileDropdown.classList.contains('hidden');
            if (isHidden) {
                mobileDropdown.classList.remove('hidden');
                mobileArrow.style.transform = 'rotate(180deg)';
            } else {
                mobileDropdown.classList.add('hidden');
                mobileArrow.style.transform = 'rotate(0deg)';
            }
        }

        function closeMobileMenus() {
            mobileDropdown.classList.add('hidden');
            mobileArrow.style.transform = 'rotate(0deg)';
        }

        function toggleSubmenu(subId, iconId) {
            const sub = document.getElementById(subId);
            const icon = document.getElementById(iconId);
            sub.classList.toggle('open');
            icon.style.transform = sub.classList.contains('open') ? 'rotate(180deg)' : 'rotate(0deg)';
        }

        document.getElementById('mobileMenuBtn').addEventListener('click', toggleMobileMenu);
        document.getElementById('mobileQuickDropdownBtn').addEventListener('click', toggleMobileMenu);

        /* =========================================================
           6. GIỎ DỊCH VỤ (CART DRAWER)
           ========================================================= */
        function addToCart(serviceId) {
            const svc = SERVICES.find(s => s.id === serviceId);
            if (!svc) return;
            const existing = cart.find(c => c.id === serviceId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...svc, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${svc.categoryLabel}" vào giỏ dịch vụ.`);
        }

        function removeFromCart(serviceId) {
            cart = cart.filter(c => c.id !== serviceId);
            updateCartUI();
        }

        function updateCartUI() {
            const count = cart.reduce((sum, item) => sum + item.qty, 0);
            document.getElementById('cartCountBadge').textContent = count;

            const container = document.getElementById('cartItemsContainer');
            const totalEl = document.getElementById('cartTotalPrice');

            if (!cart.length) {
                container.innerHTML = `
                    <div class="text-center py-10 text-gray-500 text-xs sm:text-sm">
                        <i class="fa-solid fa-truck-ramp-box text-3xl text-gray-300 mb-2 block"></i>
                        Chưa có dịch vụ nào trong giỏ.
                    </div>
                `;
                totalEl.textContent = '0₫';
                return;
            }

            let total = 0;
            container.innerHTML = cart.map(item => {
                total += item.salePrice * item.qty;
                return `
                    <div class="flex items-center gap-3 p-2.5 bg-gray-50 rounded-md border border-gray-200">
                        <img src="${getDriveImgUrl(item.driveId)}" alt="${item.title}" class="w-14 h-12 object-cover rounded shrink-0" onerror="this.src='https://placehold.co/80x60/0B3578/FFFFFF?text=TT';">
                        <div class="flex-1 min-w-0">
                            <div class="text-xs font-semibold text-gray-800 leading-snug">${item.title}</div>
                            <div class="text-xs text-[#E65100] font-bold mt-0.5">${formatVND(item.salePrice)} x ${item.qty}</div>
                        </div>
                        <button type="button" onclick="removeFromCart('${item.id}')" class="text-gray-400 hover:text-red-600 p-1" aria-label="Xóa">
                            <i class="fa-solid fa-trash-can text-xs"></i>
                        </button>
                    </div>
                `;
            }).join('');

            totalEl.textContent = formatVND(total);
        }

        function openCartDrawer() {
            document.getElementById('cartDrawerOverlay').classList.remove('hidden');
            document.getElementById('cartDrawer').classList.remove('translate-x-full');
        }

        function closeCartDrawer() {
            document.getElementById('cartDrawerOverlay').classList.add('hidden');
            document.getElementById('cartDrawer').classList.add('translate-x-full');
        }

        document.getElementById('cartOpenBtn').addEventListener('click', openCartDrawer);

        function checkoutCartToQuote() {
            if (!cart.length) {
                showToast('Vui lòng chọn ít nhất 1 dịch vụ trước khi yêu cầu báo giá.');
                return;
            }
            const summary = cart.map(c => `- ${c.title} (x${c.qty})`).join('\n');
            document.getElementById('qNote').value = `Dịch vụ đã chọn từ giỏ:\n${summary}`;
            closeCartDrawer();
            document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã điền danh sách dịch vụ vào form báo giá. Vui lòng nhập SĐT để gửi!');
        }

        /* =========================================================
           7. MODAL CHI TIẾT DỊCH VỤ & BÀI VIẾT + FORM BÁO GIÁ
           ========================================================= */
        function openServiceModal(serviceId) {
            const svc = SERVICES.find(s => s.id === serviceId);
            if (!svc) return;
            document.getElementById('modalTitle').textContent = svc.title;
            document.getElementById('modalBody').innerHTML = `
                <img src="${getDriveImgUrl(svc.driveId)}" alt="${svc.title}" class="w-full aspect-[16/10] object-cover rounded-md border border-gray-200" onerror="${getDriveFallbackAttr(svc.driveId, 'VAN+TAI+TUAN+TOAN')}">
                <div class="flex items-center justify-between bg-gray-50 p-3 rounded-md border border-gray-200">
                    <div>
                        <span class="text-xs text-gray-400 line-through mr-2">${formatVND(svc.oldPrice)}</span>
                        <span class="text-lg font-extrabold text-[#E65100]">${formatVND(svc.salePrice)}</span>
                        <span class="text-xs text-gray-500">${svc.unit}</span>
                    </div>
                    <span class="px-2.5 py-1 rounded-full bg-[#E65100] text-white text-xs font-bold">${svc.discount}</span>
                </div>
                <p class="leading-relaxed text-gray-700">${svc.desc}</p>
                <div class="text-xs text-gray-600 bg-[#F4F7FC] p-3 rounded-md space-y-1">
                    <div><strong>Đơn vị thực hiện:</strong> CÔNG TY TNHH MTV VẬN TẢI THIỆN THIÊN AN (Vận tải Tuấn Toàn)</div>
                    <div><strong>Địa chỉ:</strong> 113 Hoà Phú 10, Hòa Khánh, Đà Nẵng</div>
                    <div><strong>Hotline / Zalo hỗ trợ 24/7:</strong> 0905.805.634</div>
                </div>
                <div class="grid grid-cols-2 gap-2.5 pt-1">
                    <button type="button" onclick="addToCart('${svc.id}'); closeDetailModal();" class="py-2.5 rounded-md bg-[#0B3578] hover:bg-[#072352] text-white text-xs font-bold">
                        <i class="fa-solid fa-cart-plus mr-1"></i>Thêm Vào Giỏ
                    </button>
                    <button type="button" onclick="prefillQuoteService('${svc.categoryLabel}'); closeDetailModal();" class="py-2.5 rounded-md bg-[#E65100] hover:bg-[#C64300] text-white text-xs font-bold">
                        Nhận Báo Giá Ngay
                    </button>
                </div>
            `;
            document.getElementById('detailModal').classList.remove('hidden');
        }

        function openArticleModal(idx) {
            const art = ARTICLES[idx];
            if (!art) return;
            document.getElementById('modalTitle').textContent = art.title;
            document.getElementById('modalBody').innerHTML = `
                <img src="${getDriveImgUrl(art.driveId)}" alt="${art.title}" class="w-full aspect-[16/10] object-cover rounded-md border border-gray-200" onerror="${getDriveFallbackAttr(art.driveId, 'TIN+TUC+TUAN+TOAN')}">
                <div class="space-y-2.5 leading-relaxed">${art.content}</div>
                <div class="pt-2 border-t border-gray-200 flex items-center justify-between">
                    <span class="text-xs font-semibold text-[#0B3578]">Hotline: 0905.805.634</span>
                    <a href="#form-bao-gia" onclick="closeDetailModal()" class="px-4 py-2 rounded bg-[#E65100] text-white text-xs font-bold">Yêu cầu báo giá</a>
                </div>
            `;
            document.getElementById('detailModal').classList.remove('hidden');
        }

        function closeDetailModal() {
            document.getElementById('detailModal').classList.add('hidden');
        }

        function prefillQuoteService(serviceName) {
            const select = document.getElementById('qService');
            for (let i = 0; i < select.options.length; i++) {
                if (select.options[i].value.toLowerCase().includes(serviceName.toLowerCase()) ||
                    serviceName.toLowerCase().includes(select.options[i].value.toLowerCase())) {
                    select.selectedIndex = i;
                    break;
                }
            }
            document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
        }

        document.getElementById('quoteForm').addEventListener('submit', function (e) {
            e.preventDefault();
            const name = document.getElementById('qName').value.trim();
            const phone = document.getElementById('qPhone').value.trim();
            const service = document.getElementById('qService').value;
            const from = document.getElementById('qFrom').value.trim();
            const to = document.getElementById('qTo').value.trim();

            if (!name || !phone) {
                showToast('Vui lòng nhập đầy đủ họ tên và số điện thoại.');
                return;
            }

            document.getElementById('modalTitle').textContent = 'Gửi Yêu Cầu Báo Giá Thành Công';
            document.getElementById('modalBody').innerHTML = `
                <div class="text-center py-2 space-y-2.5">
                    <div class="w-12 h-12 rounded-full bg-green-100 text-green-600 flex items-center justify-center mx-auto text-xl">
                        <i class="fa-solid fa-check"></i>
                    </div>
                    <p class="text-sm font-bold text-[#0B3578]">Cảm ơn anh/chị ${name}!</p>
                    <p class="text-xs text-gray-600 leading-relaxed">
                        Vận tải Tuấn Toàn đã tiếp nhận yêu cầu dịch vụ <strong>${service}</strong>
                        ${from || to ? `(${from || '...'} → ${to || '...'})` : ''}.
                        Nhân viên sẽ liên hệ số <strong>${phone}</strong> trong ít phút tới.
                    </p>
                    <div class="pt-2 flex flex-wrap justify-center gap-2">
                        <a href="tel:0905805634" class="px-4 py-2 rounded bg-[#E65100] text-white text-xs font-bold">Gọi gấp: 0905.805.634</a>
                        <a href="https://zalo.me/0905805634" target="_blank" rel="noopener noreferrer" class="px-4 py-2 rounded bg-[#0068FF] text-white text-xs font-bold">Nhắn Zalo ngay</a>
                    </div>
                </div>
            `;
            document.getElementById('detailModal').classList.remove('hidden');
            this.reset();
        });

        let toastTimer = null;
        function showToast(message) {
            const box = document.getElementById('toastBox');
            box.textContent = message;
            box.classList.remove('hidden');
            if (toastTimer) clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                box.classList.add('hidden');
            }, 3200);
        }

        /* =========================================================
           8. KHỞI CHẠY KHI TẢI TRANG XONG
           ========================================================= */
        window.addEventListener('DOMContentLoaded', function () {
            renderServices(SERVICES);
            updateCartUI();
            updateSliderPosition();
            restartAutoSlide();
        });
    </script>
</body>
</html>
