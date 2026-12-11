<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Nội thất ô tô CarPro - carpro.com | 126 Bắc Sơn, Cẩm Lệ, Đà Nẵng</title>
    <meta name="description" content="Nội thất ô tô CarPro Đà Nẵng - Chuyên màn hình Android, Android Box, âm thanh, camera hành trình, camera 360, bọc ghế da, thảm sàn, độ đèn, dán phim cách nhiệt chính hãng tại 126 Bắc Sơn, Cẩm Lệ, Đà Nẵng. Hotline: 0772.405.076.">

    <!-- Favicon & Open Graph Thumbnail (Logo CarPro khi chia sẻ link trang web) -->
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1rKvz8Jwdc9GtAC_TF8PQ7H0m1XPrBSpf=w256">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://carpro.com/">
    <meta property="og:site_name" content="Nội thất ô tô CarPro">
    <meta property="og:title" content="Nội thất ô tô CarPro - Chuyên Đồ Chơi & Nâng Cấp Xe Hơi Đà Nẵng">
    <meta property="og:description" content="Địa chỉ: 126 Bắc Sơn, Cẩm Lệ, Đà Nẵng | Hotline: 0772.405.076 | Màn hình Android, Camera 360, Độ loa, Bọc ghế da Nappa, Độ đèn Bi Laser, Phim cách nhiệt 3M.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1rKvz8Jwdc9GtAC_TF8PQ7H0m1XPrBSpf=w1200">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="630">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Nội thất ô tô CarPro - carpro.com">
    <meta name="twitter:description" content="Nội thất ô tô CarPro Đà Nẵng - 126 Bắc Sơn, Cẩm Lệ, Đà Nẵng - Hotline 0772.405.076">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1rKvz8Jwdc9GtAC_TF8PQ7H0m1XPrBSpf=w1200">

    <!-- Google Fonts: Inter chuẩn giao diện hiện đại & Flatsome -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        carpro: {
                            red: '#C8102E',
                            redDark: '#9E0B22',
                            dark: '#141416',
                            charcoal: '#222226',
                            gray: '#F5F6F8',
                            border: '#E5E7EB'
                        }
                    }
                }
            }
        };
    </script>

    <style>
        /* Thiết lập cơ bản chống tràn viền và đồng bộ Flatsome */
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
            background-color: #FFFFFF;
            color: #222222;
            scroll-behavior: smooth;
            -webkit-font-smoothing: antialiased;
        }

        /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình */
        .carpro-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }

        @media (min-width: 1024px) {
            .carpro-container {
                width: 98%;
                max-width: 98vw;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* Danh mục trên máy tính: gọn, chữ nhỏ, tuyệt đối không xuống dòng trong tên danh mục */
        .desktop-nav-list {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            align-items: center;
            gap: 2px 6px;
            list-style: none;
            margin: 0;
            padding: 0;
        }

        .desktop-nav-item {
            position: relative;
            flex-shrink: 0;
        }

        .desktop-nav-link {
            display: inline-flex;
            align-items: center;
            gap: 4px;
            white-space: nowrap;
            font-size: 11.5px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.01em;
            color: #FFFFFF;
            padding: 10px 7px;
            text-decoration: none;
            transition: color 0.2s ease, background-color 0.2s ease;
        }

        @media (min-width: 1280px) {
            .desktop-nav-link {
                font-size: 12px;
                padding: 11px 9px;
            }
        }

        @media (min-width: 1440px) {
            .desktop-nav-link {
                font-size: 12.5px;
                padding: 12px 11px;
            }
        }

        .desktop-nav-link:hover {
            color: #FFD2D9;
            background-color: rgba(255, 255, 255, 0.08);
        }

        /* Dropdown Flatsome sạch đẹp */
        .nav-dropdown {
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 240px;
            background: #FFFFFF;
            border: 1px solid #E5E7EB;
            border-top: 2px solid #C8102E;
            border-radius: 0 0 8px 8px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.12);
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
            z-index: 60;
            padding: 6px 0;
        }

        .desktop-nav-item:hover > .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        .nav-dropdown a {
            display: block;
            padding: 8px 14px;
            font-size: 13px;
            color: #333333;
            text-decoration: none;
            white-space: nowrap;
            transition: background-color 0.15s ease, color 0.15s ease;
        }

        .nav-dropdown a:hover {
            background-color: #FEF2F2;
            color: #C8102E;
        }

        /* Banner Slider chuẩn tỉ lệ: Mobile 300x250 | Desktop 1920x1000 */
        .banner-viewport {
            position: relative;
            width: 100%;
            max-width: 100%;
            overflow: hidden;
            border-radius: 10px;
            background-color: #141416;
            /* Mobile: 300 x 250 px ratio */
            aspect-ratio: 300 / 250;
        }

        @media (min-width: 768px) {
            .banner-viewport {
                /* Desktop: 1920 x 1000 px ratio */
                aspect-ratio: 1920 / 1000;
            }
        }

        .banner-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
        }

        .banner-slide {
            position: relative;
            min-width: 100%;
            width: 100%;
            height: 100%;
            flex-shrink: 0;
            overflow: hidden;
        }

        /* Card sản phẩm chuẩn Flatsome */
        .flatsome-card {
            background: #FFFFFF;
            border: 1px solid #ECECEC;
            border-radius: 8px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: box-shadow 0.25s ease, transform 0.25s ease, border-color 0.25s ease;
            height: 100%;
        }

        .flatsome-card:hover {
            box-shadow: 0 8px 22px rgba(0, 0, 0, 0.08);
            border-color: #D1D5DB;
            transform: translateY(-2px);
        }

        /* % giảm giá chuẩn Flatsome ở góc trái bên trên */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            width: 38px;
            height: 38px;
            border-radius: 9999px;
            background-color: #C8102E;
            color: #FFFFFF;
            font-size: 11px;
            font-weight: 700;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(200, 16, 46, 0.35);
            line-height: 1;
        }

        /* Tiêu đề section Flatsome đơn giản dễ dựng UX Builder */
        .flatsome-section-header {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
            border-bottom: 2px solid #E5E7EB;
            margin-bottom: 16px;
            padding-bottom: 8px;
            position: relative;
        }

        .flatsome-section-title {
            font-size: 16px;
            font-weight: 700;
            text-transform: uppercase;
            color: #141416;
            position: relative;
            margin: 0;
            padding-bottom: 8px;
            margin-bottom: -10px;
            border-bottom: 2px solid #C8102E;
        }

        @media (min-width: 768px) {
            .flatsome-section-title {
                font-size: 18px;
            }
        }

        /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, hiển thị đầy đủ không cắt mất chữ */
        .flatsome-product-title {
            font-size: 12.5px;
            line-height: 1.4;
            font-weight: 500;
            color: #222222;
            word-break: break-word;
            overflow-wrap: anywhere;
            margin-bottom: 6px;
        }

        @media (min-width: 640px) {
            .flatsome-product-title {
                font-size: 13.5px;
            }
        }

        .flatsome-card:hover .flatsome-product-title {
            color: #C8102E;
        }

        /* Nút liên hệ nổi Zalo, Facebook, Hotline */
        @keyframes pulse-ring {
            0% {
                transform: scale(0.95);
                box-shadow: 0 0 0 0 rgba(200, 16, 46, 0.55);
            }
            70% {
                transform: scale(1);
                box-shadow: 0 0 0 10px rgba(200, 16, 46, 0);
            }
            100% {
                transform: scale(0.95);
                box-shadow: 0 0 0 0 rgba(200, 16, 46, 0);
            }
        }

        @keyframes pulse-zalo {
            0% {
                transform: scale(0.95);
                box-shadow: 0 0 0 0 rgba(0, 104, 255, 0.5);
            }
            70% {
                transform: scale(1);
                box-shadow: 0 0 0 10px rgba(0, 104, 255, 0);
            }
            100% {
                transform: scale(0.95);
                box-shadow: 0 0 0 0 rgba(0, 104, 255, 0);
            }
        }

        .float-hotline-btn {
            animation: pulse-ring 2s infinite;
        }

        .float-zalo-btn {
            animation: pulse-zalo 2.2s infinite;
        }

        /* Ẩn thanh cuộn phụ nhưng vẫn cuộn mượt */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-white text-gray-800">

    <!-- ==================== HEADER (HÀNG TRÊN: LOGO + TÌM KIẾM + GIỎ HÀNG | HÀNG DƯỚI: DANH MỤC) ==================== -->
    <header class="sticky top-0 z-40 bg-white shadow-sm w-full">
        <!-- Hàng 1: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (Không có nút gọi ngay để tránh tràn viền) -->
        <div class="border-b border-gray-100 bg-white">
            <div class="carpro-container py-2 sm:py-2.5 flex items-center justify-between gap-2 sm:gap-4">
                <!-- Nút Menu Mobile + Logo -->
                <div class="flex items-center gap-2 shrink-0">
                    <button type="button" onclick="toggleMobileMenu(true)" aria-label="Mở danh mục" class="lg:hidden w-9 h-9 flex items-center justify-center rounded-lg border border-gray-200 text-gray-700 hover:bg-gray-50 active:scale-95 transition">
                        <i class="fa-solid fa-bars text-base"></i>
                    </button>
                    <a href="#trang-chu" class="flex items-center gap-2 shrink-0" title="Nội thất ô tô CarPro - carpro.com">
                        <img
                            src="https://lh3.googleusercontent.com/d/1rKvz8Jwdc9GtAC_TF8PQ7H0m1XPrBSpf=w400"
                            alt="Logo Nội thất ô tô CarPro"
                            class="h-8 sm:h-10 w-auto max-w-[115px] sm:max-w-[140px] object-contain rounded"
                            onerror="handleDriveImageError(this, '1rKvz8Jwdc9GtAC_TF8PQ7H0m1XPrBSpf', 'CARPRO')"
                        >
                    </a>
                </div>

                <!-- Thanh tìm kiếm sản phẩm ở giữa -->
                <div class="flex-1 max-w-xl relative">
                    <form id="searchForm" onsubmit="handleSearchSubmit(event)" class="flex items-center w-full">
                        <input
                            type="text"
                            id="searchInput"
                            oninput="handleLiveSearch(this.value)"
                            placeholder="Tìm màn hình, camera, loa, thảm sàn..."
                            class="w-full h-9 sm:h-10 pl-3 pr-10 text-xs sm:text-sm bg-gray-50 border border-gray-300 rounded-lg focus:outline-none focus:border-carpro-red focus:bg-white transition"
                            autocomplete="off"
                        >
                        <button type="submit" aria-label="Tìm kiếm" class="absolute right-0 top-0 h-9 sm:h-10 w-9 sm:w-10 flex items-center justify-center bg-carpro-red text-white rounded-r-lg hover:bg-carpro-redDark transition">
                            <i class="fa-solid fa-magnifying-glass text-xs sm:text-sm"></i>
                        </button>
                    </form>
                    <!-- Gợi ý tìm kiếm nhanh -->
                    <div id="searchDropdown" class="hidden absolute left-0 right-0 top-full mt-1 bg-white border border-gray-200 rounded-lg shadow-xl max-h-80 overflow-y-auto z-50"></div>
                </div>

                <!-- Giỏ hàng bên phải -->
                <div class="flex items-center shrink-0">
                    <button type="button" onclick="toggleCartDrawer(true)" class="relative flex items-center gap-1.5 sm:gap-2 px-2.5 sm:px-3.5 h-9 sm:h-10 rounded-lg border border-gray-200 bg-gray-50 hover:border-carpro-red hover:text-carpro-red transition">
                        <i class="fa-solid fa-cart-shopping text-sm sm:text-base text-carpro-red"></i>
                        <span class="hidden sm:inline text-xs font-semibold text-gray-700">Giỏ hàng</span>
                        <span id="cartCountBadge" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1 text-[11px] font-bold text-white bg-carpro-red rounded-full">0</span>
                    </button>
                </div>
            </div>
        </div>

        <!-- Hàng 2: Thanh Danh Mục Trang Web (Desktop: chữ nhỏ gọn, nằm liền trên 1 hàng, không xuống dòng tên danh mục) -->
        <nav class="hidden lg:block bg-carpro-dark border-b-2 border-carpro-red w-full">
            <div class="carpro-container">
                <ul class="desktop-nav-list">
                    <li class="desktop-nav-item">
                        <a href="#trang-chu" class="desktop-nav-link">TRANG CHỦ</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#gioi-thieu" class="desktop-nav-link">GIỚI THIỆU</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#san-pham-man-hinh" class="desktop-nav-link">
                            SẢN PHẨM <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown">
                            <a href="#san-pham-man-hinh">Màn hình &amp; Âm thanh</a>
                            <a href="#san-pham-camera">Camera &amp; Thiết bị an toàn</a>
                            <a href="#san-pham-noi-that">Nội thất &amp; Tiện nghi trong xe</a>
                            <a href="#san-pham-do-den">Độ đèn &amp; Ngoại thất</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#san-pham-man-hinh" class="desktop-nav-link">
                            Màn hình &amp; Âm thanh <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown">
                            <a href="#san-pham-man-hinh" onclick="filterCategory('man-hinh-am-thanh', 'man-hinh-android')">Màn hình Android ô tô</a>
                            <a href="#san-pham-man-hinh" onclick="filterCategory('man-hinh-am-thanh', 'android-box')">Android Box ô tô</a>
                            <a href="#san-pham-man-hinh" onclick="filterCategory('man-hinh-am-thanh', 'do-loa-am-thanh')">Độ loa &amp; Âm thanh</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#san-pham-camera" class="desktop-nav-link">
                            Camera &amp; Thiết bị an toàn <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown">
                            <a href="#san-pham-camera" onclick="filterCategory('camera-an-toan', 'camera-hanh-trinh')">Camera hành trình</a>
                            <a href="#san-pham-camera" onclick="filterCategory('camera-an-toan', 'camera-360')">Camera 360 độ ô tô</a>
                            <a href="#san-pham-camera" onclick="filterCategory('camera-an-toan', 'cam-bien-ap-suat-lop')">Cảm biến áp suất lốp (TPMS)</a>
                            <a href="#san-pham-camera" onclick="filterCategory('camera-an-toan', 'cam-bien-va-cham')">Cảm biến va chạm / Điểm mù</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#san-pham-noi-that" class="desktop-nav-link">
                            Nội thất &amp; Tiện nghi trong xe <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown">
                            <a href="#san-pham-noi-that" onclick="filterCategory('noi-that-tien-nghi', 'boc-ghe-da')">Bọc ghế da ô tô</a>
                            <a href="#san-pham-noi-that" onclick="filterCategory('noi-that-tien-nghi', 'tham-lot-san')">Thảm lót sàn</a>
                            <a href="#san-pham-noi-that" onclick="filterCategory('noi-that-tien-nghi', 'do-tran-sao')">Độ trần sao / Bọc trần da lộn</a>
                            <a href="#san-pham-noi-that" onclick="filterCategory('noi-that-tien-nghi', 'cua-hit-cop-dien')">Cửa hít / Cốp điện tự động</a>
                            <a href="#san-pham-noi-that" onclick="filterCategory('noi-that-tien-nghi', 'smartkey')">Đề nổ từ xa Smartkey</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#san-pham-do-den" class="desktop-nav-link">
                            Độ đèn &amp; Ngoại thất <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown">
                            <a href="#san-pham-do-den" onclick="filterCategory('do-den-ngoai-that', 'do-den-tang-sang')">Độ đèn tăng sáng</a>
                            <a href="#san-pham-do-den" onclick="filterCategory('do-den-ngoai-that', 'den-led-noi-that')">Đèn LED nội thất (Ambient Light)</a>
                            <a href="#san-pham-do-den" onclick="filterCategory('do-den-ngoai-that', 'phim-cach-nhiet')">Dán phim cách nhiệt</a>
                            <a href="#san-pham-do-den" onclick="filterCategory('do-den-ngoai-that', 'phu-kien-trang-tri')">Phụ kiện trang trí</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#dich-vu" class="desktop-nav-link">Dịch vụ lắp đặt &amp; Độ xe</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#tin-tuc" class="desktop-nav-link">Tin tức</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#lien-he" class="desktop-nav-link">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục cuộn ngang gọn đẹp trên điện thoại -->
        <div class="lg:hidden bg-carpro-dark border-b-2 border-carpro-red">
            <div class="flex items-center overflow-x-auto no-scrollbar px-2 py-1.5 gap-1.5">
                <a href="#trang-chu" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-white bg-white/10 px-2.5 py-1.5 rounded">Trang chủ</a>
                <a href="#san-pham-man-hinh" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-white/90 hover:text-white px-2.5 py-1.5 rounded">Màn hình &amp; Âm thanh</a>
                <a href="#san-pham-camera" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-white/90 hover:text-white px-2.5 py-1.5 rounded">Camera &amp; An toàn</a>
                <a href="#san-pham-noi-that" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-white/90 hover:text-white px-2.5 py-1.5 rounded">Nội thất &amp; Tiện nghi</a>
                <a href="#san-pham-do-den" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-white/90 hover:text-white px-2.5 py-1.5 rounded">Độ đèn &amp; Ngoại thất</a>
                <a href="#dich-vu" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-white/90 hover:text-white px-2.5 py-1.5 rounded">Dịch vụ</a>
                <a href="#tin-tuc" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-white/90 hover:text-white px-2.5 py-1.5 rounded">Tin tức</a>
                <a href="#lien-he" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-white/90 hover:text-white px-2.5 py-1.5 rounded">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ==================== MENU MOBILE DRAWER ==================== -->
    <div id="mobileMenuOverlay" onclick="toggleMobileMenu(false)" class="fixed inset-0 bg-black/50 z-50 hidden transition-opacity"></div>
    <aside id="mobileMenuDrawer" class="fixed top-0 left-0 bottom-0 w-[85%] max-w-[320px] bg-white z-50 transform -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3 bg-carpro-dark text-white border-b-2 border-carpro-red">
            <div class="flex items-center gap-2">
                <img src="https://lh3.googleusercontent.com/d/1rKvz8Jwdc9GtAC_TF8PQ7H0m1XPrBSpf=w300" alt="CarPro" class="h-7 w-auto object-contain rounded" onerror="handleDriveImageError(this, '1rKvz8Jwdc9GtAC_TF8PQ7H0m1XPrBSpf', 'CARPRO')">
                <span class="text-xs font-bold tracking-wide">DANH MỤC CARPRO</span>
            </div>
            <button type="button" onclick="toggleMobileMenu(false)" aria-label="Đóng menu" class="w-8 h-8 flex items-center justify-center rounded bg-white/10 text-white">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto p-3 divide-y divide-gray-100 text-sm">
            <a href="#trang-chu" onclick="toggleMobileMenu(false)" class="block py-2.5 font-semibold text-gray-800 hover:text-carpro-red">TRANG CHỦ</a>
            <a href="#gioi-thieu" onclick="toggleMobileMenu(false)" class="block py-2.5 font-semibold text-gray-800 hover:text-carpro-red">GIỚI THIỆU</a>

            <div class="py-2">
                <button type="button" onclick="toggleSubMenu('sub1')" class="w-full flex items-center justify-between py-1 font-semibold text-gray-800">
                    <span>Màn hình &amp; Âm thanh</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400"></i>
                </button>
                <div id="sub1" class="hidden pl-3 pt-1.5 space-y-1.5 text-xs text-gray-600">
                    <a href="#san-pham-man-hinh" onclick="filterCategory('man-hinh-am-thanh', 'man-hinh-android'); toggleMobileMenu(false)" class="block py-1">• Màn hình Android ô tô (Zestech, OledPro, Gotech, Teyes)</a>
                    <a href="#san-pham-man-hinh" onclick="filterCategory('man-hinh-am-thanh', 'android-box'); toggleMobileMenu(false)" class="block py-1">• Android Box ô tô</a>
                    <a href="#san-pham-man-hinh" onclick="filterCategory('man-hinh-am-thanh', 'do-loa-am-thanh'); toggleMobileMenu(false)" class="block py-1">• Độ loa &amp; Âm thanh</a>
                </div>
            </div>

            <div class="py-2">
                <button type="button" onclick="toggleSubMenu('sub2')" class="w-full flex items-center justify-between py-1 font-semibold text-gray-800">
                    <span>Camera &amp; Thiết bị an toàn</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400"></i>
                </button>
                <div id="sub2" class="hidden pl-3 pt-1.5 space-y-1.5 text-xs text-gray-600">
                    <a href="#san-pham-camera" onclick="filterCategory('camera-an-toan', 'camera-hanh-trinh'); toggleMobileMenu(false)" class="block py-1">• Camera hành trình (Vietmap, 70mai)</a>
                    <a href="#san-pham-camera" onclick="filterCategory('camera-an-toan', 'camera-360'); toggleMobileMenu(false)" class="block py-1">• Camera 360 độ ô tô</a>
                    <a href="#san-pham-camera" onclick="filterCategory('camera-an-toan', 'cam-bien-ap-suat-lop'); toggleMobileMenu(false)" class="block py-1">• Cảm biến áp suất lốp (TPMS)</a>
                    <a href="#san-pham-camera" onclick="filterCategory('camera-an-toan', 'cam-bien-va-cham'); toggleMobileMenu(false)" class="block py-1">• Cảm biến va chạm / Cảnh báo điểm mù</a>
                </div>
            </div>

            <div class="py-2">
                <button type="button" onclick="toggleSubMenu('sub3')" class="w-full flex items-center justify-between py-1 font-semibold text-gray-800">
                    <span>Nội thất &amp; Tiện nghi trong xe</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400"></i>
                </button>
                <div id="sub3" class="hidden pl-3 pt-1.5 space-y-1.5 text-xs text-gray-600">
                    <a href="#san-pham-noi-that" onclick="filterCategory('noi-that-tien-nghi', 'boc-ghe-da'); toggleMobileMenu(false)" class="block py-1">• Bọc ghế da ô tô (Da Nappa, da công nghiệp)</a>
                    <a href="#san-pham-noi-that" onclick="filterCategory('noi-that-tien-nghi', 'tham-lot-san'); toggleMobileMenu(false)" class="block py-1">• Thảm lót sàn (Kata, Kardo)</a>
                    <a href="#san-pham-noi-that" onclick="filterCategory('noi-that-tien-nghi', 'do-tran-sao'); toggleMobileMenu(false)" class="block py-1">• Độ trần sao / Bọc trần da lộn</a>
                    <a href="#san-pham-noi-that" onclick="filterCategory('noi-that-tien-nghi', 'cua-hit-cop-dien'); toggleMobileMenu(false)" class="block py-1">• Cửa hít tự động / Cốp điện tự động</a>
                    <a href="#san-pham-noi-that" onclick="filterCategory('noi-that-tien-nghi', 'smartkey'); toggleMobileMenu(false)" class="block py-1">• Đề nổ từ xa Smartkey</a>
                </div>
            </div>

            <div class="py-2">
                <button type="button" onclick="toggleSubMenu('sub4')" class="w-full flex items-center justify-between py-1 font-semibold text-gray-800">
                    <span>Độ đèn &amp; Ngoại thất</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400"></i>
                </button>
                <div id="sub4" class="hidden pl-3 pt-1.5 space-y-1.5 text-xs text-gray-600">
                    <a href="#san-pham-do-den" onclick="filterCategory('do-den-ngoai-that', 'do-den-tang-sang'); toggleMobileMenu(false)" class="block py-1">• Độ đèn tăng sáng (Bi Laser, Bi LED)</a>
                    <a href="#san-pham-do-den" onclick="filterCategory('do-den-ngoai-that', 'den-led-noi-that'); toggleMobileMenu(false)" class="block py-1">• Đèn LED nội thất (Ambient Light)</a>
                    <a href="#san-pham-do-den" onclick="filterCategory('do-den-ngoai-that', 'phim-cach-nhiet'); toggleMobileMenu(false)" class="block py-1">• Dán phim cách nhiệt (3M, Llumar...)</a>
                    <a href="#san-pham-do-den" onclick="filterCategory('do-den-ngoai-that', 'phu-kien-trang-tri'); toggleMobileMenu(false)" class="block py-1">• Phụ kiện trang trí</a>
                </div>
            </div>

            <a href="#dich-vu" onclick="toggleMobileMenu(false)" class="block py-2.5 font-semibold text-gray-800 hover:text-carpro-red">Dịch vụ lắp đặt &amp; Độ xe</a>
            <a href="#tin-tuc" onclick="toggleMobileMenu(false)" class="block py-2.5 font-semibold text-gray-800 hover:text-carpro-red">Tin tức</a>
            <a href="#lien-he" onclick="toggleMobileMenu(false)" class="block py-2.5 font-semibold text-gray-800 hover:text-carpro-red">Liên hệ</a>
        </div>
        <div class="p-3 bg-gray-50 border-t border-gray-200 text-xs text-gray-600 space-y-1">
            <p class="font-semibold text-gray-800">Nội thất ô tô CarPro - Đà Nẵng</p>
            <p><i class="fa-solid fa-location-dot text-carpro-red mr-1"></i> 126 Bắc Sơn, Cẩm Lệ, Đà Nẵng</p>
            <p><i class="fa-solid fa-phone text-carpro-red mr-1"></i> 0772.405.076</p>
        </div>
    </aside>

    <!-- ==================== MAIN CONTENT ==================== -->
    <main id="trang-chu" class="w-full">

        <!-- SECTION 1: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY | DESKTOP 1920x1000 | MOBILE 300x250 | CHỮ CÁCH XA VIỀN) -->
        <section class="pt-3 sm:pt-4 pb-5">
            <div class="carpro-container">
                <div class="banner-viewport shadow-md group" id="heroBanner">
                    <div class="banner-track" id="bannerTrack">
                        <!-- Banner 1 -->
                        <div class="banner-slide">
                            <img
                                src="https://lh3.googleusercontent.com/d/1GE3sHWiT5SHaEmsBJNQhCPsD3HMvmDdz=w1920"
                                alt="Nội thất ô tô CarPro Đà Nẵng - Nâng cấp toàn diện xế yêu"
                                class="w-full h-full object-cover object-center"
                                onerror="handleDriveImageError(this, '1GE3sHWiT5SHaEmsBJNQhCPsD3HMvmDdz', 'NOI THAT O TO CARPRO')"
                            >
                            <!-- Lớp phủ tối tạo độ tương phản rõ chữ -->
                            <div class="absolute inset-0 bg-gradient-to-r from-black/85 via-black/65 to-black/35"></div>
                            <!-- Nội dung cách xa viền ảnh banner, vừa vặn cả 300x250 lẫn 1920x1000 -->
                            <div class="absolute inset-0 flex items-center">
                                <div class="w-full px-8 py-6 sm:px-14 md:px-20 lg:px-28 max-w-4xl">
                                    <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-red-400 mb-1.5 sm:mb-3">
                                        NỘI THẤT Ô TÔ CARPRO • ĐÀ NẴNG
                                    </p>
                                    <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-tight mb-2 sm:mb-4">
                                        NÂNG CẤP NỘI THẤT &amp; CÔNG NGHỆ Ô TÔ CHÍNH HÃNG
                                    </h1>
                                    <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-gray-200 leading-relaxed mb-3 sm:mb-6 max-w-2xl">
                                        Màn hình Android, Camera 360, Độ loa, Bọc ghế da Nappa, Bi Laser &amp; Phim cách nhiệt 3M. Lắp đặt chuẩn zin tại 126 Bắc Sơn, Cẩm Lệ.
                                    </p>
                                    <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                                        <a href="#san-pham-man-hinh" class="inline-flex items-center gap-1.5 bg-carpro-red hover:bg-carpro-redDark text-white text-[11px] sm:text-sm md:text-base font-semibold px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg transition shadow">
                                            Xem sản phẩm <i class="fa-solid fa-arrow-right text-[10px] sm:text-xs"></i>
                                        </a>
                                        <a href="#bao-gia" class="inline-flex items-center gap-1.5 bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-sm md:text-base font-semibold px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg transition">
                                            Nhận báo giá
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Banner 2 -->
                        <div class="banner-slide">
                            <img
                                src="https://lh3.googleusercontent.com/d/1ZYwDr2HXEVhVoikfJvc9n_Zjim-Y1fve=w1920"
                                alt="Xưởng độ xe chuyên nghiệp Nội thất ô tô CarPro Đà Nẵng"
                                class="w-full h-full object-cover object-center"
                                onerror="handleDriveImageError(this, '1ZYwDr2HXEVhVoikfJvc9n_Zjim-Y1fve', 'CARPRO AUTO DA NANG')"
                            >
                            <div class="absolute inset-0 bg-gradient-to-r from-black/85 via-black/65 to-black/35"></div>
                            <div class="absolute inset-0 flex items-center">
                                <div class="w-full px-8 py-6 sm:px-14 md:px-20 lg:px-28 max-w-4xl">
                                    <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-red-400 mb-1.5 sm:mb-3">
                                        CARPRO.COM • HOTLINE 0772.405.076
                                    </p>
                                    <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-tight mb-2 sm:mb-4">
                                        ĐỘ ĐÈN TĂNG SÁNG – CÁCH ÂM &amp; TIỆN NGHI CAO CẤP
                                    </h2>
                                    <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-gray-200 leading-relaxed mb-3 sm:mb-6 max-w-2xl">
                                        Kỹ thuật viên tay nghề cao, thiết bị căn chỉnh hiện đại, bảo hành điện tử chính hãng. Tư vấn giải pháp tối ưu cho mọi dòng xe.
                                    </p>
                                    <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                                        <a href="#dich-vu" class="inline-flex items-center gap-1.5 bg-carpro-red hover:bg-carpro-redDark text-white text-[11px] sm:text-sm md:text-base font-semibold px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg transition shadow">
                                            Dịch vụ độ xe <i class="fa-solid fa-arrow-right text-[10px] sm:text-xs"></i>
                                        </a>
                                        <a href="#lien-he" class="inline-flex items-center gap-1.5 bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-sm md:text-base font-semibold px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg transition">
                                            Địa chỉ cửa hàng
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Nút điều hướng slide -->
                    <button type="button" onclick="prevSlide()" aria-label="Banner trước" class="absolute left-2 sm:left-4 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/45 hover:bg-carpro-red text-white flex items-center justify-center transition z-10">
                        <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
                    </button>
                    <button type="button" onclick="nextSlide()" aria-label="Banner tiếp theo" class="absolute right-2 sm:right-4 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/45 hover:bg-carpro-red text-white flex items-center justify-center transition z-10">
                        <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
                    </button>

                    <!-- Chấm phân trang -->
                    <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 flex items-center gap-2 z-10">
                        <button type="button" onclick="goToSlide(0)" id="dot-0" aria-label="Slide 1" class="w-6 h-2 rounded-full bg-carpro-red transition-all"></button>
                        <button type="button" onclick="goToSlide(1)" id="dot-1" aria-label="Slide 2" class="w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 2: GIỚI THIỆU NỘI THẤT Ô TÔ CARPRO -->
        <section id="gioi-thieu" class="py-6 sm:py-8 bg-carpro-gray">
            <div class="carpro-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Giới thiệu Nội thất ô tô CarPro</h2>
                    <a href="#bao-gia" class="text-xs sm:text-sm font-medium text-carpro-red hover:underline">Đặt lịch tư vấn &rsaquo;</a>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center bg-white p-4 sm:p-6 rounded-xl border border-gray-200">
                    <div class="lg:col-span-6 space-y-3 text-sm text-gray-700 leading-relaxed">
                        <h3 class="text-base sm:text-xl font-bold text-gray-900">
                            Trung tâm chăm sóc, nâng cấp &amp; độ xe chuyên nghiệp tại Đà Nẵng
                        </h3>
                        <p>
                            <strong>Nội thất ô tô CarPro (carpro.com)</strong> tọa lạc tại <strong>126 Bắc Sơn, Cẩm Lệ, Đà Nẵng</strong>, là địa chỉ uy tín hàng đầu chuyên cung cấp và lắp đặt phụ kiện, đồ chơi ô tô chính hãng từ các thương hiệu lớn như Zestech, OledPro, Gotech, Teyes, TexPad, Vietmap, 70mai, Audison, Rainbow, X-Light, 3M, Kata...
                        </p>
                        <p>
                            Với không gian xưởng rộng rãi, quy trình thi công cắm giắc zin 100% an toàn hệ thống điện cùng đội ngũ kỹ thuật viên giàu kinh nghiệm, CarPro mang đến trải nghiệm lái xe tiện nghi, sang trọng và an toàn tuyệt đối trên mọi hành trình.
                        </p>
                        <div class="grid grid-cols-2 gap-3 pt-2">
                            <div class="p-3 rounded-lg bg-gray-50 border border-gray-200">
                                <p class="text-xs font-bold text-carpro-red">100% CHÍNH HÃNG</p>
                                <p class="text-xs text-gray-600 mt-0.5">Bảo hành điện tử minh bạch</p>
                            </div>
                            <div class="p-3 rounded-lg bg-gray-50 border border-gray-200">
                                <p class="text-xs font-bold text-carpro-red">THI CÔNG CHUẨN ZIN</p>
                                <p class="text-xs text-gray-600 mt-0.5">Không cắt trích dây điện xe</p>
                            </div>
                        </div>
                    </div>
                    <div class="lg:col-span-6 grid grid-cols-2 gap-3">
                        <div class="rounded-lg overflow-hidden border border-gray-200 aspect-[4/3] bg-gray-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1GE3sHWiT5SHaEmsBJNQhCPsD3HMvmDdz=w800"
                                alt="Cửa hàng Nội thất ô tô CarPro 126 Bắc Sơn Đà Nẵng"
                                class="w-full h-full object-cover hover:scale-105 transition duration-500 cursor-pointer"
                                onclick="openLightbox('1GE3sHWiT5SHaEmsBJNQhCPsD3HMvmDdz', 'Cửa hàng Nội thất ô tô CarPro - 126 Bắc Sơn, Cẩm Lệ, Đà Nẵng')"
                                onerror="handleDriveImageError(this, '1GE3sHWiT5SHaEmsBJNQhCPsD3HMvmDdz', 'Cua Hang CarPro 1')"
                            >
                        </div>
                        <div class="rounded-lg overflow-hidden border border-gray-200 aspect-[4/3] bg-gray-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1ZYwDr2HXEVhVoikfJvc9n_Zjim-Y1fve=w800"
                                alt="Không gian lắp đặt Nội thất ô tô CarPro Đà Nẵng"
                                class="w-full h-full object-cover hover:scale-105 transition duration-500 cursor-pointer"
                                onclick="openLightbox('1ZYwDr2HXEVhVoikfJvc9n_Zjim-Y1fve', 'Khu vực thi công tại Nội thất ô tô CarPro Đà Nẵng')"
                                onerror="handleDriveImageError(this, '1ZYwDr2HXEVhVoikfJvc9n_Zjim-Y1fve', 'Cua Hang CarPro 2')"
                            >
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 3: MÀN HÌNH & ÂM THANH -->
        <section id="san-pham-man-hinh" class="py-6 sm:py-8">
            <div class="carpro-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Màn hình &amp; Âm thanh</h2>
                    <div class="flex flex-wrap items-center gap-1.5" id="tabs-man-hinh-am-thanh">
                        <button type="button" onclick="filterCategory('man-hinh-am-thanh', 'all')" data-sub="all" class="sub-tab px-2.5 py-1 text-xs font-medium rounded border border-carpro-red bg-carpro-red text-white transition">Tất cả</button>
                        <button type="button" onclick="filterCategory('man-hinh-am-thanh', 'man-hinh-android')" data-sub="man-hinh-android" class="sub-tab px-2.5 py-1 text-xs font-medium rounded border border-gray-200 bg-white text-gray-700 hover:border-carpro-red transition">Màn hình Android</button>
                        <button type="button" onclick="filterCategory('man-hinh-am-thanh', 'android-box')" data-sub="android-box" class="sub-tab px-2.5 py-1 text-xs font-medium rounded border border-gray-200 bg-white text-gray-700 hover:border-carpro-red transition">Android Box</button>
                        <button type="button" onclick="filterCategory('man-hinh-am-thanh', 'do-loa-am-thanh')" data-sub="do-loa-am-thanh" class="sub-tab px-2.5 py-1 text-xs font-medium rounded border border-gray-200 bg-white text-gray-700 hover:border-carpro-red transition">Độ loa &amp; Âm thanh</button>
                    </div>
                </div>
                <div id="grid-man-hinh-am-thanh" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- SECTION 4: CAMERA & THIẾT BỊ AN TOÀN -->
        <section id="san-pham-camera" class="py-6 sm:py-8 bg-carpro-gray">
            <div class="carpro-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Camera &amp; Thiết bị an toàn</h2>
                    <div class="flex flex-wrap items-center gap-1.5" id="tabs-camera-an-toan">
                        <button type="button" onclick="filterCategory('camera-an-toan', 'all')" data-sub="all" class="sub-tab px-2.5 py-1 text-xs font-medium rounded border border-carpro-red bg-carpro-red text-white transition">Tất cả</button>
                        <button type="button" onclick="filterCategory('camera-an-toan', 'camera-hanh-trinh')" data-sub="camera-hanh-trinh" class="sub-tab px-2.5 py-1 text-xs font-medium rounded border border-gray-200 bg-white text-gray-700 hover:border-carpro-red transition">Camera hành trình</button>
                        <button type="button" onclick="filterCategory('camera-an-toan', 'camera-360')" data-sub="camera-360" class="sub-tab px-2.5 py-1 text-xs font-medium rounded border border-gray-200 bg-white text-gray-700 hover:border-carpro-red transition">Camera 360 độ</button>
                        <button type="button" onclick="filterCategory('camera-an-toan', 'cam-bien-ap-suat-lop')" data-sub="cam-bien-ap-suat-lop" class="sub-tab px-2.5 py-1 text-xs font-medium rounded border border-gray-200 bg-white text-gray-700 hover:border-carpro-red transition">Áp suất lốp TPMS</button>
                        <button type="button" onclick="filterCategory('camera-an-toan', 'cam-bien-va-cham')" data-sub="cam-bien-va-cham" class="sub-tab px-2.5 py-1 text-xs font-medium rounded border border-gray-200 bg-white text-gray-700 hover:border-carpro-red transition">Cảm biến va chạm</button>
                    </div>
                </div>
                <div id="grid-camera-an-toan" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- SECTION 5: NỘI THẤT & TIỆN NGHI TRONG XE -->
        <section id="san-pham-noi-that" class="py-6 sm:py-8">
            <div class="carpro-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Nội thất &amp; Tiện nghi trong xe</h2>
                    <div class="flex flex-wrap items-center gap-1.5" id="tabs-noi-that-tien-nghi">
                        <button type="button" onclick="filterCategory('noi-that-tien-nghi', 'all')" data-sub="all" class="sub-tab px-2.5 py-1 text-xs font-medium rounded border border-carpro-red bg-carpro-red text-white transition">Tất cả</button>
                        <button type="button" onclick="filterCategory('noi-that-tien-nghi', 'boc-ghe-da')" data-sub="boc-ghe-da" class="sub-tab px-2.5 py-1 text-xs font-medium rounded border border-gray-200 bg-white text-gray-700 hover:border-carpro-red transition">Bọc ghế da</button>
                        <button type="button" onclick="filterCategory('noi-that-tien-nghi', 'tham-lot-san')" data-sub="tham-lot-san" class="sub-tab px-2.5 py-1 text-xs font-medium rounded border border-gray-200 bg-white text-gray-700 hover:border-carpro-red transition">Thảm lót sàn</button>
                        <button type="button" onclick="filterCategory('noi-that-tien-nghi', 'do-tran-sao')" data-sub="do-tran-sao" class="sub-tab px-2.5 py-1 text-xs font-medium rounded border border-gray-200 bg-white text-gray-700 hover:border-carpro-red transition">Trần sao</button>
                        <button type="button" onclick="filterCategory('noi-that-tien-nghi', 'cua-hit-cop-dien')" data-sub="cua-hit-cop-dien" class="sub-tab px-2.5 py-1 text-xs font-medium rounded border border-gray-200 bg-white text-gray-700 hover:border-carpro-red transition">Cửa hít / Cốp điện</button>
                        <button type="button" onclick="filterCategory('noi-that-tien-nghi', 'smartkey')" data-sub="smartkey" class="sub-tab px-2.5 py-1 text-xs font-medium rounded border border-gray-200 bg-white text-gray-700 hover:border-carpro-red transition">Smartkey</button>
                    </div>
                </div>
                <div id="grid-noi-that-tien-nghi" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- SECTION 6: ĐỘ ĐÈN & NGOẠI THẤT -->
        <section id="san-pham-do-den" class="py-6 sm:py-8 bg-carpro-gray">
            <div class="carpro-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Độ đèn &amp; Ngoại thất</h2>
                    <div class="flex flex-wrap items-center gap-1.5" id="tabs-do-den-ngoai-that">
                        <button type="button" onclick="filterCategory('do-den-ngoai-that', 'all')" data-sub="all" class="sub-tab px-2.5 py-1 text-xs font-medium rounded border border-carpro-red bg-carpro-red text-white transition">Tất cả</button>
                        <button type="button" onclick="filterCategory('do-den-ngoai-that', 'do-den-tang-sang')" data-sub="do-den-tang-sang" class="sub-tab px-2.5 py-1 text-xs font-medium rounded border border-gray-200 bg-white text-gray-700 hover:border-carpro-red transition">Độ đèn tăng sáng</button>
                        <button type="button" onclick="filterCategory('do-den-ngoai-that', 'den-led-noi-that')" data-sub="den-led-noi-that" class="sub-tab px-2.5 py-1 text-xs font-medium rounded border border-gray-200 bg-white text-gray-700 hover:border-carpro-red transition">LED nội thất</button>
                        <button type="button" onclick="filterCategory('do-den-ngoai-that', 'phim-cach-nhiet')" data-sub="phim-cach-nhiet" class="sub-tab px-2.5 py-1 text-xs font-medium rounded border border-gray-200 bg-white text-gray-700 hover:border-carpro-red transition">Phim cách nhiệt</button>
                        <button type="button" onclick="filterCategory('do-den-ngoai-that', 'phu-kien-trang-tri')" data-sub="phu-kien-trang-tri" class="sub-tab px-2.5 py-1 text-xs font-medium rounded border border-gray-200 bg-white text-gray-700 hover:border-carpro-red transition">Phụ kiện trang trí</button>
                    </div>
                </div>
                <div id="grid-do-den-ngoai-that" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- SECTION 7: DỊCH VỤ LẮP ĐẶT & ĐỘ XE -->
        <section id="dich-vu" class="py-6 sm:py-8">
            <div class="carpro-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Dịch vụ lắp đặt &amp; Độ xe</h2>
                    <a href="#bao-gia" class="text-xs sm:text-sm font-medium text-carpro-red hover:underline">Đặt lịch lắp đặt &rsaquo;</a>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center bg-white border border-gray-200 rounded-xl p-4 sm:p-6">
                    <div class="lg:col-span-5">
                        <div class="rounded-lg overflow-hidden aspect-[4/3] border border-gray-200 bg-gray-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz=w900"
                                alt="Dịch vụ lắp đặt và độ xe chuyên nghiệp tại Nội thất ô tô CarPro"
                                class="w-full h-full object-cover cursor-pointer hover:scale-105 transition duration-500"
                                onclick="openLightbox('14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz', 'Dịch vụ lắp đặt & Độ xe chuyên nghiệp tại CarPro Đà Nẵng')"
                                onerror="handleDriveImageError(this, '14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz', 'Dich Vu Do Xe CarPro')"
                            >
                        </div>
                    </div>
                    <div class="lg:col-span-7 space-y-4">
                        <h3 class="text-base sm:text-xl font-bold text-gray-900">
                            Lắp đặt tận tâm – Chuẩn kỹ thuật – Bảo hành dài lâu
                        </h3>
                        <p class="text-sm text-gray-600 leading-relaxed">
                            Tại CarPro Đà Nẵng, mọi hạng mục nâng cấp đều được thực hiện bởi đội ngũ kỹ thuật viên giàu kinh nghiệm, sử dụng bộ giắc cắm zin theo xe, căn chỉnh chuẩn xác và kiểm tra kỹ lưỡng trước khi bàn giao.
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-sm">
                            <div class="flex items-start gap-2.5 p-3 rounded-lg bg-gray-50 border border-gray-100">
                                <i class="fa-solid fa-check-circle text-carpro-red mt-0.5"></i>
                                <div>
                                    <p class="font-semibold text-gray-800 text-xs sm:text-sm">Nâng cấp Màn hình &amp; Âm thanh</p>
                                    <p class="text-xs text-gray-500">Căn chỉnh DSP chuyên sâu, cách âm chống ồn</p>
                                </div>
                            </div>
                            <div class="flex items-start gap-2.5 p-3 rounded-lg bg-gray-50 border border-gray-100">
                                <i class="fa-solid fa-check-circle text-carpro-red mt-0.5"></i>
                                <div>
                                    <p class="font-semibold text-gray-800 text-xs sm:text-sm">Lắp đặt Camera 360 &amp; An toàn</p>
                                    <p class="text-xs text-gray-500">Căn bạt 360 sắc nét, cảm biến TPMS &amp; điểm mù</p>
                                </div>
                            </div>
                            <div class="flex items-start gap-2.5 p-3 rounded-lg bg-gray-50 border border-gray-100">
                                <i class="fa-solid fa-check-circle text-carpro-red mt-0.5"></i>
                                <div>
                                    <p class="font-semibold text-gray-800 text-xs sm:text-sm">May bọc ghế da &amp; Độ nội thất</p>
                                    <p class="text-xs text-gray-500">Da Nappa ôm form, trần sao rơi, cửa hít, cốp điện</p>
                                </div>
                            </div>
                            <div class="flex items-start gap-2.5 p-3 rounded-lg bg-gray-50 border border-gray-100">
                                <i class="fa-solid fa-check-circle text-carpro-red mt-0.5"></i>
                                <div>
                                    <p class="font-semibold text-gray-800 text-xs sm:text-sm">Độ đèn Bi Laser &amp; Dán phim 3M</p>
                                    <p class="text-xs text-gray-500">Phòng dán phim kín bụi, canh đèn đúng tiêu chuẩn</p>
                                </div>
                            </div>
                        </div>
                        <div class="pt-1">
                            <a href="#bao-gia" class="inline-flex items-center gap-2 bg-carpro-red hover:bg-carpro-redDark text-white text-xs sm:text-sm font-semibold px-5 py-2.5 rounded-lg transition">
                                Đăng ký lịch hẹn lắp đặt <i class="fa-solid fa-calendar-check"></i>
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 8: HÌNH ẢNH THI CÔNG THỰC TẾ TẠI CARPRO (10 ẢNH THỰC TẾ) -->
        <section id="anh-thuc-te" class="py-6 sm:py-8 bg-carpro-gray">
            <div class="carpro-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Hình ảnh lắp đặt thực tế tại CarPro</h2>
                    <span class="text-xs text-gray-500">Nhấn vào ảnh để phóng to</span>
                </div>
                <div id="galleryGrid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-2.5 sm:gap-3"></div>
            </div>
        </section>

        <!-- SECTION 9: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC) -->
        <section id="tin-tuc" class="py-6 sm:py-8">
            <div class="carpro-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Tin tức &amp; Kinh nghiệm nâng cấp xe</h2>
                    <span class="text-xs text-gray-500">Kiến thức chăm sóc &amp; độ xe hữu ích</span>
                </div>
                <div id="newsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
            </div>
        </section>

        <!-- SECTION 10: FORM YÊU CẦU TƯ VẤN & BÁO GIÁ TRANG CHỦ -->
        <section id="bao-gia" class="py-6 sm:py-8 bg-carpro-gray">
            <div class="carpro-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Yêu cầu tư vấn &amp; Báo giá nhanh</h2>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 bg-white border border-gray-200 rounded-xl p-4 sm:p-6">
                    <div class="lg:col-span-5 flex flex-col justify-center space-y-4">
                        <h3 class="text-lg sm:text-xl font-bold text-gray-900">Nhận báo giá ưu đãi theo đúng dòng xe của bạn</h3>
                        <p class="text-sm text-gray-600 leading-relaxed">
                            Để lại thông tin dòng xe và hạng mục bạn đang quan tâm, kỹ thuật viên của <strong>Nội thất ô tô CarPro</strong> sẽ liên hệ tư vấn cấu hình phù hợp và gửi báo giá trọn gói tốt nhất trong vòng 10 phút.
                        </p>
                        <div class="space-y-2.5 text-sm text-gray-700 pt-1">
                            <p class="flex items-center gap-2.5">
                                <span class="w-8 h-8 rounded-full bg-red-50 text-carpro-red flex items-center justify-center shrink-0"><i class="fa-solid fa-location-dot"></i></span>
                                <span><strong>Địa chỉ:</strong> 126 Bắc Sơn, Cẩm Lệ, Đà Nẵng</span>
                            </p>
                            <p class="flex items-center gap-2.5">
                                <span class="w-8 h-8 rounded-full bg-red-50 text-carpro-red flex items-center justify-center shrink-0"><i class="fa-solid fa-phone"></i></span>
                                <span><strong>Hotline / Zalo:</strong> <a href="tel:0772405076" class="text-carpro-red font-bold hover:underline">0772.405.076</a></span>
                            </p>
                            <p class="flex items-center gap-2.5">
                                <span class="w-8 h-8 rounded-full bg-red-50 text-carpro-red flex items-center justify-center shrink-0"><i class="fa-solid fa-globe"></i></span>
                                <span><strong>Website:</strong> carpro.com</span>
                            </p>
                            <p class="flex items-center gap-2.5">
                                <span class="w-8 h-8 rounded-full bg-red-50 text-carpro-red flex items-center justify-center shrink-0"><i class="fa-solid fa-clock"></i></span>
                                <span><strong>Giờ mở cửa:</strong> 08:00 – 19:00 (Tất cả các ngày trong tuần)</span>
                            </p>
                        </div>
                    </div>

                    <div class="lg:col-span-7">
                        <form id="quoteForm" onsubmit="handleQuoteSubmit(event)" class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                            <div>
                                <label for="qName" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                                <input type="text" id="qName" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-carpro-red">
                            </div>
                            <div>
                                <label for="qPhone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                <input type="tel" id="qPhone" required placeholder="Ví dụ: 0772.405.076" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-carpro-red">
                            </div>
                            <div>
                                <label for="qCar" class="block text-xs font-semibold text-gray-700 mb-1">Dòng xe &amp; Đời xe *</label>
                                <input type="text" id="qCar" required placeholder="VD: Mitsubishi Xpander 2024, VF5..." class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-carpro-red">
                            </div>
                            <div>
                                <label for="qService" class="block text-xs font-semibold text-gray-700 mb-1">Hạng mục cần báo giá</label>
                                <select id="qService" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg bg-white focus:outline-none focus:border-carpro-red">
                                    <option value="Màn hình Android / Android Box">Màn hình Android / Android Box</option>
                                    <option value="Độ loa & Âm thanh ô tô">Độ loa &amp; Âm thanh ô tô</option>
                                    <option value="Camera hành trình / Camera 360">Camera hành trình / Camera 360</option>
                                    <option value="Cảm biến áp suất lốp / Cảm biến lùi">Cảm biến áp suất lốp / Cảm biến lùi</option>
                                    <option value="Bọc ghế da / Thảm lót sàn / Trần sao">Bọc ghế da / Thảm lót sàn / Trần sao</option>
                                    <option value="Cửa hít / Cốp điện / Smartkey">Cửa hít / Cốp điện / Smartkey</option>
                                    <option value="Độ đèn Bi Laser / LED nội thất">Độ đèn Bi Laser / LED nội thất</option>
                                    <option value="Dán phim cách nhiệt / Phụ kiện ngoại thất">Dán phim cách nhiệt / Phụ kiện ngoại thất</option>
                                    <option value="Tư vấn tổng thể">Tư vấn combo nâng cấp tổng thể</option>
                                </select>
                            </div>
                            <div class="sm:col-span-2">
                                <label for="qNote" class="block text-xs font-semibold text-gray-700 mb-1">Ghi chú thêm</label>
                                <textarea id="qNote" rows="3" placeholder="Nhập nhu cầu hoặc thời gian dự kiến ghé xưởng..." class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-carpro-red"></textarea>
                            </div>
                            <div class="sm:col-span-2">
                                <button type="submit" class="w-full sm:w-auto px-7 py-2.5 bg-carpro-red hover:bg-carpro-redDark text-white text-sm font-semibold rounded-lg transition shadow-sm">
                                    <i class="fa-solid fa-paper-plane mr-1.5"></i> Gửi yêu cầu báo giá ngay
                                </button>
                            </div>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 11: LIÊN HỆ – BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK TRANG CHỦ -->
        <section id="lien-he" class="py-6 sm:py-8">
            <div class="carpro-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Bản đồ cửa hàng &amp; Fanpage CarPro</h2>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
                    <!-- Google Map 126 Bắc Sơn, Cẩm Lệ, Đà Nẵng -->
                    <div class="lg:col-span-7 bg-white border border-gray-200 rounded-xl overflow-hidden flex flex-col">
                        <div class="px-4 py-3 bg-gray-50 border-b border-gray-200 flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2 text-xs sm:text-sm font-bold text-gray-800">
                                <i class="fa-solid fa-map-location-dot text-carpro-red"></i>
                                <span>126 Bắc Sơn, Cẩm Lệ, Đà Nẵng</span>
                            </div>
                            <a href="https://www.google.com/maps/search/?api=1&query=126+B%E1%BA%AFc+S%C6%A1n,+C%E1%BA%A9m+L%E1%BB%87,+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-carpro-red hover:underline whitespace-nowrap">
                                Chỉ đường &rsaquo;
                            </a>
                        </div>
                        <div class="w-full h-[320px] sm:h-[360px] bg-gray-100">
                            <iframe
                                title="Bản đồ Nội thất ô tô CarPro - 126 Bắc Sơn, Cẩm Lệ, Đà Nẵng"
                                src="https://maps.google.com/maps?q=126%20B%E1%BA%AFc%20S%C6%A1n,%20C%E1%BA%A9m%20L%E1%BB%87,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                                allowfullscreen
                            ></iframe>
                        </div>
                    </div>

                    <!-- Fanpage Facebook Nội thất ô tô CarPro -->
                    <div class="lg:col-span-5 bg-white border border-gray-200 rounded-xl overflow-hidden flex flex-col">
                        <div class="px-4 py-3 bg-gray-50 border-b border-gray-200 flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2 text-xs sm:text-sm font-bold text-gray-800">
                                <i class="fa-brands fa-facebook text-blue-600 text-base"></i>
                                <span>Fanpage Nội thất ô tô CarPro</span>
                            </div>
                            <a href="https://www.facebook.com/profile.php?id=100091619317669" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-blue-600 hover:underline whitespace-nowrap">
                                Xem Fanpage &rsaquo;
                            </a>
                        </div>

                        <!-- Thẻ Fanpage trực quan & Khung nhúng Facebook Page Plugin -->
                        <div class="p-4 flex-1 flex flex-col justify-between gap-3">
                            <div class="relative rounded-lg overflow-hidden border border-gray-200 bg-gray-900">
                                <img
                                    src="https://lh3.googleusercontent.com/d/1GE3sHWiT5SHaEmsBJNQhCPsD3HMvmDdz=w800"
                                    alt="Ảnh bìa Fanpage Nội thất ô tô CarPro"
                                    class="w-full h-36 object-cover opacity-75"
                                    onerror="handleDriveImageError(this, '1GE3sHWiT5SHaEmsBJNQhCPsD3HMvmDdz', 'Fanpage CarPro')"
                                >
                                <div class="absolute inset-0 bg-gradient-to-t from-black/85 via-black/30 to-transparent p-3.5 flex items-end gap-3">
                                    <img
                                        src="https://lh3.googleusercontent.com/d/1rKvz8Jwdc9GtAC_TF8PQ7H0m1XPrBSpf=w200"
                                        alt="Avatar CarPro"
                                        class="w-12 h-12 rounded-lg bg-white p-1 object-contain border border-white/80 shrink-0"
                                        onerror="handleDriveImageError(this, '1rKvz8Jwdc9GtAC_TF8PQ7H0m1XPrBSpf', 'CarPro')"
                                    >
                                    <div class="min-w-0 text-white">
                                        <p class="font-bold text-sm leading-tight">Nội thất ô tô CarPro</p>
                                        <p class="text-[11px] text-gray-200 mt-0.5">126 Bắc Sơn, Cẩm Lệ, Đà Nẵng • 0772.405.076</p>
                                    </div>
                                </div>
                            </div>

                            <!-- Khung nhúng Facebook Plugin -->
                            <div class="w-full overflow-hidden rounded-lg border border-gray-100 bg-gray-50 flex justify-center">
                                <iframe
                                    title="Facebook Fanpage Nội thất ô tô CarPro"
                                    src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100091619317669&tabs=&width=380&height=130&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                    width="380"
                                    height="130"
                                    style="border:none;overflow:hidden;max-width:100%;"
                                    scrolling="no"
                                    frameborder="0"
                                    allowfullscreen="true"
                                    allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                                ></iframe>
                            </div>

                            <div class="flex flex-wrap items-center gap-2">
                                <a href="https://www.facebook.com/profile.php?id=100091619317669" target="_blank" rel="noopener noreferrer" class="flex-1 inline-flex items-center justify-center gap-2 bg-blue-600 hover:bg-blue-700 text-white text-xs sm:text-sm font-semibold py-2.5 px-4 rounded-lg transition">
                                    <i class="fa-brands fa-facebook-f"></i> Theo dõi Fanpage
                                </a>
                                <a href="https://zalo.me/0772405076" target="_blank" rel="noopener noreferrer" class="flex-1 inline-flex items-center justify-center gap-2 bg-sky-600 hover:bg-sky-700 text-white text-xs sm:text-sm font-semibold py-2.5 px-4 rounded-lg transition">
                                    <i class="fa-solid fa-comment-dots"></i> Nhắn tin Zalo
                                </a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="bg-carpro-dark text-gray-300 border-t-4 border-carpro-red mt-4">
        <div class="carpro-container py-8 sm:py-10">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 text-sm">
                <!-- Cột 1: Thông tin CarPro -->
                <div class="space-y-3">
                    <img
                        src="https://lh3.googleusercontent.com/d/1rKvz8Jwdc9GtAC_TF8PQ7H0m1XPrBSpf=w350"
                        alt="Nội thất ô tô CarPro"
                        class="h-10 w-auto object-contain bg-white/95 p-1.5 rounded-lg"
                        onerror="handleDriveImageError(this, '1rKvz8Jwdc9GtAC_TF8PQ7H0m1XPrBSpf', 'CARPRO')"
                    >
                    <p class="text-xs text-gray-400 leading-relaxed">
                        Nội thất ô tô CarPro - Chuyên phân phối và thi công đồ chơi ô tô, màn hình Android, âm thanh, camera 360, bọc ghế da Nappa, độ đèn Bi Laser và dán phim cách nhiệt chính hãng tại Đà Nẵng.
                    </p>
                    <div class="space-y-1.5 text-xs">
                        <p><i class="fa-solid fa-location-dot text-carpro-red w-4"></i> 126 Bắc Sơn, Cẩm Lệ, Đà Nẵng</p>
                        <p><i class="fa-solid fa-phone text-carpro-red w-4"></i> Hotline: <a href="tel:0772405076" class="text-white font-semibold hover:text-red-400">0772.405.076</a></p>
                        <p><i class="fa-solid fa-globe text-carpro-red w-4"></i> Website: carpro.com</p>
                    </div>
                </div>

                <!-- Cột 2: Danh mục sản phẩm -->
                <div>
                    <h4 class="text-white font-bold text-xs uppercase tracking-wider pb-2 mb-3 border-b border-gray-700">Danh mục sản phẩm</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#san-pham-man-hinh" class="hover:text-white transition">Màn hình Android &amp; Android Box</a></li>
                        <li><a href="#san-pham-man-hinh" class="hover:text-white transition">Độ loa &amp; Âm thanh ô tô</a></li>
                        <li><a href="#san-pham-camera" class="hover:text-white transition">Camera hành trình &amp; Camera 360</a></li>
                        <li><a href="#san-pham-camera" class="hover:text-white transition">Cảm biến áp suất lốp &amp; Cảm biến lùi</a></li>
                        <li><a href="#san-pham-noi-that" class="hover:text-white transition">Bọc ghế da Nappa &amp; Thảm lót sàn</a></li>
                        <li><a href="#san-pham-do-den" class="hover:text-white transition">Độ đèn Bi Laser &amp; Phim cách nhiệt 3M</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Dịch vụ & Chính sách -->
                <div>
                    <h4 class="text-white font-bold text-xs uppercase tracking-wider pb-2 mb-3 border-b border-gray-700">Hỗ trợ khách hàng</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#gioi-thieu" class="hover:text-white transition">Giới thiệu Nội thất ô tô CarPro</a></li>
                        <li><a href="#dich-vu" class="hover:text-white transition">Dịch vụ lắp đặt &amp; Độ xe chuyên nghiệp</a></li>
                        <li><a href="#anh-thuc-te" class="hover:text-white transition">Hình ảnh thi công thực tế</a></li>
                        <li><a href="#tin-tuc" class="hover:text-white transition">Tin tức &amp; Kinh nghiệm độ xe</a></li>
                        <li><a href="#bao-gia" class="hover:text-white transition">Yêu cầu báo giá theo dòng xe</a></li>
                        <li><a href="#lien-he" class="hover:text-white transition">Chính sách bảo hành chính hãng</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Kết nối mạng xã hội -->
                <div>
                    <h4 class="text-white font-bold text-xs uppercase tracking-wider pb-2 mb-3 border-b border-gray-700">Kết nối với CarPro</h4>
                    <p class="text-xs text-gray-400 mb-3">Theo dõi Fanpage và Zalo để cập nhật chương trình ưu đãi mới nhất tại Đà Nẵng.</p>
                    <div class="flex items-center gap-2.5">
                        <a href="https://www.facebook.com/profile.php?id=100091619317669" target="_blank" rel="noopener noreferrer" aria-label="Facebook CarPro" class="w-9 h-9 rounded-lg bg-blue-600 hover:bg-blue-700 text-white flex items-center justify-center transition">
                            <i class="fa-brands fa-facebook-f"></i>
                        </a>
                        <a href="https://zalo.me/0772405076" target="_blank" rel="noopener noreferrer" aria-label="Zalo CarPro" class="w-9 h-9 rounded-lg bg-sky-500 hover:bg-sky-600 text-white flex items-center justify-center font-bold text-xs transition">
                            Zalo
                        </a>
                        <a href="tel:0772405076" aria-label="Gọi Hotline CarPro" class="w-9 h-9 rounded-lg bg-carpro-red hover:bg-carpro-redDark text-white flex items-center justify-center transition">
                            <i class="fa-solid fa-phone"></i>
                        </a>
                    </div>
                </div>
            </div>
        </div>
        <div class="bg-black/40 border-t border-gray-800 py-3">
            <div class="carpro-container flex flex-col sm:flex-row items-center justify-between gap-1 text-[11px] text-gray-400 text-center">
                <p>&copy; 2026 Nội thất ô tô CarPro (carpro.com). Bảo lưu mọi quyền.</p>
                <p>126 Bắc Sơn, Cẩm Lệ, Đà Nẵng • Hotline: 0772.405.076</p>
            </div>
        </div>
    </footer>

    <!-- ==================== NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) TƯƠNG THÍCH MOBILE & DESKTOP ==================== -->
    <div class="fixed right-3 bottom-4 sm:right-5 sm:bottom-6 z-40 flex flex-col items-end gap-2.5">
        <!-- Facebook -->
        <a
            href="https://www.facebook.com/profile.php?id=100091619317669"
            target="_blank"
            rel="noopener noreferrer"
            title="Facebook Nội thất ô tô CarPro"
            class="group flex items-center gap-2 bg-blue-600 hover:bg-blue-700 text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition"
        >
            <i class="fa-brands fa-facebook-messenger text-base sm:text-lg w-5 text-center"></i>
            <span class="hidden sm:inline text-xs font-bold pr-1">Facebook</span>
        </a>

        <!-- Zalo -->
        <a
            href="https://zalo.me/0772405076"
            target="_blank"
            rel="noopener noreferrer"
            title="Chat Zalo CarPro: 0772.405.076"
            class="float-zalo-btn flex items-center gap-2 bg-[#0068FF] hover:bg-[#0054CC] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition"
        >
            <span class="w-5 h-5 flex items-center justify-center font-extrabold text-[11px] leading-none">Zalo</span>
            <span class="hidden sm:inline text-xs font-bold pr-1">Chat Zalo</span>
        </a>

        <!-- Hotline -->
        <a
            href="tel:0772405076"
            title="Gọi Hotline CarPro: 0772.405.076"
            class="float-hotline-btn flex items-center gap-2 bg-carpro-red hover:bg-carpro-redDark text-white rounded-full shadow-lg px-3 py-2.5 sm:px-4 sm:py-2.5 transition"
        >
            <i class="fa-solid fa-phone-volume text-sm sm:text-base"></i>
            <span class="text-xs sm:text-sm font-extrabold tracking-tight">0772.405.076</span>
        </a>
    </div>

    <!-- ==================== GIỎ HÀNG DRAWER ==================== -->
    <div id="cartOverlay" onclick="toggleCartDrawer(false)" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-50 transform translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="px-4 py-3.5 bg-carpro-dark text-white flex items-center justify-between border-b-2 border-carpro-red">
            <h3 class="text-sm font-bold uppercase flex items-center gap-2">
                <i class="fa-solid fa-cart-shopping text-carpro-red"></i> Giỏ hàng của bạn
            </h3>
            <button type="button" onclick="toggleCartDrawer(false)" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded bg-white/10 hover:bg-white/20 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-gray-700">Tạm tính:</span>
                <span id="cartTotalPrice" class="text-base font-extrabold text-carpro-red">0₫</span>
            </div>
            <button type="button" onclick="checkoutFromCart()" class="w-full py-2.5 bg-carpro-red hover:bg-carpro-redDark text-white text-sm font-bold rounded-lg transition">
                Đặt hàng &amp; Hẹn lắp đặt
            </button>
        </div>
    </aside>

    <!-- ==================== MODAL XEM CHI TIẾT SẢN PHẨM (QUICK VIEW FLATSOME) ==================== -->
    <div id="productModal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3 sm:p-4" onclick="closeProductModal(event)">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative" onclick="event.stopPropagation()">
            <button type="button" onclick="closeProductModal()" aria-label="Đóng" class="absolute top-3 right-3 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center z-10">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="productModalBody" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- ==================== MODAL ĐỌC BÀI VIẾT TIN TỨC ==================== -->
    <div id="articleModal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3 sm:p-4" onclick="closeArticleModal(event)">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative" onclick="event.stopPropagation()">
            <button type="button" onclick="closeArticleModal()" aria-label="Đóng bài viết" class="absolute top-3 right-3 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center z-10">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="articleModalBody" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- ==================== LIGHTBOX PHÓNG TO ẢNH THỰC TẾ ==================== -->
    <div id="lightboxModal" class="fixed inset-0 bg-black/85 z-50 hidden items-center justify-center p-3 sm:p-6" onclick="closeLightbox()">
        <div class="relative max-w-4xl w-full flex flex-col items-center" onclick="event.stopPropagation()">
            <button type="button" onclick="closeLightbox()" aria-label="Đóng ảnh" class="absolute -top-10 right-0 w-9 h-9 rounded-full bg-white/20 hover:bg-carpro-red text-white flex items-center justify-center transition">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
            <img id="lightboxImg" src="" alt="Hình ảnh thực tế CarPro" class="max-h-[80vh] w-auto max-w-full rounded-lg object-contain shadow-2xl">
            <p id="lightboxCaption" class="text-white text-xs sm:text-sm mt-3 text-center"></p>
        </div>
    </div>

    <!-- ==================== THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) ==================== -->
    <div id="toastContainer" class="fixed top-20 right-3 sm:right-5 z-[60] flex flex-col gap-2 max-w-[320px] pointer-events-none"></div>

    <!-- ==================== JAVASCRIPT LOGIC ==================== -->
    <script>
        /* Hàm lấy URL ảnh Google Drive chuẩn hiển thị mượt mà */
        function getDriveImgUrl(id, size = 800) {
            return `https://lh3.googleusercontent.com/d/${id}=w${size}`;
        }

        /* Dự phòng 3 lớp nếu trình duyệt hạn chế một nguồn ảnh Google Drive */
        function handleDriveImageError(imgEl, id, fallbackText) {
            const retry = parseInt(imgEl.getAttribute('data-retry') || '0', 10);
            if (retry === 0) {
                imgEl.setAttribute('data-retry', '1');
                imgEl.src = `https://drive.google.com/thumbnail?id=${id}&sz=w1000`;
            } else if (retry === 1) {
                imgEl.setAttribute('data-retry', '2');
                imgEl.src = `https://drive.google.com/uc?export=view&id=${id}`;
            } else {
                imgEl.onerror = null;
                imgEl.src = `https://placehold.co/600x600/18181b/ffffff?text=${encodeURIComponent(fallbackText || 'CarPro')}`;
            }
        }

        /* Định dạng tiền VNĐ chuẩn Flatsome */
        function formatVND(amount) {
            return new Intl.NumberFormat('vi-VN').format(amount) + '₫';
        }

        /* Tính % giảm giá */
        function calcDiscount(originalPrice, salePrice) {
            if (!originalPrice || originalPrice <= salePrice) return 0;
            return Math.round(((originalPrice - salePrice) / originalPrice) * 100);
        }

        /* ==================== DANH SÁCH SẢN PHẨM CHÍNH XÁC THEO YÊU CẦU ==================== */
        const PRODUCTS = [
            // 1. MÀN HÌNH & ÂM THANH
            {
                id: 'p1',
                name: 'Màn Hình Z100 Zestech',
                category: 'man-hinh-am-thanh',
                subCategory: 'man-hinh-android',
                subLabel: 'Màn hình Android ô tô',
                driveId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
                originalPrice: 8900000,
                salePrice: 7900000,
                warranty: '24 tháng chính hãng',
                desc: 'Màn hình Android Zestech Z100 thiết kế sắc nét, ra lệnh giọng nói Kiki thông minh, tự động cập nhật OTA, định vị quản lý xe từ xa và cảnh báo phạt nguội chuẩn xác.'
            },
            {
                id: 'p2',
                name: 'Màn Hình DVD Android OledPro A3 PlaTinum',
                category: 'man-hinh-am-thanh',
                subCategory: 'man-hinh-android',
                subLabel: 'Màn hình Android ô tô',
                driveId: '1tZC9e54fy_V52g31HKq3MqvNLmComkRC',
                originalPrice: 3600000,
                salePrice: 2990000,
                warranty: '18 tháng chính hãng',
                desc: 'Màn hình QLED 9/10 inch siêu sắc nét, hỗ trợ kết nối 4G/WiFi, Apple CarPlay, bản đồ dẫn đường thông minh, chi phí tối ưu cho mọi dòng xe phổ thông.'
            },
            {
                id: 'p3',
                name: 'Màn hình ô tô thông minh Gotech G3',
                category: 'man-hinh-am-thanh',
                subCategory: 'man-hinh-android',
                subLabel: 'Màn hình Android ô tô',
                driveId: '14rvKFzdePxGGwnTkt-nEpg1_Q_9NoPvF',
                originalPrice: 6500000,
                salePrice: 5800000,
                warranty: '24 tháng 1 đổi 1',
                desc: 'Màn hình thông minh Gotech G3 trang bị trợ lý giọng nói Gotech GPT, giải trí đa phương tiện mượt mà, tích hợp cảm biến và camera hỗ trợ lái xe an toàn.'
            },
            {
                id: 'p4',
                name: 'Màn Hình Teyes CC4 Pro',
                category: 'man-hinh-am-thanh',
                subCategory: 'man-hinh-android',
                subLabel: 'Màn hình Android ô tô',
                driveId: '1TaiIihAQVy2N-zHEvZw99XhYloiNvsxv',
                originalPrice: 25990000,
                salePrice: 23990000,
                warranty: '24 tháng chính hãng',
                desc: 'Siêu phẩm màn hình Android phân khúc cao cấp Teyes CC4 Pro với cấu hình mạnh mẽ, màn hình 2K siêu nét, hiệu ứng 3D sống động và bộ xử lý âm thanh DSP đỉnh cao.'
            },
            {
                id: 'p5',
                name: 'Android Box Texpad TP650 Plus',
                category: 'man-hinh-am-thanh',
                subCategory: 'android-box',
                subLabel: 'Android Box ô tô',
                driveId: '1lzzCpPziESmFucaObp6M-ZVho3eYKE8q',
                originalPrice: 7800000,
                salePrice: 6500000,
                warranty: '24 tháng 1 đổi 1',
                desc: 'Biến màn hình zin có Apple CarPlay thành màn hình Android thông minh chỉ qua 1 giắc USB. Giữ nguyên bản 100% hệ thống xe, chạy đa nhiệm mượt mà.'
            },
            {
                id: 'p6',
                name: 'Loa Sub ô tô Audison APBX 10DS',
                category: 'man-hinh-am-thanh',
                subCategory: 'do-loa-am-thanh',
                subLabel: 'Độ loa & Âm thanh',
                driveId: '1H3diUFgbZoVctUdN1hFFoMQdDNXvrvdT',
                originalPrice: 10000000,
                salePrice: 8500000,
                warranty: '24 tháng chính hãng',
                desc: 'Loa sub hơi thùng siêu trầm Audison APBX 10DS thương hiệu Ý, dải âm trầm sâu, chắc, thiết kế thùng gọn tối ưu không gian cốp xe.'
            },
            {
                id: 'p7',
                name: 'Loa cánh Rainbow SL C6.2',
                category: 'man-hinh-am-thanh',
                subCategory: 'do-loa-am-thanh',
                subLabel: 'Độ loa & Âm thanh',
                driveId: '1lFGu32Ejw8_AWZ4Ip2LHSZwxm7kz-GNt',
                originalPrice: 7500000,
                salePrice: 6600000,
                warranty: '24 tháng chính hãng',
                desc: 'Loa cánh phân tần 2-way 6.5 inch Rainbow SL C6.2 công nghệ Đức, tái tạo âm trung và âm cao trong trẻo, chi tiết, nâng tầm không gian giải trí trong khoang lái.'
            },

            // 2. CAMERA & THIẾT BỊ AN TOÀN
            {
                id: 'p8',
                name: 'Camera hành trình Vietmap S720',
                category: 'camera-an-toan',
                subCategory: 'camera-hanh-trinh',
                subLabel: 'Camera hành trình',
                driveId: '1rJTqf-IudE7Z-I9PNF_d9SloT7XOeYuR',
                originalPrice: 3990000,
                salePrice: 3490000,
                warranty: '12 tháng chính hãng',
                desc: 'Ghi hình siêu nét 4K góc rộng 150°, tích hợp cảnh báo biển báo giao thông bằng giọng nói tiếng Việt và kết nối WiFi tốc độ cao.'
            },
            {
                id: 'p9',
                name: 'Camera hành trình 70mai A800SE SpeedEye',
                category: 'camera-an-toan',
                subCategory: 'camera-hanh-trinh',
                subLabel: 'Camera hành trình',
                driveId: '1y7tzFaEj9B0_47ZOA7vFBUIIRW_DzdW-',
                originalPrice: 3990000,
                salePrice: 3390000,
                warranty: '12 tháng chính hãng',
                desc: 'Ghi hình chuẩn 4K sắc nét ngày đêm, tích hợp GPS hiển thị tốc độ, cảnh báo ADAS và giám sát đỗ xe 24/7 an toàn.'
            },
            {
                id: 'p10',
                name: 'Camera 360 ô tô TexPad Zone 4 Plus',
                category: 'camera-an-toan',
                subCategory: 'camera-360',
                subLabel: 'Camera 360 độ ô tô',
                driveId: '1cVhdCOBPo1PBcysohPNzWues-typv640',
                originalPrice: 16560000,
                salePrice: 13800000,
                warranty: '24 tháng chính hãng',
                desc: 'Hệ thống 4 mắt camera Sony hiển thị toàn cảnh 360 độ sắc nét quanh xe, xóa tan điểm mù, đánh lái theo vô lăng và ghi hành trình 4 phía.'
            },
            {
                id: 'p11',
                name: 'Cảm Biến Áp Suất Lốp Ô Tô TexPad TX900',
                category: 'camera-an-toan',
                subCategory: 'cam-bien-ap-suat-lop',
                subLabel: 'Cảm biến áp suất lốp (TPMS)',
                driveId: '1grVSNuxtImpuFVIvnDrUikuaaJ00GA2Q',
                originalPrice: 3000000,
                salePrice: 2700000,
                warranty: '36 tháng chính hãng',
                desc: 'Sử dụng chip cảm biến Infineon của Đức, 4 van cảm biến trong bền bỉ, cảnh báo tức thời khi lốp non hơi hoặc quá áp suất.'
            },
            {
                id: 'p12',
                name: 'Cảm biến lùi TexPad Zone 3 Sensor',
                category: 'camera-an-toan',
                subCategory: 'cam-bien-va-cham',
                subLabel: 'Cảm biến va chạm / Điểm mù',
                driveId: '1QrWiXWd-GC15sU3o5Y8jpiheFbtMyVTp',
                originalPrice: 2500000,
                salePrice: 1990000,
                warranty: '24 tháng chính hãng',
                desc: 'Cảm biến lùi độ nhạy cao, đo khoảng cách chính xác và phát tín hiệu cảnh báo vật cản phía sau giúp đỗ xe dễ dàng trong không gian hẹp.'
            },

            // 3. NỘI THẤT & TIỆN NGHI TRONG XE
            {
                id: 'p13',
                name: 'Bọc Ghế Da Ô Tô Nappa',
                category: 'noi-that-tien-nghi',
                subCategory: 'boc-ghe-da',
                subLabel: 'Bọc ghế da ô tô',
                driveId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
                originalPrice: 12000000,
                salePrice: 9800000,
                warranty: '36 tháng không bong tróc',
                desc: 'Chất liệu da Nappa cao cấp siêu mềm mịn, thoáng khí, không mùi, may đo ôm sát form ghế từng dòng xe giúp khoang nội thất sang trọng như xe sang.'
            },
            {
                id: 'p14',
                name: 'Bọc ghế da công nghiệp cho ô tô',
                category: 'noi-that-tien-nghi',
                subCategory: 'boc-ghe-da',
                subLabel: 'Bọc ghế da ô tô',
                driveId: '1Nb5-cO3brIj2ezYl0DM2FeToraLmQPUN',
                originalPrice: 6500000,
                salePrice: 5500000,
                warranty: '24 tháng chính hãng',
                desc: 'Da công nghiệp loại 1 mềm dẻo, dễ vệ sinh, chống thấm nước tốt, đa dạng phối màu thể thao theo sở thích chủ xe.'
            },
            {
                id: 'p15',
                name: 'Thảm Lót Sàn ô tô Kata',
                category: 'noi-that-tien-nghi',
                subCategory: 'tham-lot-san',
                subLabel: 'Thảm lót sàn',
                driveId: '1lg3cEcllr-CQMEXT4vCo3EIiejl74Ip2',
                originalPrice: 2490000,
                salePrice: 1990000,
                warranty: '18 tháng chính hãng',
                desc: 'Thảm lót sàn KATA làm từ 100% PVC nguyên sinh chuẩn châu Âu, không mùi, chống trơn trượt, cắt CNC khít từng góc sàn xe và độ bền trên 10 năm.'
            },
            {
                id: 'p16',
                name: 'Thảm lót sàn ô tô Kardo',
                category: 'noi-that-tien-nghi',
                subCategory: 'tham-lot-san',
                subLabel: 'Thảm lót sàn',
                driveId: '1AWSosI9HzvhRmlz5FkRY0CCtgurHa-A6',
                originalPrice: 1950000,
                salePrice: 1600000,
                warranty: '24 tháng chính hãng',
                desc: 'Thảm đúc khuôn TPE Kardo tràn viền bảo vệ tối đa sàn nỉ nguyên bản, giữ nước bụi hiệu quả, dễ dàng tháo lắp vệ sinh chỉ trong 2 phút.'
            },
            {
                id: 'p17',
                name: 'Led trần sao rơi (360 bóng)',
                category: 'noi-that-tien-nghi',
                subCategory: 'do-tran-sao',
                subLabel: 'Độ trần sao / Bọc trần da lộn',
                driveId: '1DG7Gt4dP9Zhkc4D1NexfMX48CtneVjOA',
                originalPrice: 5500000,
                salePrice: 4500000,
                warranty: '24 tháng',
                desc: 'Hệ thống 360 sợi quang đổi màu 64 sắc thái kết hợp hiệu ứng sao băng rơi lung linh điều khiển qua ứng dụng điện thoại, đẳng cấp như Rolls-Royce.'
            },
            {
                id: 'p18',
                name: 'Cửa hít ô tô tự động Master Door',
                category: 'noi-that-tien-nghi',
                subCategory: 'cua-hit-cop-dien',
                subLabel: 'Cửa hít / Cốp điện tự động',
                driveId: '1Yu_EACTGqjhRSOd1hFlC5PZKncWrW1nW',
                originalPrice: 16500000,
                salePrice: 14000000,
                warranty: '36 tháng chính hãng',
                desc: 'Đóng cửa nhẹ nhàng êm ái (<10dB), chống kẹt thông minh an toàn cho trẻ nhỏ, lắp đặt 100% ngàm zin không khoan đục thân xe.'
            },
            {
                id: 'p19',
                name: 'Smartkey Ô Tô DSmart - Chìa Khóa Thông Minh Thế Hệ Mới',
                category: 'noi-that-tien-nghi',
                subCategory: 'smartkey',
                subLabel: 'Đề nổ từ xa Smartkey',
                driveId: '16-iOHohmiLJS43Rglte04zGcrSRyZvlT',
                originalPrice: 4500000,
                salePrice: 3800000,
                warranty: '24 tháng chính hãng',
                desc: 'Hỗ trợ đề nổ làm mát xe từ xa, tự động khóa cửa khi rời xe và mở cửa khi lại gần, khởi động nút bấm Start/Stop hiện đại.'
            },

            // 4. ĐỘ ĐÈN & NGOẠI THẤT
            {
                id: 'p20',
                name: 'Đèn bi Laser Mini Xlight F+ Ultra',
                category: 'do-den-ngoai-that',
                subCategory: 'do-den-tang-sang',
                subLabel: 'Độ đèn tăng sáng',
                driveId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
                originalPrice: 11500000,
                salePrice: 10500000,
                warranty: '24 tháng chính hãng',
                desc: 'Module Bi Laser kích thước nhỏ gọn 1.8 inch phù hợp mọi chóa đèn hẹp, ánh sáng Cos rộng mịn cắt sắc nét và Pha Laser chiếu xa vượt trội.'
            },
            {
                id: 'p21',
                name: 'Bộ đèn LED khoang nội thất Ambient light V3 cao cấp',
                category: 'do-den-ngoai-that',
                subCategory: 'den-led-noi-that',
                subLabel: 'Đèn LED nội thất (Ambient Light)',
                driveId: '1RyV6gmXqICgSLpfOFsGL2SHiPeZ6agkx',
                originalPrice: 4200000,
                salePrice: 3500000,
                warranty: '18 tháng',
                desc: 'LED viền nội thất thanh mảnh giấu kín thẩm mỹ, 64 màu chạy hiệu ứng theo nhạc, điều chỉnh độ sáng mượt mà qua app điện thoại.'
            },
            {
                id: 'p22',
                name: 'Phim Cách Nhiệt 3M CR20 Cho Kính Sườn Giữa Xe Ô Tô',
                category: 'do-den-ngoai-that',
                subCategory: 'phim-cach-nhiet',
                subLabel: 'Dán phim cách nhiệt',
                driveId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
                originalPrice: 3800000,
                salePrice: 3200000,
                warranty: '10 năm điện tử 3M',
                desc: 'Dòng phim quang học 200 lớp 3M Crystalline CR20 chống tia UV 99.9%, cản nhiệt vượt trội, tăng sự riêng tư và bảo vệ sức khỏe làn da.'
            },
            {
                id: 'p23',
                name: 'Vè che mưa xe Chevrolet Aveo (2011-2025) ABS cao cấp viền Inox',
                category: 'do-den-ngoai-that',
                subCategory: 'phu-kien-trang-tri',
                subLabel: 'Phụ kiện trang trí',
                driveId: '1ulCe8i9-TnMJLsFirqc7Wa8p4zA3Q61I',
                originalPrice: 650000,
                salePrice: 490000,
                warranty: '12 tháng',
                desc: 'Chất liệu nhựa ABS cao cấp kết hợp viền Inox sáng bóng, keo 3M siêu bám, ngăn nước mưa tạt vào xe khi hé kính và tăng điểm nhấn ngoại thất.'
            }
        ];

        /* ==================== 10 ẢNH THỰC TẾ THI CÔNG TẠI CARPRO ==================== */
        const REAL_GALLERY = [
            { id: '1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F', title: 'Thi công lắp đặt thực tế tại CarPro #1' },
            { id: '1-cOVeygdnAjZKZh9qKAqkYu9_A0Oq5ZG', title: 'Thi công lắp đặt thực tế tại CarPro #2' },
            { id: '1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8', title: 'Thi công lắp đặt thực tế tại CarPro #3' },
            { id: '1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3', title: 'Thi công lắp đặt thực tế tại CarPro #4' },
            { id: '1rkxNAaXAOtlq8cc2EfadGJZhEwicVsaQ', title: 'Thi công lắp đặt thực tế tại CarPro #5' },
            { id: '1k6BtZB1YwuObW0aXq4DTPIi4OwntG4rv', title: 'Thi công lắp đặt thực tế tại CarPro #6' },
            { id: '1n8yc-U7EmXg2r21HtTsMaFVM1-jthRQx', title: 'Thi công lắp đặt thực tế tại CarPro #7' },
            { id: '1joDyCJEgLyoIp4Sofge_dGFmTln2Y1V-', title: 'Thi công lắp đặt thực tế tại CarPro #8' },
            { id: '1dVHP6XVChVjierGMDZE3IwHHKs0Kh0Jm', title: 'Thi công lắp đặt thực tế tại CarPro #9' },
            { id: '152EvEMm724f4NKb5hm0b65odkey_FCYX', title: 'Thi công lắp đặt thực tế tại CarPro #10' }
        ];

        /* ==================== DANH MỤC BÀI VIẾT TIN TỨC TRANG CHỦ ==================== */
        const ARTICLES = [
            {
                id: 'a1',
                title: 'Kinh nghiệm chọn màn hình Android ô tô bền đẹp, mượt mà năm 2026',
                date: '10/12/2026',
                driveId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
                excerpt: 'So sánh chi tiết Zestech, OledPro, Gotech và Teyes giúp chủ xe lựa chọn đúng phân khúc cấu hình và ngân sách.',
                content: 'Khi nâng cấp màn hình Android cho ô tô, chủ xe cần quan tâm đến 4 yếu tố chính: độ phân giải tấm nền (QLED/2K), chip xử lý, hệ sinh thái bản đồ dẫn đường cảnh báo tốc độ và chế độ bảo hành điện tử. Các dòng Zestech Z100, OledPro A3 Platinum hay Teyes CC4 Pro hiện là lựa chọn rất được ưa chuộng tại Đà Nẵng nhờ độ ổn định cao và lắp đặt giắc zin 100%.'
            },
            {
                id: 'a2',
                title: 'Có nên lắp Camera 360 độ kết hợp cảm biến áp suất lốp cho xe mới?',
                date: '06/12/2026',
                driveId: '1cVhdCOBPo1PBcysohPNzWues-typv640',
                excerpt: 'Giải pháp an toàn toàn diện giúp tài xế quan sát không góc khuất và chủ động kiểm soát tình trạng lốp trên đường trường.',
                content: 'Camera 360 độ như TexPad Zone 4 Plus giúp loại bỏ hoàn toàn điểm mù quanh thân xe khi di chuyển trong phố đông hoặc lùi chuồng hẹp. Kết hợp thêm cảm biến áp suất lốp TPMS TexPad TX900 van trong, người lái sẽ luôn kiểm soát chính xác nhiệt độ và áp suất cả 4 bánh xe, hạn chế tối đa rủi ro nổ lốp.'
            },
            {
                id: 'a3',
                title: 'Bọc ghế da Nappa và thảm lót sàn Kata – Combo nâng tầm khoang nội thất',
                date: '02/12/2026',
                driveId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
                excerpt: 'Làm mới hoàn toàn không gian bên trong xe, dễ dàng vệ sinh, không mùi khó chịu và tăng cảm giác êm ái khi đi đường dài.',
                content: 'Ghế nỉ nguyên bản thường dễ bám bụi, ám mùi và gây nóng lưng khi di chuyển dưới nắng miền Trung. Việc nâng cấp bọc ghế da Nappa kết hợp bộ thảm sàn đúc Kata hoặc Kardo không chỉ giúp khoang xe sạch sẽ, sang trọng mà còn giữ giá trị xe tốt hơn theo thời gian.'
            },
            {
                id: 'a4',
                title: 'Nâng cấp đèn Bi Laser Mini & Dán phim cách nhiệt 3M chuẩn kỹ thuật tại Đà Nẵng',
                date: '28/11/2026',
                driveId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
                excerpt: 'Tăng tầm nhìn an toàn khi đi đêm, đi mưa và cách nhiệt hiệu quả cho mùa hè nắng gắt tại khu vực miền Trung.',
                content: 'Ánh sáng đèn halogen nguyên bản thường yếu khi đi quốc lộ hoặc trời mưa đêm. Module Bi Laser Mini Xlight F+ Ultra mang lại đường cắt ánh sáng văn minh, không gây chói xe đối diện. Song song đó, dán phim cách nhiệt 3M Crystalline giúp giảm nhiệt lượng xuyên kính rõ rệt và bảo vệ nội thất khỏi bạc màu.'
            }
        ];

        /* ==================== RENDER SẢN PHẨM CHUẨN FLATSOME ==================== */
        function createProductCardHTML(p) {
            const discount = calcDiscount(p.originalPrice, p.salePrice);
            return `
                <article class="flatsome-card group">
                    <div class="relative aspect-square bg-gray-50 overflow-hidden cursor-pointer" onclick="openProductModal('${p.id}')">
                        ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
                        <img
                            src="${getDriveImgUrl(p.driveId, 600)}"
                            alt="${p.name}"
                            loading="lazy"
                            class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
                            onerror="handleDriveImageError(this, '${p.driveId}', '${p.name.slice(0, 18)}')"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between">
                        <div>
                            <p class="text-[10px] sm:text-[11px] text-gray-400 uppercase tracking-wide mb-1">${p.subLabel}</p>
                            <h3 class="flatsome-product-title cursor-pointer" onclick="openProductModal('${p.id}')">${p.name}</h3>
                        </div>
                        <div class="pt-1.5">
                            <div class="flex flex-wrap items-baseline gap-x-2 gap-y-0.5 mb-2.5">
                                <span class="text-[11px] sm:text-xs text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
                                <span class="text-xs sm:text-sm font-bold text-carpro-red">${formatVND(p.salePrice)}</span>
                            </div>
                            <div class="flex items-center gap-1.5">
                                <button type="button" onclick="addToCart('${p.id}')" class="flex-1 py-1.5 px-2 bg-carpro-red hover:bg-carpro-redDark text-white text-[11px] sm:text-xs font-semibold rounded transition text-center">
                                    <i class="fa-solid fa-cart-plus mr-1"></i>Thêm giỏ
                                </button>
                                <button type="button" onclick="openProductModal('${p.id}')" aria-label="Xem chi tiết" class="py-1.5 px-2.5 bg-gray-100 hover:bg-gray-200 text-gray-700 text-[11px] sm:text-xs font-semibold rounded transition">
                                    Chi tiết
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `;
        }

        function renderCategoryGrid(categoryKey, subFilter = 'all') {
            const container = document.getElementById(`grid-${categoryKey}`);
            if (!container) return;
            const filtered = PRODUCTS.filter(p => p.category === categoryKey && (subFilter === 'all' || p.subCategory === subFilter));
            container.innerHTML = filtered.map(createProductCardHTML).join('');
        }

        function filterCategory(categoryKey, subFilter) {
            renderCategoryGrid(categoryKey, subFilter);
            const tabWrap = document.getElementById(`tabs-${categoryKey}`);
            if (tabWrap) {
                tabWrap.querySelectorAll('.sub-tab').forEach(btn => {
                    const isActive = btn.getAttribute('data-sub') === subFilter;
                    btn.className = isActive
                        ? 'sub-tab px-2.5 py-1 text-xs font-medium rounded border border-carpro-red bg-carpro-red text-white transition'
                        : 'sub-tab px-2.5 py-1 text-xs font-medium rounded border border-gray-200 bg-white text-gray-700 hover:border-carpro-red transition';
                });
            }
        }

        /* ==================== RENDER GALLERY 10 ẢNH THỰC TẾ ==================== */
        function renderGallery() {
            const grid = document.getElementById('galleryGrid');
            if (!grid) return;
            grid.innerHTML = REAL_GALLERY.map(item => `
                <div class="rounded-lg overflow-hidden border border-gray-200 bg-white aspect-square cursor-pointer group" onclick="openLightbox('${item.id}', '${item.title}')">
                    <img
                        src="${getDriveImgUrl(item.id, 600)}"
                        alt="${item.title}"
                        loading="lazy"
                        class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
                        onerror="handleDriveImageError(this, '${item.id}', 'CarPro Auto')"
                    >
                </div>
            `).join('');
        }

        /* ==================== RENDER BÀI VIẾT TIN TỨC ==================== */
        function renderArticles() {
            const grid = document.getElementById('newsGrid');
            if (!grid) return;
            grid.innerHTML = ARTICLES.map(a => `
                <article class="bg-white border border-gray-200 rounded-lg overflow-hidden flex flex-col hover:shadow-md transition cursor-pointer" onclick="openArticleModal('${a.id}')">
                    <div class="aspect-[16/10] bg-gray-100 overflow-hidden">
                        <img
                            src="${getDriveImgUrl(a.driveId, 600)}"
                            alt="${a.title}"
                            loading="lazy"
                            class="w-full h-full object-cover hover:scale-105 transition duration-500"
                            onerror="handleDriveImageError(this, '${a.driveId}', 'Tin Tuc CarPro')"
                        >
                    </div>
                    <div class="p-3.5 flex flex-col flex-1 justify-between">
                        <div>
                            <p class="text-[11px] text-gray-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${a.date}</p>
                            <h3 class="text-sm font-bold text-gray-800 leading-snug mb-2 hover:text-carpro-red transition">${a.title}</h3>
                            <p class="text-xs text-gray-600 leading-relaxed">${a.excerpt}</p>
                        </div>
                        <span class="inline-block mt-3 text-xs font-semibold text-carpro-red">Đọc chi tiết &rsaquo;</span>
                    </div>
                </article>
            `).join('');
        }

        /* ==================== BANNER SLIDER TỰ TRƯỢT 3 GIÂY ==================== */
        let currentSlide = 0;
        const totalSlides = 2;
        let sliderInterval = null;

        function updateSliderUI() {
            const track = document.getElementById('bannerTrack');
            if (track) {
                track.style.transform = `translateX(-${currentSlide * 100}%)`;
            }
            for (let i = 0; i < totalSlides; i++) {
                const dot = document.getElementById(`dot-${i}`);
                if (dot) {
                    dot.className = i === currentSlide
                        ? 'w-6 h-2 rounded-full bg-carpro-red transition-all'
                        : 'w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all';
                }
            }
        }

        function nextSlide() {
            currentSlide = (currentSlide + 1) % totalSlides;
            updateSliderUI();
            resetSliderTimer();
        }

        function prevSlide() {
            currentSlide = (currentSlide - 1 + totalSlides) % totalSlides;
            updateSliderUI();
            resetSliderTimer();
        }

        function goToSlide(index) {
            currentSlide = index;
            updateSliderUI();
            resetSliderTimer();
        }

        function startSliderTimer() {
            sliderInterval = setInterval(() => {
                currentSlide = (currentSlide + 1) % totalSlides;
                updateSliderUI();
            }, 3000); // Tự trượt đúng 3 giây
        }

        function resetSliderTimer() {
            if (sliderInterval) clearInterval(sliderInterval);
            startSliderTimer();
        }

        /* Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner */
        function initBannerTouch() {
            const banner = document.getElementById('heroBanner');
            if (!banner) return;
            let startX = 0;
            banner.addEventListener('touchstart', (e) => {
                startX = e.changedTouches[0].screenX;
            }, { passive: true });
            banner.addEventListener('touchend', (e) => {
                const diff = startX - e.changedTouches[0].screenX;
                if (Math.abs(diff) > 40) {
                    if (diff > 0) nextSlide();
                    else prevSlide();
                }
            }, { passive: true });
        }

        /* ==================== TÌM KIẾM SẢN PHẨM ==================== */
        function handleLiveSearch(query) {
            const dropdown = document.getElementById('searchDropdown');
            const trimmed = query.trim().toLowerCase();
            if (!trimmed) {
                dropdown.classList.add('hidden');
                dropdown.innerHTML = '';
                return;
            }
            const matches = PRODUCTS.filter(p =>
                p.name.toLowerCase().includes(trimmed) ||
                p.subLabel.toLowerCase().includes(trimmed)
            );
            if (matches.length === 0) {
                dropdown.innerHTML = `<div class="p-3 text-xs text-gray-500 text-center">Không tìm thấy sản phẩm phù hợp với "${query}".</div>`;
            } else {
                dropdown.innerHTML = matches.map(p => `
                    <div onclick="openProductModal('${p.id}'); document.getElementById('searchDropdown').classList.add('hidden');" class="flex items-center gap-3 p-2.5 hover:bg-gray-50 cursor-pointer border-b border-gray-100 last:border-0">
                        <img src="${getDriveImgUrl(p.driveId, 160)}" alt="${p.name}" class="w-11 h-11 rounded object-cover border border-gray-200 shrink-0" onerror="handleDriveImageError(this, '${p.driveId}', 'SP')">
                        <div class="min-w-0 flex-1">
                            <p class="text-xs font-semibold text-gray-800 leading-snug">${p.name}</p>
                            <p class="text-xs font-bold text-carpro-red mt-0.5">${formatVND(p.salePrice)}</p>
                        </div>
                    </div>
                `).join('');
            }
            dropdown.classList.remove('hidden');
        }

        function handleSearchSubmit(e) {
            e.preventDefault();
            const val = document.getElementById('searchInput').value;
            handleLiveSearch(val);
        }

        document.addEventListener('click', (e) => {
            const form = document.getElementById('searchForm');
            const dropdown = document.getElementById('searchDropdown');
            if (form && dropdown && !form.contains(e.target) && !dropdown.contains(e.target)) {
                dropdown.classList.add('hidden');
            }
        });

        /* ==================== GIỎ HÀNG ==================== */
        let cart = [];

        function addToCart(productId) {
            const product = PRODUCTS.find(p => p.id === productId);
            if (!product) return;
            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            renderCart();
            showToast(`Đã thêm "${product.name}" vào giỏ hàng.`);
        }

        function updateCartQty(productId, delta) {
            const idx = cart.findIndex(item => item.id === productId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) {
                cart.splice(idx, 1);
            }
            renderCart();
        }

        function renderCart() {
            const badge = document.getElementById('cartCountBadge');
            const container = document.getElementById('cartItemsContainer');
            const totalEl = document.getElementById('cartTotalPrice');

            const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
            const totalAmount = cart.reduce((sum, i) => sum + i.salePrice * i.qty, 0);

            if (badge) badge.textContent = totalQty;
            if (totalEl) totalEl.textContent = formatVND(totalAmount);

            if (!container) return;
            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-12 text-gray-400">
                        <i class="fa-solid fa-cart-shopping text-4xl mb-3 opacity-40"></i>
                        <p class="text-sm">Giỏ hàng của bạn đang trống.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex items-start gap-3 p-2.5 bg-white border border-gray-200 rounded-lg">
                    <img src="${getDriveImgUrl(item.driveId, 160)}" alt="${item.name}" class="w-14 h-14 rounded object-cover border border-gray-100 shrink-0" onerror="handleDriveImageError(this, '${item.driveId}', 'SP')">
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-semibold text-gray-800 leading-snug">${item.name}</p>
                        <p class="text-xs font-bold text-carpro-red mt-1">${formatVND(item.salePrice)}</p>
                        <div class="flex items-center gap-2 mt-2">
                            <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">-</button>
                            <span class="text-xs font-semibold">${item.qty}</span>
                            <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function toggleCartDrawer(open) {
            const overlay = document.getElementById('cartOverlay');
            const drawer = document.getElementById('cartDrawer');
            if (open) {
                overlay.classList.remove('hidden');
                drawer.classList.remove('translate-x-full');
            } else {
                overlay.classList.add('hidden');
                drawer.classList.add('translate-x-full');
            }
        }

        function checkoutFromCart() {
            if (cart.length === 0) {
                showToast('Vui lòng chọn ít nhất 1 sản phẩm trước khi đặt hàng.');
                return;
            }
            const summary = cart.map(i => `${i.name} (x${i.qty})`).join(', ');
            const noteInput = document.getElementById('qNote');
            if (noteInput) {
                noteInput.value = `Đặt mua / lắp đặt: ${summary}`;
            }
            toggleCartDrawer(false);
            document.getElementById('bao-gia').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã chuyển danh sách sản phẩm xuống form xác nhận đặt lịch!');
        }

        /* ==================== MOBILE MENU ==================== */
        function toggleMobileMenu(open) {
            const overlay = document.getElementById('mobileMenuOverlay');
            const drawer = document.getElementById('mobileMenuDrawer');
            if (open) {
                overlay.classList.remove('hidden');
                drawer.classList.remove('-translate-x-full');
            } else {
                overlay.classList.add('hidden');
                drawer.classList.add('-translate-x-full');
            }
        }

        function toggleSubMenu(id) {
            const el = document.getElementById(id);
            if (el) el.classList.toggle('hidden');
        }

        /* ==================== MODAL CHI TIẾT SẢN PHẨM ==================== */
        function openProductModal(productId) {
            const p = PRODUCTS.find(item => item.id === productId);
            if (!p) return;
            const discount = calcDiscount(p.originalPrice, p.salePrice);
            const body = document.getElementById('productModalBody');
            body.innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
                    <div class="relative rounded-lg overflow-hidden border border-gray-200 bg-gray-50 aspect-square">
                        ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
                        <img src="${getDriveImgUrl(p.driveId, 800)}" alt="${p.name}" class="w-full h-full object-cover" onerror="handleDriveImageError(this, '${p.driveId}', '${p.name.slice(0, 16)}')">
                    </div>
                    <div class="space-y-3">
                        <p class="text-xs font-semibold text-carpro-red uppercase">${p.subLabel}</p>
                        <h3 class="text-base sm:text-lg font-bold text-gray-900 leading-snug">${p.name}</h3>
                        <div class="flex items-baseline gap-2.5 py-2 border-y border-gray-100">
                            <span class="text-lg sm:text-xl font-extrabold text-carpro-red">${formatVND(p.salePrice)}</span>
                            <span class="text-xs sm:text-sm text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
                        </div>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${p.desc}</p>
                        <div class="text-xs text-gray-700 space-y-1.5 bg-gray-50 p-3 rounded-lg border border-gray-200">
                            <p><i class="fa-solid fa-shield-halved text-carpro-red mr-1.5"></i><strong>Bảo hành:</strong> ${p.warranty}</p>
                            <p><i class="fa-solid fa-wrench text-carpro-red mr-1.5"></i><strong>Lắp đặt:</strong> Hỗ trợ thi công chuẩn zin tại 126 Bắc Sơn, Cẩm Lệ, Đà Nẵng</p>
                        </div>
                        <div class="flex flex-col sm:flex-row gap-2 pt-2">
                            <button type="button" onclick="addToCart('${p.id}'); closeProductModal();" class="flex-1 py-2.5 px-4 bg-carpro-red hover:bg-carpro-redDark text-white text-xs sm:text-sm font-bold rounded-lg transition">
                                <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ
                            </button>
                            <a href="tel:0772405076" class="flex-1 py-2.5 px-4 bg-carpro-dark hover:bg-black text-white text-xs sm:text-sm font-bold rounded-lg text-center transition">
                                <i class="fa-solid fa-phone mr-1.5"></i>0772.405.076
                            </a>
                        </div>
                    </div>
                </div>
            `;
            const modal = document.getElementById('productModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeProductModal() {
            const modal = document.getElementById('productModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /* ==================== MODAL BÀI VIẾT ==================== */
        function openArticleModal(articleId) {
            const a = ARTICLES.find(item => item.id === articleId);
            if (!a) return;
            document.getElementById('articleModalBody').innerHTML = `
                <p class="text-xs text-gray-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${a.date} • Nội thất ô tô CarPro</p>
                <h3 class="text-lg sm:text-xl font-bold text-gray-900 leading-snug mb-3">${a.title}</h3>
                <div class="rounded-lg overflow-hidden border border-gray-200 mb-4 aspect-[16/9] bg-gray-100">
                    <img src="${getDriveImgUrl(a.driveId, 800)}" alt="${a.title}" class="w-full h-full object-cover" onerror="handleDriveImageError(this, '${a.driveId}', 'CarPro News')">
                </div>
                <p class="text-sm text-gray-700 leading-relaxed mb-4">${a.content}</p>
                <div class="p-3.5 bg-red-50 border border-red-100 rounded-lg text-xs text-gray-700">
                    Quý khách cần tư vấn chi tiết cho dòng xe của mình, vui lòng ghé <strong>126 Bắc Sơn, Cẩm Lệ, Đà Nẵng</strong> hoặc liên hệ Hotline/Zalo <a href="tel:0772405076" class="font-bold text-carpro-red">0772.405.076</a>.
                </div>
            `;
            const modal = document.getElementById('articleModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeArticleModal() {
            const modal = document.getElementById('articleModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /* ==================== LIGHTBOX ẢNH THỰC TẾ ==================== */
        function openLightbox(driveId, caption) {
            const img = document.getElementById('lightboxImg');
            img.removeAttribute('data-retry');
            img.src = getDriveImgUrl(driveId, 1400);
            img.onerror = function () { handleDriveImageError(this, driveId, 'CarPro'); };
            document.getElementById('lightboxCaption').textContent = caption || '';
            const modal = document.getElementById('lightboxModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeLightbox() {
            const modal = document.getElementById('lightboxModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /* ==================== XỬ LÝ FORM BÁO GIÁ ==================== */
        function handleQuoteSubmit(e) {
            e.preventDefault();
            const name = document.getElementById('qName').value.trim();
            const phone = document.getElementById('qPhone').value.trim();
            const car = document.getElementById('qCar').value.trim();
            showToast(`Cảm ơn ${name}! CarPro đã nhận yêu cầu báo giá cho xe ${car} và sẽ gọi lại số ${phone}.`);
            e.target.reset();
        }

        /* ==================== TOAST THÔNG BÁO ==================== */
        function showToast(message) {
            const container = document.getElementById('toastContainer');
            const toast = document.createElement('div');
            toast.className = 'pointer-events-auto bg-carpro-dark text-white text-xs sm:text-sm px-4 py-3 rounded-lg shadow-xl border-l-4 border-carpro-red flex items-center gap-2.5 transition-all';
            toast.innerHTML = `<i class="fa-solid fa-circle-check text-green-400 shrink-0"></i><span>${message}</span>`;
            container.appendChild(toast);
            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transform = 'translateX(20px)';
                setTimeout(() => toast.remove(), 300);
            }, 3500);
        }

        /* ==================== KHỞI TẠO TRANG ==================== */
        window.addEventListener('DOMContentLoaded', () => {
            renderCategoryGrid('man-hinh-am-thanh');
            renderCategoryGrid('camera-an-toan');
            renderCategoryGrid('noi-that-tien-nghi');
            renderCategoryGrid('do-den-ngoai-that');
            renderGallery();
            renderArticles();
            renderCart();
            updateSliderUI();
            startSliderTimer();
            initBannerTouch();
        });
    </script>
</body>
</html>
