<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Vận tải Văn Thành Đà Nẵng | Thuê Xe Tải Chở Đồ & Chuyển Trọ Trọn Gói - vantaivanthanh.com</title>
    <meta name="description" content="Vận tải Văn Thành Đà Nẵng - Chuyên cho thuê xe tải chở đồ 500kg - 2 tấn, chuyển trọ trọn gói A-Z, chuyển phòng trọ sinh viên giá rẻ, chuyển nhà chung cư, văn phòng, bốc xếp tháo lắp. Hotline: 0774.602.973.">
    <meta name="keywords" content="vận tải văn thành, thuê xe tải đà nẵng, chuyển trọ trọn gói đà nẵng, chuyển phòng trọ sinh viên đà nẵng, chuyển nhà đà nẵng, vantaivanthanh.com">

    <!-- Ảnh thumbnail là logo trang web khi chia sẻ link qua Zalo, Facebook, Messenger -->
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/127psg5L344i7ulGGCGIDXZ_f7-y6ksZA=w512">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://vantaivanthanh.com/">
    <meta property="og:title" content="Vận tải Văn Thành Đà Nẵng - Thuê Xe Tải & Chuyển Nhà Trọn Gói">
    <meta property="og:description" content="Dịch vụ vận chuyển uy tín tại Đà Nẵng: Xe tải 500kg - 2 tấn, chuyển trọ sinh viên giá rẻ, chuyển nhà chung cư, bốc xếp tháo lắp. Hotline/Zalo: 0774.602.973.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/127psg5L344i7ulGGCGIDXZ_f7-y6ksZA=w1000">
    <meta property="og:image:width" content="1000">
    <meta property="og:image:height" content="1000">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Vận tải Văn Thành Đà Nẵng - vantaivanthanh.com">
    <meta name="twitter:description" content="Thuê xe tải chở đồ & chuyển nhà trọn gói giá rẻ tại Đà Nẵng. Hotline: 0774.602.973.">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/127psg5L344i7ulGGCGIDXZ_f7-y6ksZA=w1000">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Font Inter chuẩn giao diện hiện đại & Flatsome -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        // Bảng màu đồng bộ theo tông xanh dương đậm & cam đỏ vận tải của logo
                        brand: {
                            primary: '#0B3C78',
                            dark: '#072752',
                            light: '#1655A3',
                            accent: '#E85A19',
                            accentHover: '#CC480E',
                            soft: '#F0F5FB'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Chống tràn viền tuyệt đối và đảm bảo không lệch phải trên mọi thiết bị */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            max-width: 100%;
            overflow-x: hidden;
            margin: 0;
            padding: 0;
            font-family: 'Inter', sans-serif;
            background-color: #F7F9FC;
            color: #1E293B;
            scroll-behavior: smooth;
        }

        /* Chiều ngang chuẩn 98% màn hình trên máy tính, gọn gàng trên điện thoại */
        .site-container {
            width: 96%;
            max-width: 96%;
            margin-left: auto;
            margin-right: auto;
        }
        @media (min-width: 1024px) {
            .site-container {
                width: 98%;
                max-width: 98%;
            }
        }

        /* =========================================================
           BANNER TỰ TRƯỢT CHUẨN KÍCH THƯỚC
           - Điện thoại: tỷ lệ 300 x 250 px
           - Máy tính: tỷ lệ 1920 x 1000 px
        ========================================================= */
        .hero-slider-wrap {
            position: relative;
            width: 100%;
            overflow: hidden;
            border-radius: 10px;
            background-color: #072752;
            aspect-ratio: 300 / 250;
        }
        @media (min-width: 768px) {
            .hero-slider-wrap {
                aspect-ratio: 1920 / 1000;
            }
        }

        .hero-slider-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .hero-slide {
            position: relative;
            min-width: 100%;
            width: 100%;
            height: 100%;
            flex-shrink: 0;
            overflow: hidden;
        }

        /* Nền đậm giúp đọc chữ cực rõ trên cả ảnh sáng & tối */
        .hero-overlay {
            position: absolute;
            inset: 0;
            background: linear-gradient(105deg, rgba(6, 24, 54, 0.90) 0%, rgba(11, 46, 94, 0.80) 58%, rgba(7, 30, 66, 0.72) 100%);
        }

        /* Vùng an toàn chứa chữ: cách xa viền banner ở cả mobile (300x250) và desktop (1920x1000) */
        .hero-safe-content {
            position: relative;
            z-index: 10;
            width: 100%;
            height: 100%;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px 30px;
        }
        @media (min-width: 768px) {
            .hero-safe-content {
                padding: 48px 96px;
            }
        }
        @media (min-width: 1280px) {
            .hero-safe-content {
                padding: 64px 140px;
            }
        }

        /* =========================================================
           MENU DANH MỤC CHUẨN FLATSOME (1 HÀNG DUY NHẤT TRÊN PC)
        ========================================================= */
        .nav-dropdown {
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
        }
        .nav-item-group:hover .nav-dropdown,
        .nav-item-group:focus-within .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        /* Tiêu đề section kiểu Flatsome (gạch giữa 2 bên) */
        .flatsome-section-title {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            margin-bottom: 18px;
        }
        .flatsome-section-title::before,
        .flatsome-section-title::after {
            content: "";
            flex: 1;
            height: 1px;
            background-color: #CBD5E1;
        }
        .flatsome-section-title h2 {
            font-size: 15px;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.03em;
            color: #0B3C78;
            text-align: center;
            white-space: nowrap;
        }
        @media (min-width: 768px) {
            .flatsome-section-title h2 {
                font-size: 17px;
            }
        }

        /* Thẻ sản phẩm/dịch vụ chuẩn Flatsome */
        .flatsome-product-card {
            background: #FFFFFF;
            border: 1px solid #E2E8F0;
            border-radius: 8px;
            overflow: hidden;
            transition: box-shadow 0.2s ease, transform 0.2s ease;
            display: flex;
            flex-direction: column;
        }
        .flatsome-product-card:hover {
            box-shadow: 0 8px 20px rgba(11, 60, 120, 0.10);
            transform: translateY(-2px);
        }

        /* Badge % giảm giá góc trái bên trên chuẩn Flatsome */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            background-color: #E85A19;
            color: #FFFFFF;
            font-size: 11px;
            font-weight: 700;
            line-height: 1;
            padding: 6px 7px;
            border-radius: 9999px;
            min-width: 38px;
            text-align: center;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2);
        }

        /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
        @keyframes pulseRing {
            0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(232, 90, 25, 0.65); }
            70% { transform: scale(1); box-shadow: 0 0 0 10px rgba(232, 90, 25, 0); }
            100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(232, 90, 25, 0); }
        }
        .hotline-pulse {
            animation: pulseRing 2s infinite;
        }

        /* Ẩn thanh cuộn phụ cho thanh lọc danh mục mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="antialiased">

    <!-- =========================================================
         HEADER CHUẨN FLATSOME:
         - HÀNG TRÊN: Logo (nhỏ gọn) + Ô tìm kiếm + Giỏ hàng (KHÔNG có nút Gọi ngay)
         - HÀNG DƯỚI: Thanh danh mục viết liền 1 hàng chữ nhỏ trên PC
    ========================================================= -->
    <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200 w-full">
        <!-- HÀNG TRÊN: Logo, Tìm kiếm, Giỏ hàng -->
        <div class="site-container py-2.5 flex items-center justify-between gap-2 sm:gap-4">
            <!-- Nút Menu Mobile + Logo gọn nhỏ -->
            <div class="flex items-center gap-2 shrink-0">
                <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục"
                    class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-brand-primary hover:bg-brand-soft transition">
                    <i class="fa-solid fa-bars text-base"></i>
                </button>

                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
                    <img src="https://lh3.googleusercontent.com/d/127psg5L344i7ulGGCGIDXZ_f7-y6ksZA=w400"
                         data-gid="127psg5L344i7ulGGCGIDXZ_f7-y6ksZA"
                         alt="Logo Vận tải Văn Thành"
                         onerror="handleDriveImgError(this, 'Vận tải Văn Thành')"
                         class="h-9 sm:h-11 w-auto max-w-[110px] sm:max-w-[130px] object-contain rounded">
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-[13px] md:text-[14px] font-extrabold text-brand-primary tracking-tight uppercase">Vận Tải Văn Thành</span>
                        <span class="text-[10px] font-medium text-slate-500">vantaivanthanh.com • Đà Nẵng</span>
                    </div>
                </a>
            </div>

            <!-- Ô Tìm Kiếm (Nằm giữa hàng trên) -->
            <form id="headerSearchForm" class="flex-1 max-w-xl mx-1 sm:mx-4">
                <div class="relative flex items-center w-full">
                    <input id="searchInput" type="text"
                           placeholder="Tìm dịch vụ xe tải, chuyển trọ, bốc xếp..."
                           class="w-full h-9 sm:h-10 pl-3.5 pr-10 text-[12px] sm:text-[13px] bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand-primary focus:bg-white transition">
                    <button type="submit" aria-label="Tìm kiếm"
                            class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-brand-primary text-white hover:bg-brand-dark flex items-center justify-center transition">
                        <i class="fa-solid fa-magnifying-glass text-xs"></i>
                    </button>
                </div>
            </form>

            <!-- Giỏ Hàng / Giỏ Đặt Xe (Bên phải hàng trên) -->
            <div class="flex items-center shrink-0">
                <button id="openCartBtn" type="button"
                        class="relative inline-flex items-center gap-2 px-2.5 sm:px-3.5 h-9 sm:h-10 rounded-full border border-brand-primary/25 bg-brand-soft text-brand-primary hover:bg-brand-primary hover:text-white transition">
                    <i class="fa-solid fa-cart-shopping text-sm"></i>
                    <span class="hidden md:inline text-[12px] font-semibold whitespace-nowrap">Giỏ đặt xe</span>
                    <span id="cartCountBadge"
                          class="inline-flex items-center justify-center min-w-[19px] h-[19px] px-1 text-[10px] font-bold rounded-full bg-brand-accent text-white">0</span>
                </button>
            </div>
        </div>

        <!-- HÀNG DƯỚI: Thanh Danh Mục (Viết liền 1 hàng gọn đẹp trên PC, không xuống dòng) -->
        <nav class="hidden lg:block bg-brand-primary text-white border-t border-brand-dark/30">
            <div class="site-container">
                <ul class="flex items-center justify-center gap-1 xl:gap-3 py-0 m-0 list-none">
                    <li class="shrink-0">
                        <a href="#trang-chu"
                           class="block px-3 xl:px-4 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark transition rounded-t">
                            TRANG CHỦ
                        </a>
                    </li>

                    <!-- Danh mục DỊCH VỤ với menu xổ xuống -->
                    <li class="relative nav-item-group shrink-0">
                        <a href="#dich-vu"
                           class="flex items-center gap-1.5 px-3 xl:px-4 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark transition rounded-t">
                            <span>DỊCH VỤ</span>
                            <i class="fa-solid fa-chevron-down text-[10px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown absolute left-0 top-full w-72 bg-white text-slate-800 shadow-xl rounded-b-lg border border-slate-200 py-1.5 z-50">
                            <a href="#dich-vu" onclick="filterServices('xe-tai')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand-primary transition">Thuê xe tải chở đồ</a>
                            <a href="#dich-vu" onclick="filterServices('chuyen-tro-az')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand-primary transition">Chuyển trọ trọn gói (A-Z)</a>
                            <a href="#dich-vu" onclick="filterServices('sinh-vien')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand-primary transition">Chuyển phòng trọ sinh viên (Giá rẻ)</a>
                            <a href="#dich-vu" onclick="filterServices('chuyen-nha')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand-primary transition">Chuyển nhà / Căn hộ chung cư</a>
                            <a href="#dich-vu" onclick="filterServices('van-phong')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand-primary transition">Chuyển văn phòng nhỏ</a>
                            <a href="#dich-vu" onclick="filterServices('boc-xep')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand-primary transition">Dịch vụ bốc xếp / Tháo lắp nội thất</a>
                        </div>
                    </li>

                    <!-- Danh mục BẢNG GIÁ với menu xổ xuống -->
                    <li class="relative nav-item-group shrink-0">
                        <a href="#bang-gia"
                           class="flex items-center gap-1.5 px-3 xl:px-4 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark transition rounded-t">
                            <span>BẢNG GIÁ</span>
                            <i class="fa-solid fa-chevron-down text-[10px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown absolute left-0 top-full w-80 bg-white text-slate-800 shadow-xl rounded-b-lg border border-slate-200 py-1.5 z-50">
                            <a href="#bang-gia" onclick="switchPriceTab('tab-tai-trong')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand-primary transition">Bảng giá thuê xe theo tải trọng (500kg - 2 tấn)</a>
                            <a href="#bang-gia" onclick="switchPriceTab('tab-chuyen-tro')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand-primary transition">Bảng giá gói chuyển trọ trọn gói</a>
                            <a href="#bang-gia" onclick="switchPriceTab('tab-phu-phi')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand-primary transition">Phụ phí (phí chờ, đi tỉnh, bưng bê lên lầu)</a>
                        </div>
                    </li>

                    <li class="shrink-0">
                        <a href="#quy-trinh"
                           class="block px-3 xl:px-4 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark transition rounded-t">
                            QUY TRÌNH
                        </a>
                    </li>

                    <li class="shrink-0">
                        <a href="#tin-tuc"
                           class="block px-3 xl:px-4 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark transition rounded-t">
                            TIN TỨC
                        </a>
                    </li>

                    <li class="shrink-0">
                        <a href="#lien-he"
                           class="block px-3 xl:px-4 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark transition rounded-t">
                            LIÊN HỆ
                        </a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- THANH DANH MỤC NHANH DÀNH CHO ĐIỆN THOẠI (Hiển thị gọn đẹp, không tràn viền) -->
        <div class="lg:hidden bg-brand-primary text-white border-t border-brand-dark/30">
            <div class="site-container flex items-center gap-1 overflow-x-auto no-scrollbar py-1.5">
                <a href="#trang-chu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-dark">Trang chủ</a>
                <a href="#dich-vu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-dark">Dịch vụ</a>
                <a href="#bang-gia" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-dark">Bảng giá</a>
                <a href="#quy-trinh" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-dark">Quy trình</a>
                <a href="#tin-tuc" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-dark">Tin tức</a>
                <a href="#lien-he" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-dark">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- DRAWER MENU MOBILE (Mở rộng đầy đủ danh mục con trên điện thoại) -->
    <div id="mobileDrawerOverlay" class="fixed inset-0 bg-slate-900/50 z-50 hidden transition-opacity"></div>
    <aside id="mobileDrawer" class="fixed top-0 left-0 h-full w-[82%] max-w-[320px] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 bg-brand-primary text-white">
            <div class="flex items-center gap-2">
                <img src="https://lh3.googleusercontent.com/d/127psg5L344i7ulGGCGIDXZ_f7-y6ksZA=w200"
                     data-gid="127psg5L344i7ulGGCGIDXZ_f7-y6ksZA"
                     alt="Logo"
                     onerror="handleDriveImgError(this, 'Logo')"
                     class="h-8 w-auto bg-white rounded p-0.5 object-contain">
                <span class="text-[13px] font-bold uppercase">Vận tải Văn Thành</span>
            </div>
            <button id="closeMobileMenuBtn" type="button" class="w-8 h-8 rounded-full hover:bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark text-base"></i>
            </button>
        </div>

        <div class="flex-1 overflow-y-auto p-4 space-y-1 text-[13px]">
            <a href="#trang-chu" onclick="closeMobileMenu()" class="block py-2.5 px-3 font-semibold text-brand-primary rounded-lg hover:bg-brand-soft">TRANG CHỦ</a>

            <div class="border-t border-slate-100 pt-1">
                <a href="#dich-vu" onclick="closeMobileMenu()" class="block py-2 px-3 font-semibold text-brand-primary">DỊCH VỤ</a>
                <div class="pl-5 space-y-1 pb-2 text-[12.5px] text-slate-600">
                    <a href="#dich-vu" onclick="filterServices('xe-tai'); closeMobileMenu();" class="block py-1.5 hover:text-brand-accent">• Thuê xe tải chở đồ</a>
                    <a href="#dich-vu" onclick="filterServices('chuyen-tro-az'); closeMobileMenu();" class="block py-1.5 hover:text-brand-accent">• Chuyển trọ trọn gói (A-Z)</a>
                    <a href="#dich-vu" onclick="filterServices('sinh-vien'); closeMobileMenu();" class="block py-1.5 hover:text-brand-accent">• Chuyển phòng trọ sinh viên (Giá rẻ)</a>
                    <a href="#dich-vu" onclick="filterServices('chuyen-nha'); closeMobileMenu();" class="block py-1.5 hover:text-brand-accent">• Chuyển nhà / Căn hộ chung cư</a>
                    <a href="#dich-vu" onclick="filterServices('van-phong'); closeMobileMenu();" class="block py-1.5 hover:text-brand-accent">• Chuyển văn phòng nhỏ</a>
                    <a href="#dich-vu" onclick="filterServices('boc-xep'); closeMobileMenu();" class="block py-1.5 hover:text-brand-accent">• Bốc xếp / Tháo lắp nội thất</a>
                </div>
            </div>

            <div class="border-t border-slate-100 pt-1">
                <a href="#bang-gia" onclick="closeMobileMenu()" class="block py-2 px-3 font-semibold text-brand-primary">BẢNG GIÁ</a>
                <div class="pl-5 space-y-1 pb-2 text-[12.5px] text-slate-600">
                    <a href="#bang-gia" onclick="switchPriceTab('tab-tai-trong'); closeMobileMenu();" class="block py-1.5 hover:text-brand-accent">• Giá thuê xe theo tải trọng</a>
                    <a href="#bang-gia" onclick="switchPriceTab('tab-chuyen-tro'); closeMobileMenu();" class="block py-1.5 hover:text-brand-accent">• Giá gói chuyển trọ trọn gói</a>
                    <a href="#bang-gia" onclick="switchPriceTab('tab-phu-phi'); closeMobileMenu();" class="block py-1.5 hover:text-brand-accent">• Phụ phí (chờ, đi tỉnh, lên lầu)</a>
                </div>
            </div>

            <a href="#quy-trinh" onclick="closeMobileMenu()" class="block py-2.5 px-3 font-semibold text-brand-primary border-t border-slate-100 hover:bg-brand-soft">QUY TRÌNH ĐẶT XE</a>
            <a href="#tin-tuc" onclick="closeMobileMenu()" class="block py-2.5 px-3 font-semibold text-brand-primary border-t border-slate-100 hover:bg-brand-soft">TIN TỨC</a>
            <a href="#lien-he" onclick="closeMobileMenu()" class="block py-2.5 px-3 font-semibold text-brand-primary border-t border-slate-100 hover:bg-brand-soft">LIÊN HỆ & BÁO GIÁ</a>
        </div>

        <div class="p-4 bg-slate-50 border-t border-slate-200 text-[12px] text-slate-600 space-y-1">
            <p class="font-semibold text-brand-primary">Vận tải Văn Thành Đà Nẵng</p>
            <p><i class="fa-solid fa-phone text-brand-accent mr-1.5"></i>0774.602.973</p>
            <p><i class="fa-solid fa-globe text-brand-primary mr-1.5"></i>vantaivanthanh.com</p>
        </div>
    </aside>

    <!-- =========================================================
         NỘI DUNG CHÍNH TRANG CHỦ (Chiều ngang 98% trên máy tính)
    ========================================================= -->
    <main id="trang-chu" class="site-container py-3 sm:py-4 space-y-8 sm:space-y-10">

        <!-- =====================================================
             SECTION 1: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY)
             - Tỷ lệ PC: 1920 x 1000 px | Tỷ lệ Mobile: 300 x 250 px
             - Nền đậm đọc rõ chữ, chữ cách xa viền, không mất chữ
        ====================================================== -->
        <section aria-label="Banner giới thiệu dịch vụ">
            <div id="heroSlider" class="hero-slider-wrap shadow-md">
                <div id="heroTrack" class="hero-slider-track">
                    <!-- BANNER 1 -->
                    <div class="hero-slide">
                        <img src="https://lh3.googleusercontent.com/d/1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I=w1600"
                             data-gid="1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
                             alt="Thuê xe tải chở đồ Đà Nẵng - Vận tải Văn Thành"
                             onerror="handleDriveImgError(this, 'Vận tải Văn Thành Đà Nẵng')"
                             class="absolute inset-0 w-full h-full object-cover object-center">
                        <div class="hero-overlay"></div>
                        <div class="hero-safe-content">
                            <div class="w-full max-w-3xl text-center text-white space-y-2 sm:space-y-4 md:space-y-5 px-2 sm:px-6">
                                <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-[0.15em] text-amber-300">
                                    VẬN TẢI VĂN THÀNH • ĐÀ NẴNG
                                </p>
                                <h1 class="text-[16px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-snug tracking-tight drop-shadow">
                                    THUÊ XE TẢI CHỞ ĐỒ &amp; CHUYỂN NHÀ TRỌN GÓI
                                </h1>
                                <p class="text-[11px] sm:text-sm md:text-lg text-slate-100/95 leading-relaxed max-w-2xl mx-auto">
                                    Đa dạng xe tải 500kg – 1 tấn – 1.5 tấn – 2 tấn. Phục vụ 24/7 tại Đà Nẵng và đi tỉnh, cam kết giá trọn gói minh bạch.
                                </p>
                                <div class="pt-1 sm:pt-2 flex items-center justify-center gap-2 sm:gap-4 flex-wrap">
                                    <a href="#form-bao-gia"
                                       class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-[11px] sm:text-sm md:text-base font-bold shadow-lg transition">
                                        <span>Nhận báo giá ngay</span>
                                        <i class="fa-solid fa-arrow-right text-[10px] sm:text-xs"></i>
                                    </a>
                                    <a href="#bang-gia"
                                       class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-sm md:text-base font-semibold backdrop-blur-sm transition">
                                        <span>Xem bảng giá</span>
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- BANNER 2 -->
                    <div class="hero-slide">
                        <img src="https://lh3.googleusercontent.com/d/1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0=w1600"
                             data-gid="1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0"
                             alt="Chuyển trọ trọn gói A-Z sinh viên Đà Nẵng"
                             onerror="handleDriveImgError(this, 'Chuyển Trọ Trọn Gói A-Z')"
                             class="absolute inset-0 w-full h-full object-cover object-center">
                        <div class="hero-overlay"></div>
                        <div class="hero-safe-content">
                            <div class="w-full max-w-3xl text-center text-white space-y-2 sm:space-y-4 md:space-y-5 px-2 sm:px-6">
                                <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-[0.15em] text-amber-300">
                                    CHUYỂN TRỌ A-Z • BỐC XẾP &amp; THÁO LẮP
                                </p>
                                <h2 class="text-[16px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-snug tracking-tight drop-shadow">
                                    CHUYỂN PHÒNG TRỌ SINH VIÊN GIÁ RẺ ĐÀ NẴNG
                                </h2>
                                <p class="text-[11px] sm:text-sm md:text-lg text-slate-100/95 leading-relaxed max-w-2xl mx-auto">
                                    Hỗ trợ đóng gói, tháo lắp nội thất, bốc xếp cẩn thận lên xuống lầu. Giảm ngay 20% cho sinh viên đặt lịch sớm.
                                </p>
                                <div class="pt-1 sm:pt-2 flex items-center justify-center gap-2 sm:gap-4 flex-wrap">
                                    <a href="tel:0774602973"
                                       class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-[11px] sm:text-sm md:text-base font-bold shadow-lg transition">
                                        <i class="fa-solid fa-phone text-[10px] sm:text-xs"></i>
                                        <span>Hotline: 0774.602.973</span>
                                    </a>
                                    <a href="#dich-vu"
                                       class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-sm md:text-base font-semibold backdrop-blur-sm transition">
                                        <span>Xem các dịch vụ</span>
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Nút điều hướng Trái / Phải trên Banner -->
                <button id="prevSlideBtn" type="button" aria-label="Banner trước"
                        class="absolute left-2 sm:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
                </button>
                <button id="nextSlideBtn" type="button" aria-label="Banner tiếp theo"
                        class="absolute right-2 sm:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
                </button>

                <!-- Dấu chấm chỉ báo Slide -->
                <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" class="slider-dot w-5 sm:w-6 h-1.5 sm:h-2 rounded-full bg-brand-accent transition-all" data-index="0" aria-label="Slide 1"></button>
                    <button type="button" class="slider-dot w-2 h-1.5 sm:h-2 rounded-full bg-white/55 hover:bg-white transition-all" data-index="1" aria-label="Slide 2"></button>
                </div>
            </div>
        </section>

        <!-- =====================================================
             SECTION 2: DANH MỤC DỊCH VỤ CHÍNH (Chữ nhỏ gọn chuẩn Flatsome)
        ====================================================== -->
        <section aria-label="Danh mục dịch vụ vận tải">
            <div class="flatsome-section-title">
                <h2>Danh Mục Dịch Vụ</h2>
            </div>

            <!-- Lưới 6 danh mục thực tế với ảnh thật từ Google Drive -->
            <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-2.5 sm:gap-3.5">
                <button type="button" onclick="filterServices('xe-tai', true)"
                        class="group text-left bg-white border border-slate-200 rounded-lg overflow-hidden hover:border-brand-primary hover:shadow-md transition">
                    <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                        <img src="https://lh3.googleusercontent.com/d/1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I=w600"
                             data-gid="1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
                             alt="Thuê xe tải chở đồ"
                             onerror="handleDriveImgError(this, 'Thuê xe tải')"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="p-2 sm:p-2.5 text-center">
                        <h3 class="text-[11.5px] sm:text-[12.5px] font-bold text-slate-800 group-hover:text-brand-primary leading-snug">Thuê xe tải chở đồ</h3>
                    </div>
                </button>

                <button type="button" onclick="filterServices('chuyen-tro-az', true)"
                        class="group text-left bg-white border border-slate-200 rounded-lg overflow-hidden hover:border-brand-primary hover:shadow-md transition">
                    <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                        <img src="https://lh3.googleusercontent.com/d/1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0=w600"
                             data-gid="1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0"
                             alt="Chuyển trọ trọn gói A-Z"
                             onerror="handleDriveImgError(this, 'Chuyển trọ A-Z')"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="p-2 sm:p-2.5 text-center">
                        <h3 class="text-[11.5px] sm:text-[12.5px] font-bold text-slate-800 group-hover:text-brand-primary leading-snug">Chuyển trọ trọn gói (A-Z)</h3>
                    </div>
                </button>

                <button type="button" onclick="filterServices('sinh-vien', true)"
                        class="group text-left bg-white border border-slate-200 rounded-lg overflow-hidden hover:border-brand-primary hover:shadow-md transition">
                    <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                        <img src="https://lh3.googleusercontent.com/d/1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt=w600"
                             data-gid="1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt"
                             alt="Chuyển phòng trọ sinh viên giá rẻ"
                             onerror="handleDriveImgError(this, 'Chuyển trọ sinh viên')"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="p-2 sm:p-2.5 text-center">
                        <h3 class="text-[11.5px] sm:text-[12.5px] font-bold text-slate-800 group-hover:text-brand-primary leading-snug">Chuyển phòng trọ sinh viên</h3>
                    </div>
                </button>

                <button type="button" onclick="filterServices('chuyen-nha', true)"
                        class="group text-left bg-white border border-slate-200 rounded-lg overflow-hidden hover:border-brand-primary hover:shadow-md transition">
                    <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                        <img src="https://lh3.googleusercontent.com/d/1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n=w600"
                             data-gid="1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n"
                             alt="Chuyển nhà căn hộ chung cư"
                             onerror="handleDriveImgError(this, 'Chuyển nhà chung cư')"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="p-2 sm:p-2.5 text-center">
                        <h3 class="text-[11.5px] sm:text-[12.5px] font-bold text-slate-800 group-hover:text-brand-primary leading-snug">Chuyển nhà / Chung cư</h3>
                    </div>
                </button>

                <button type="button" onclick="filterServices('van-phong', true)"
                        class="group text-left bg-white border border-slate-200 rounded-lg overflow-hidden hover:border-brand-primary hover:shadow-md transition">
                    <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                        <img src="https://lh3.googleusercontent.com/d/14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN=w600"
                             data-gid="14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN"
                             alt="Chuyển văn phòng nhỏ"
                             onerror="handleDriveImgError(this, 'Chuyển văn phòng')"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="p-2 sm:p-2.5 text-center">
                        <h3 class="text-[11.5px] sm:text-[12.5px] font-bold text-slate-800 group-hover:text-brand-primary leading-snug">Chuyển văn phòng nhỏ</h3>
                    </div>
                </button>

                <button type="button" onclick="filterServices('boc-xep', true)"
                        class="group text-left bg-white border border-slate-200 rounded-lg overflow-hidden hover:border-brand-primary hover:shadow-md transition">
                    <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                        <img src="https://lh3.googleusercontent.com/d/1WmhFO-N9owwlmwGlJu7yyVgqdJyw8k3D=w600"
                             data-gid="1WmhFO-N9owwlmwGlJu7yyVgqdJyw8k3D"
                             alt="Dịch vụ bốc xếp tháo lắp nội thất"
                             onerror="handleDriveImgError(this, 'Bốc xếp tháo lắp')"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="p-2 sm:p-2.5 text-center">
                        <h3 class="text-[11.5px] sm:text-[12.5px] font-bold text-slate-800 group-hover:text-brand-primary leading-snug">Bốc xếp / Tháo lắp nội thất</h3>
                    </div>
                </button>
            </div>
        </section>

        <!-- =====================================================
             SECTION 3: GÓI DỊCH VỤ NỔI BẬT (CHUẨN FLATSOME)
             - 2 cột trên điện thoại, 4 cột trên máy tính
             - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn/thiếu chữ
             - % giảm giá ở góc trái bên trên, giá gốc gạch ngang + giá ưu đãi
        ====================================================== -->
        <section id="dich-vu" aria-label="Gói dịch vụ vận tải và chuyển nhà">
            <div class="flatsome-section-title">
                <h2>Gói Dịch Vụ Vận Chuyển</h2>
            </div>

            <!-- Thanh lọc danh mục dịch vụ gọn gàng -->
            <div class="flex items-center justify-start sm:justify-center gap-1.5 sm:gap-2 overflow-x-auto no-scrollbar pb-3 mb-2">
                <button type="button" data-cat="all" onclick="filterServices('all')"
                        class="cat-filter-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap bg-brand-primary text-white border border-brand-primary transition">
                    Tất cả dịch vụ
                </button>
                <button type="button" data-cat="xe-tai" onclick="filterServices('xe-tai')"
                        class="cat-filter-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">
                    Thuê xe tải
                </button>
                <button type="button" data-cat="chuyen-tro-az" onclick="filterServices('chuyen-tro-az')"
                        class="cat-filter-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">
                    Chuyển trọ A-Z
                </button>
                <button type="button" data-cat="sinh-vien" onclick="filterServices('sinh-vien')"
                        class="cat-filter-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">
                    Trọ sinh viên
                </button>
                <button type="button" data-cat="chuyen-nha" onclick="filterServices('chuyen-nha')"
                        class="cat-filter-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">
                    Nhà / Chung cư
                </button>
                <button type="button" data-cat="van-phong" onclick="filterServices('van-phong')"
                        class="cat-filter-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">
                    Văn phòng nhỏ
                </button>
                <button type="button" data-cat="boc-xep" onclick="filterServices('boc-xep')"
                        class="cat-filter-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">
                    Bốc xếp &amp; Tháo lắp
                </button>
            </div>

            <!-- Thông báo kết quả tìm kiếm (nếu có) -->
            <div id="searchStatus" class="hidden mb-3 px-3 py-2 rounded-lg bg-brand-soft border border-brand-primary/20 text-[12.5px] text-brand-primary flex items-center justify-between">
                <span id="searchStatusText"></span>
                <button type="button" onclick="resetSearch()" class="font-bold underline ml-2">Xem tất cả</button>
            </div>

            <!-- Lưới sản phẩm dịch vụ: 2 cột trên điện thoại, 3 cột tablet, 4 cột PC -->
            <div id="serviceGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
                <!-- Được render động bằng JavaScript để đồng bộ tìm kiếm, lọc và giỏ hàng -->
            </div>
        </section>

        <!-- =====================================================
             SECTION 4: BẢNG GIÁ MINH BẠCH (3 PHẦN THEO YÊU CẦU)
        ====================================================== -->
        <section id="bang-gia" aria-label="Bảng giá dịch vụ vận tải Văn Thành">
            <div class="flatsome-section-title">
                <h2>Bảng Giá Dịch Vụ Đà Nẵng</h2>
            </div>

            <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
                <!-- Các Tab Bảng Giá -->
                <div class="flex flex-wrap border-b border-slate-200 bg-slate-50">
                    <button type="button" onclick="switchPriceTab('tab-tai-trong')" data-ptab="tab-tai-trong"
                            class="price-tab-btn flex-1 min-w-[140px] px-3 py-3 text-[12px] sm:text-[13px] font-bold text-brand-primary border-b-2 border-brand-primary bg-white transition">
                        Thuê xe theo tải trọng
                    </button>
                    <button type="button" onclick="switchPriceTab('tab-chuyen-tro')" data-ptab="tab-chuyen-tro"
                            class="price-tab-btn flex-1 min-w-[140px] px-3 py-3 text-[12px] sm:text-[13px] font-semibold text-slate-600 border-b-2 border-transparent hover:text-brand-primary transition">
                        Gói chuyển trọ trọn gói
                    </button>
                    <button type="button" onclick="switchPriceTab('tab-phu-phi')" data-ptab="tab-phu-phi"
                            class="price-tab-btn flex-1 min-w-[140px] px-3 py-3 text-[12px] sm:text-[13px] font-semibold text-slate-600 border-b-2 border-transparent hover:text-brand-primary transition">
                        Phụ phí (Chờ, Tỉnh, Lầu)
                    </button>
                </div>

                <!-- Tab 1: Bảng giá thuê xe theo tải trọng -->
                <div id="tab-tai-trong" class="price-tab-panel p-3 sm:p-5">
                    <p class="text-[12.5px] sm:text-[13px] text-slate-600 mb-3">
                        Bảng giá tham khảo cước thuê xe tải chở hàng, chuyển đồ nội thành TP. Đà Nẵng (chưa bao gồm bốc xếp 2 đầu):
                    </p>
                    <div class="overflow-x-auto rounded-lg border border-slate-200">
                        <table class="w-full text-left border-collapse min-w-[540px]">
                            <thead>
                                <tr class="bg-brand-primary text-white text-[12px] sm:text-[13px]">
                                    <th class="py-2.5 px-3 font-semibold">Loại tải trọng xe</th>
                                    <th class="py-2.5 px-3 font-semibold">Kích thước thùng (D×R×C)</th>
                                    <th class="py-2.5 px-3 font-semibold">Giá mở cửa (4km đầu)</th>
                                    <th class="py-2.5 px-3 font-semibold">Từ km thứ 5</th>
                                    <th class="py-2.5 px-3 font-semibold">Chuyến nội thành</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-slate-200 text-[12px] sm:text-[13px]">
                                <tr class="hover:bg-brand-soft/50">
                                    <td class="py-2.5 px-3 font-bold text-brand-primary">Xe tải 500kg</td>
                                    <td class="py-2.5 px-3 text-slate-600">2.0m × 1.3m × 1.3m</td>
                                    <td class="py-2.5 px-3 font-bold text-brand-accent">220.000₫</td>
                                    <td class="py-2.5 px-3">12.000₫ / km</td>
                                    <td class="py-2.5 px-3 font-semibold">Từ 250.000₫</td>
                                </tr>
                                <tr class="hover:bg-brand-soft/50 bg-slate-50/60">
                                    <td class="py-2.5 px-3 font-bold text-brand-primary">Xe tải 1 tấn</td>
                                    <td class="py-2.5 px-3 text-slate-600">3.0m × 1.5m × 1.6m</td>
                                    <td class="py-2.5 px-3 font-bold text-brand-accent">280.000₫</td>
                                    <td class="py-2.5 px-3">14.000₫ / km</td>
                                    <td class="py-2.5 px-3 font-semibold">Từ 350.000₫</td>
                                </tr>
                                <tr class="hover:bg-brand-soft/50">
                                    <td class="py-2.5 px-3 font-bold text-brand-primary">Xe tải 1.5 tấn</td>
                                    <td class="py-2.5 px-3 text-slate-600">3.5m × 1.7m × 1.7m</td>
                                    <td class="py-2.5 px-3 font-bold text-brand-accent">340.000₫</td>
                                    <td class="py-2.5 px-3">16.000₫ / km</td>
                                    <td class="py-2.5 px-3 font-semibold">Từ 420.000₫</td>
                                </tr>
                                <tr class="hover:bg-brand-soft/50 bg-slate-50/60">
                                    <td class="py-2.5 px-3 font-bold text-brand-primary">Xe tải 2 tấn – 2.5 tấn</td>
                                    <td class="py-2.5 px-3 text-slate-600">4.3m × 1.85m × 1.85m</td>
                                    <td class="py-2.5 px-3 font-bold text-brand-accent">450.000₫</td>
                                    <td class="py-2.5 px-3">18.000₫ / km</td>
                                    <td class="py-2.5 px-3 font-semibold">Từ 580.000₫</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>

                <!-- Tab 2: Bảng giá gói chuyển trọ trọn gói -->
                <div id="tab-chuyen-tro" class="price-tab-panel hidden p-3 sm:p-5">
                    <p class="text-[12.5px] sm:text-[13px] text-slate-600 mb-3">
                        Trọn gói đã bao gồm xe tải phù hợp, nhân viên bốc xếp hỗ trợ 2 đầu, dây ràng &amp; màng PE bọc đồ an toàn:
                    </p>
                    <div class="overflow-x-auto rounded-lg border border-slate-200">
                        <table class="w-full text-left border-collapse min-w-[520px]">
                            <thead>
                                <tr class="bg-brand-primary text-white text-[12px] sm:text-[13px]">
                                    <th class="py-2.5 px-3 font-semibold">Gói chuyển trọ</th>
                                    <th class="py-2.5 px-3 font-semibold">Quy mô đồ đạc</th>
                                    <th class="py-2.5 px-3 font-semibold">Nhân sự &amp; Phương tiện</th>
                                    <th class="py-2.5 px-3 font-semibold">Giá trọn gói ưu đãi</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-slate-200 text-[12px] sm:text-[13px]">
                                <tr class="hover:bg-brand-soft/50">
                                    <td class="py-2.5 px-3 font-bold text-brand-primary">Gói Sinh Viên Tiết Kiệm</td>
                                    <td class="py-2.5 px-3 text-slate-600">Quần áo, bàn học, quạt, bếp, tủ nhựa nhỏ</td>
                                    <td class="py-2.5 px-3">Xe 500kg + Tài xế phụ xếp</td>
                                    <td class="py-2.5 px-3 font-bold text-brand-accent">290.000₫ – 380.000₫</td>
                                </tr>
                                <tr class="hover:bg-brand-soft/50 bg-slate-50/60">
                                    <td class="py-2.5 px-3 font-bold text-brand-primary">Gói Phòng Trọ Tiêu Chuẩn A-Z</td>
                                    <td class="py-2.5 px-3 text-slate-600">Đồ sinh hoạt + tủ lạnh, máy giặt, nệm</td>
                                    <td class="py-2.5 px-3">Xe 1 tấn + 2 nhân viên bốc xếp</td>
                                    <td class="py-2.5 px-3 font-bold text-brand-accent">450.000₫ – 680.000₫</td>
                                </tr>
                                <tr class="hover:bg-brand-soft/50">
                                    <td class="py-2.5 px-3 font-bold text-brand-primary">Gói Căn Hộ Mini / Chung Cư</td>
                                    <td class="py-2.5 px-3 text-slate-600">Đầy đủ nội thất giường, tủ, sofa, điện máy</td>
                                    <td class="py-2.5 px-3">Xe 1.5 – 2 tấn + 3 nhân viên tháo lắp</td>
                                    <td class="py-2.5 px-3 font-bold text-brand-accent">Từ 1.250.000₫</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>

                <!-- Tab 3: Phụ phí minh bạch -->
                <div id="tab-phu-phi" class="price-tab-panel hidden p-3 sm:p-5">
                    <p class="text-[12.5px] sm:text-[13px] text-slate-600 mb-3">
                        Vận tải Văn Thành luôn báo rõ mọi khoản phụ phí (nếu phát sinh thực tế) trước khi khởi hành:
                    </p>
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-3 text-[12.5px]">
                        <div class="p-3.5 rounded-lg border border-slate-200 bg-slate-50">
                            <h3 class="font-bold text-brand-primary mb-1.5 flex items-center gap-2">
                                <i class="fa-regular fa-clock text-brand-accent"></i> Phí chờ bốc hàng
                            </h3>
                            <p class="text-slate-600 leading-relaxed">Miễn phí chờ 45 phút đầu tiên. Từ phút thứ 46 trở đi: <strong class="text-slate-800">80.000₫ – 100.000₫ / giờ</strong> tùy loại xe.</p>
                        </div>
                        <div class="p-3.5 rounded-lg border border-slate-200 bg-slate-50">
                            <h3 class="font-bold text-brand-primary mb-1.5 flex items-center gap-2">
                                <i class="fa-solid fa-route text-brand-accent"></i> Phí vận chuyển đi tỉnh
                            </h3>
                            <p class="text-slate-600 leading-relaxed">Đi Hội An, Tam Kỳ, Huế, Quảng Ngãi...: Tính theo trọn tuyến ưu đãi, <strong class="text-slate-800">giảm 50% chiều về</strong> nếu đi về trong ngày.</p>
                        </div>
                        <div class="p-3.5 rounded-lg border border-slate-200 bg-slate-50">
                            <h3 class="font-bold text-brand-primary mb-1.5 flex items-center gap-2">
                                <i class="fa-solid fa-stairs text-brand-accent"></i> Phí bưng bê lên lầu / hẻm sâu
                            </h3>
                            <p class="text-slate-600 leading-relaxed">Tầng trệt &amp; thang máy hỗ trợ chuẩn gói. Cầu thang bộ: <strong class="text-slate-800">+50.000₫ – 100.000₫ / tầng</strong> tùy khối lượng đồ nặng.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- =====================================================
             SECTION 5: QUY TRÌNH ĐẶT XE & VẬN CHUYỂN
        ====================================================== -->
        <section id="quy-trinh" aria-label="Quy trình đặt xe và vận chuyển">
            <div class="flatsome-section-title">
                <h2>Quy Trình Đặt Xe &amp; Vận Chuyển</h2>
            </div>

            <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
                <div class="bg-white p-4 rounded-xl border border-slate-200 text-center space-y-2 shadow-sm">
                    <div class="w-11 h-11 mx-auto rounded-full bg-brand-soft text-brand-primary flex items-center justify-center font-extrabold text-base border border-brand-primary/20">
                        01
                    </div>
                    <h3 class="text-[13px] sm:text-[14px] font-bold text-slate-800">Tiếp nhận thông tin</h3>
                    <p class="text-[12px] text-slate-600 leading-relaxed">Gọi 0774.602.973, nhắn Zalo hoặc điền form báo giá để cung cấp địa điểm &amp; khối lượng đồ.</p>
                </div>

                <div class="bg-white p-4 rounded-xl border border-slate-200 text-center space-y-2 shadow-sm">
                    <div class="w-11 h-11 mx-auto rounded-full bg-brand-soft text-brand-primary flex items-center justify-center font-extrabold text-base border border-brand-primary/20">
                        02
                    </div>
                    <h3 class="text-[13px] sm:text-[14px] font-bold text-slate-800">Báo giá &amp; Chốt xe</h3>
                    <p class="text-[12px] text-slate-600 leading-relaxed">Tư vấn chọn tải trọng xe tiết kiệm nhất, báo giá trọn gói minh bạch không phát sinh.</p>
                </div>

                <div class="bg-white p-4 rounded-xl border border-slate-200 text-center space-y-2 shadow-sm">
                    <div class="w-11 h-11 mx-auto rounded-full bg-brand-soft text-brand-primary flex items-center justify-center font-extrabold text-base border border-brand-primary/20">
                        03
                    </div>
                    <h3 class="text-[13px] sm:text-[14px] font-bold text-slate-800">Đóng gói &amp; Vận chuyển</h3>
                    <p class="text-[12px] text-slate-600 leading-relaxed">Xe đến đúng giờ, nhân viên hỗ trợ tháo lắp, bọc lót, bốc xếp cẩn thận lên xe an toàn.</p>
                </div>

                <div class="bg-white p-4 rounded-xl border border-slate-200 text-center space-y-2 shadow-sm">
                    <div class="w-11 h-11 mx-auto rounded-full bg-brand-soft text-brand-primary flex items-center justify-center font-extrabold text-base border border-brand-primary/20">
                        04
                    </div>
                    <h3 class="text-[13px] sm:text-[14px] font-bold text-slate-800">Bàn giao &amp; Thanh toán</h3>
                    <p class="text-[12px] text-slate-600 leading-relaxed">Sắp xếp đồ đạc gọn gàng tại nơi ở mới, khách hàng kiểm tra hài lòng mới thanh toán.</p>
                </div>
            </div>
        </section>

        <!-- =====================================================
             SECTION 6: DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ
             (Sử dụng đúng 3 ảnh tin tức thực tế từ Google Drive)
        ====================================================== -->
        <section id="tin-tuc" aria-label="Tin tức và kinh nghiệm vận chuyển">
            <div class="flatsome-section-title">
                <h2>Tin Tức &amp; Kinh Nghiệm Vận Chuyển</h2>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                <!-- Bài viết 1 -->
                <article onclick="openArticleModal(0)" class="cursor-pointer group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                        <img src="https://lh3.googleusercontent.com/d/1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76=w800"
                             data-gid="1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76"
                             alt="Kinh nghiệm chuyển phòng trọ sinh viên Đà Nẵng"
                             onerror="handleDriveImgError(this, 'Tin tức vận tải 1')"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="p-4 flex-1 flex flex-col">
                        <span class="text-[11px] font-semibold text-brand-accent uppercase mb-1">Kinh nghiệm chuyển trọ</span>
                        <h3 class="text-[14px] font-bold text-slate-800 group-hover:text-brand-primary leading-snug mb-2">
                            Mẹo chuyển phòng trọ sinh viên Đà Nẵng tiết kiệm, gọn nhẹ chỉ trong 2 giờ
                        </h3>
                        <p class="text-[12.5px] text-slate-600 leading-relaxed flex-1">
                            Hướng dẫn cách phân loại quần áo, đóng gói thùng carton và chọn khung giờ đặt xe tải 500kg giúp sinh viên tối ưu chi phí nhất.
                        </p>
                        <div class="mt-3 pt-2.5 border-t border-slate-100 text-[12px] font-semibold text-brand-primary flex items-center justify-between">
                            <span>Đọc chi tiết</span>
                            <i class="fa-solid fa-arrow-right text-[11px]"></i>
                        </div>
                    </div>
                </article>

                <!-- Bài viết 2 -->
                <article onclick="openArticleModal(1)" class="cursor-pointer group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                        <img src="https://lh3.googleusercontent.com/d/1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0=w800"
                             data-gid="1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0"
                             alt="Cách chọn xe tải chở hàng phù hợp tại Đà Nẵng"
                             onerror="handleDriveImgError(this, 'Tin tức vận tải 2')"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="p-4 flex-1 flex flex-col">
                        <span class="text-[11px] font-semibold text-brand-accent uppercase mb-1">Tư vấn thuê xe tải</span>
                        <h3 class="text-[14px] font-bold text-slate-800 group-hover:text-brand-primary leading-snug mb-2">
                            Cách chọn xe tải 500kg, 1 tấn, 1.5 tấn hay 2 tấn để không tốn tiền oan
                        </h3>
                        <p class="text-[12.5px] text-slate-600 leading-relaxed flex-1">
                            Ước lượng kích thước thùng xe phù hợp với từng loại đồ gia đình, hàng hóa kinh doanh để chỉ đi 1 chuyến duy nhất.
                        </p>
                        <div class="mt-3 pt-2.5 border-t border-slate-100 text-[12px] font-semibold text-brand-primary flex items-center justify-between">
                            <span>Đọc chi tiết</span>
                            <i class="fa-solid fa-arrow-right text-[11px]"></i>
                        </div>
                    </div>
                </article>

                <!-- Bài viết 3 -->
                <article onclick="openArticleModal(2)" class="cursor-pointer group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                        <img src="https://lh3.googleusercontent.com/d/1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt=w800"
                             data-gid="1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt"
                             alt="Lưu ý tháo lắp và bọc lót nội thất khi chuyển nhà chung cư"
                             onerror="handleDriveImgError(this, 'Tin tức vận tải 3')"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="p-4 flex-1 flex flex-col">
                        <span class="text-[11px] font-semibold text-brand-accent uppercase mb-1">Chuyển nhà &amp; Chung cư</span>
                        <h3 class="text-[14px] font-bold text-slate-800 group-hover:text-brand-primary leading-snug mb-2">
                            5 lưu ý bảo vệ tủ lạnh, máy giặt và đồ gỗ khi chuyển căn hộ chung cư
                        </h3>
                        <p class="text-[12.5px] text-slate-600 leading-relaxed flex-1">
                            Quy tắc xả đông tủ lạnh trước 4 tiếng, khóa lồng máy giặt và bọc màng PE chống trầy xước khi di chuyển qua thang máy.
                        </p>
                        <div class="mt-3 pt-2.5 border-t border-slate-100 text-[12px] font-semibold text-brand-primary flex items-center justify-between">
                            <span>Đọc chi tiết</span>
                            <i class="fa-solid fa-arrow-right text-[11px]"></i>
                        </div>
                    </div>
                </article>
            </div>
        </section>

        <!-- =====================================================
             SECTION 7: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ
        ====================================================== -->
        <section id="form-bao-gia" aria-label="Form yêu cầu và báo giá nhanh">
            <div class="flatsome-section-title">
                <h2>Gửi Yêu Cầu &amp; Nhận Báo Giá Nhanh</h2>
            </div>

            <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden grid grid-cols-1 lg:grid-cols-12">
                <!-- Cột thông tin hỗ trợ bên trái -->
                <div class="lg:col-span-5 bg-brand-primary text-white p-5 sm:p-7 flex flex-col justify-between space-y-5">
                    <div class="space-y-3">
                        <h3 class="text-lg sm:text-xl font-extrabold leading-snug">
                            Báo giá chính xác trong 3 phút — Phục vụ 24/7 tại Đà Nẵng
                        </h3>
                        <p class="text-[13px] text-slate-200 leading-relaxed">
                            Đội xe Vận tải Văn Thành luôn sẵn sàng có mặt nhanh tại các quận Hải Châu, Thanh Khê, Sơn Trà, Ngũ Hành Sơn, Liên Chiểu, Cẩm Lệ, Hòa Vang và đi các tỉnh miền Trung.
                        </p>
                    </div>

                    <div class="space-y-3 text-[13px]">
                        <div class="flex items-start gap-3">
                            <div class="w-8 h-8 rounded-lg bg-white/15 flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-phone text-amber-300 text-xs"></i>
                            </div>
                            <div>
                                <p class="text-slate-300 text-[11px]">Hotline / Zalo trực 24/7</p>
                                <a href="tel:0774602973" class="font-bold text-base hover:text-amber-300 transition">0774.602.973</a>
                            </div>
                        </div>

                        <div class="flex items-start gap-3">
                            <div class="w-8 h-8 rounded-lg bg-white/15 flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-location-dot text-amber-300 text-xs"></i>
                            </div>
                            <div>
                                <p class="text-slate-300 text-[11px]">Khu vực hoạt động</p>
                                <p class="font-semibold">TP. Đà Nẵng &amp; Tuyến đi tỉnh toàn quốc</p>
                            </div>
                        </div>

                        <div class="flex items-start gap-3">
                            <div class="w-8 h-8 rounded-lg bg-white/15 flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-globe text-amber-300 text-xs"></i>
                            </div>
                            <div>
                                <p class="text-slate-300 text-[11px]">Website chính thức</p>
                                <p class="font-semibold">vantaivanthanh.com</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Cột Form điền thông tin bên phải -->
                <div class="lg:col-span-7 p-5 sm:p-7">
                    <form id="quoteForm" class="space-y-3.5">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                            <div>
                                <label for="qName" class="block text-[12px] font-semibold text-slate-700 mb-1">Họ và tên *</label>
                                <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                                       class="w-full px-3.5 py-2.5 text-[13px] rounded-lg border border-slate-300 focus:outline-none focus:border-brand-primary">
                            </div>
                            <div>
                                <label for="qPhone" class="block text-[12px] font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                <input id="qPhone" type="tel" required placeholder="VD: 0774.602.973"
                                       class="w-full px-3.5 py-2.5 text-[13px] rounded-lg border border-slate-300 focus:outline-none focus:border-brand-primary">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                            <div>
                                <label for="qService" class="block text-[12px] font-semibold text-slate-700 mb-1">Dịch vụ cần báo giá *</label>
                                <select id="qService"
                                        class="w-full px-3.5 py-2.5 text-[13px] rounded-lg border border-slate-300 bg-white focus:outline-none focus:border-brand-primary">
                                    <option value="Thuê xe tải chở đồ (500kg - 2 tấn)">Thuê xe tải chở đồ (500kg - 2 tấn)</option>
                                    <option value="Chuyển trọ trọn gói (A-Z)">Chuyển trọ trọn gói (A-Z)</option>
                                    <option value="Chuyển phòng trọ sinh viên (Giá rẻ)">Chuyển phòng trọ sinh viên (Giá rẻ)</option>
                                    <option value="Chuyển nhà / Căn hộ chung cư">Chuyển nhà / Căn hộ chung cư</option>
                                    <option value="Chuyển văn phòng nhỏ">Chuyển văn phòng nhỏ</option>
                                    <option value="Dịch vụ bốc xếp / Tháo lắp nội thất">Dịch vụ bốc xếp / Tháo lắp nội thất</option>
                                </select>
                            </div>
                            <div>
                                <label for="qTime" class="block text-[12px] font-semibold text-slate-700 mb-1">Thời gian dự kiến</label>
                                <input id="qTime" type="text" placeholder="VD: Sáng mai 8h30"
                                       class="w-full px-3.5 py-2.5 text-[13px] rounded-lg border border-slate-300 focus:outline-none focus:border-brand-primary">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                            <div>
                                <label for="qFrom" class="block text-[12px] font-semibold text-slate-700 mb-1">Điểm đi (Đà Nẵng) *</label>
                                <input id="qFrom" type="text" required placeholder="VD: Quận Hải Châu, Đà Nẵng"
                                       class="w-full px-3.5 py-2.5 text-[13px] rounded-lg border border-slate-300 focus:outline-none focus:border-brand-primary">
                            </div>
                            <div>
                                <label for="qTo" class="block text-[12px] font-semibold text-slate-700 mb-1">Điểm đến *</label>
                                <input id="qTo" type="text" required placeholder="VD: Quận Liên Chiểu / Hội An"
                                       class="w-full px-3.5 py-2.5 text-[13px] rounded-lg border border-slate-300 focus:outline-none focus:border-brand-primary">
                            </div>
                        </div>

                        <div>
                            <label for="qNote" class="block text-[12px] font-semibold text-slate-700 mb-1">Ghi chú đồ đạc (nếu có)</label>
                            <textarea id="qNote" rows="2" placeholder="VD: 1 tủ lạnh, 1 máy giặt, 5 thùng đồ, tầng 2 có thang máy..."
                                      class="w-full px-3.5 py-2 text-[13px] rounded-lg border border-slate-300 focus:outline-none focus:border-brand-primary"></textarea>
                        </div>

                        <button type="submit"
                                class="w-full sm:w-auto px-6 py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-[13px] shadow transition inline-flex items-center justify-center gap-2">
                            <i class="fa-solid fa-paper-plane text-xs"></i>
                            <span>Gửi yêu cầu báo giá ngay</span>
                        </button>

                        <!-- Thông báo gửi form thành công (không dùng alert) -->
                        <div id="quoteFeedback" class="hidden p-3.5 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-[12.5px] leading-relaxed"></div>
                    </form>
                </div>
            </div>
        </section>

        <!-- =====================================================
             SECTION 8: GOOGLE MAP ĐÀ NẴNG & FANPAGE FACEBOOK NGOÀI TRANG CHỦ
        ====================================================== -->
        <section id="lien-he" aria-label="Bản đồ Google Map và Fanpage Facebook">
            <div class="flatsome-section-title">
                <h2>Bản Đồ &amp; Fanpage Vận Tải Văn Thành</h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-4">
                <!-- Bản đồ Google Map Đà Nẵng (7 cột) -->
                <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                    <div class="px-4 py-3 border-b border-slate-100 flex items-center justify-between">
                        <div class="flex items-center gap-2">
                            <i class="fa-solid fa-map-location-dot text-brand-accent"></i>
                            <h3 class="text-[13.5px] font-bold text-brand-primary">Vị trí hoạt động tại Đà Nẵng</h3>
                        </div>
                        <a href="https://maps.google.com/?q=Da+Nang,+Vietnam" target="_blank" rel="noopener noreferrer"
                           class="text-[12px] font-semibold text-brand-primary hover:underline">
                            Mở Google Maps <i class="fa-solid fa-up-right-from-square text-[10px] ml-0.5"></i>
                        </a>
                    </div>
                    <div class="w-full h-[300px] sm:h-[340px] bg-slate-100">
                        <iframe title="Bản đồ Vận tải Văn Thành Đà Nẵng"
                                src="https://maps.google.com/maps?q=%C4%90%C3%A0%20N%E1%BA%B5ng,%20Vi%E1%BB%87t%20Nam&t=&z=13&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade">
                        </iframe>
                    </div>
                </div>

                <!-- Fanpage Facebook đưa ra ngoài trang chủ (5 cột) -->
                <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                    <div class="px-4 py-3 border-b border-slate-100 flex items-center justify-between">
                        <div class="flex items-center gap-2">
                            <i class="fa-brands fa-facebook text-[#1877F2] text-base"></i>
                            <h3 class="text-[13.5px] font-bold text-brand-primary">Fanpage Vận tải Văn Thành</h3>
                        </div>
                        <a href="https://www.facebook.com/van.thanh.435940" target="_blank" rel="noopener noreferrer"
                           class="text-[12px] font-semibold text-[#1877F2] hover:underline">
                            Theo dõi ngay
                        </a>
                    </div>

                    <div class="p-4 flex-1 flex flex-col justify-between space-y-3 bg-slate-50/70">
                        <!-- Thẻ Fanpage trực quan luôn hiển thị đẹp ngay cả khi trình duyệt chặn cookie bên thứ 3 -->
                        <div class="bg-white rounded-lg border border-slate-200 overflow-hidden shadow-xs">
                            <div class="relative h-28 bg-brand-primary overflow-hidden">
                                <img src="https://lh3.googleusercontent.com/d/1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I=w800"
                                     data-gid="1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
                                     alt="Ảnh bìa Fanpage Vận tải Văn Thành"
                                     onerror="handleDriveImgError(this, 'Vận tải Văn Thành')"
                                     class="w-full h-full object-cover opacity-55">
                                <div class="absolute inset-0 bg-gradient-to-t from-brand-dark/90 via-brand-dark/40 to-transparent"></div>
                                <div class="absolute bottom-2.5 left-3 right-3 flex items-end gap-3">
                                    <img src="https://lh3.googleusercontent.com/d/127psg5L344i7ulGGCGIDXZ_f7-y6ksZA=w300"
                                         data-gid="127psg5L344i7ulGGCGIDXZ_f7-y6ksZA"
                                         alt="Avatar Fanpage Vận tải Văn Thành"
                                         onerror="handleDriveImgError(this, 'VT')"
                                         class="w-14 h-14 rounded-lg bg-white p-1 object-contain border-2 border-white shadow shrink-0">
                                    <div class="text-white leading-tight pb-0.5 min-w-0">
                                        <p class="font-bold text-[14px] truncate">Vận Tải Văn Thành</p>
                                        <p class="text-[11px] text-slate-200 truncate">Xe tải chở hàng &amp; Chuyển trọ Đà Nẵng</p>
                                    </div>
                                </div>
                            </div>

                            <div class="p-3.5 space-y-2.5 text-[12.5px] text-slate-600">
                                <p class="leading-relaxed">
                                    Cập nhật hình ảnh chuyến xe thực tế mỗi ngày, ưu đãi chuyển phòng trọ sinh viên và hỗ trợ nhắn tin báo giá nhanh qua Messenger.
                                </p>
                                <div class="flex flex-wrap gap-2">
                                    <a href="https://www.facebook.com/van.thanh.435940" target="_blank" rel="noopener noreferrer"
                                       class="flex-1 inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-lg bg-[#1877F2] hover:bg-[#1465D1] text-white font-semibold text-[12px] transition">
                                        <i class="fa-brands fa-facebook-f"></i>
                                        <span>Xem Fanpage Facebook</span>
                                    </a>
                                    <a href="https://zalo.me/0774602973" target="_blank" rel="noopener noreferrer"
                                       class="inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-lg bg-brand-soft hover:bg-brand-primary hover:text-white text-brand-primary font-semibold text-[12px] border border-brand-primary/20 transition">
                                        <i class="fa-solid fa-comment-dots"></i>
                                        <span>Chat Zalo</span>
                                    </a>
                                </div>
                            </div>
                        </div>

                        <!-- Nhúng Facebook Page Plugin chuẩn iframe -->
                        <div class="w-full overflow-hidden rounded-lg border border-slate-200 bg-white">
                            <iframe title="Facebook Page Vận tải Văn Thành"
                                    src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fvan.thanh.435940&tabs=&width=500&height=130&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                    class="w-full h-[130px] border-0"
                                    scrolling="no"
                                    frameborder="0"
                                    allowfullscreen="true"
                                    allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                            </iframe>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- =========================================================
         FOOTER CHUẨN FLATSOME GỌN GÀNG
    ========================================================= -->
    <footer class="bg-brand-dark text-slate-200 mt-8 border-t-4 border-brand-accent">
        <div class="site-container py-8 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 text-[12.5px]">
            <!-- Cột 1: Giới thiệu & Logo -->
            <div class="space-y-3">
                <div class="flex items-center gap-2.5">
                    <img src="https://lh3.googleusercontent.com/d/127psg5L344i7ulGGCGIDXZ_f7-y6ksZA=w300"
                         data-gid="127psg5L344i7ulGGCGIDXZ_f7-y6ksZA"
                         alt="Logo Vận tải Văn Thành"
                         onerror="handleDriveImgError(this, 'Vận tải Văn Thành')"
                         class="h-10 w-auto bg-white rounded p-1 object-contain">
                    <div>
                        <p class="font-extrabold text-white text-[14px] uppercase">Vận Tải Văn Thành</p>
                        <p class="text-[11px] text-slate-300">vantaivanthanh.com</p>
                    </div>
                </div>
                <p class="text-slate-300 leading-relaxed">
                    Đơn vị chuyên cho thuê xe tải chở đồ, chuyển trọ trọn gói sinh viên, chuyển nhà chung cư, văn phòng nhỏ và bốc xếp tháo lắp uy tín hàng đầu tại Đà Nẵng.
                </p>
            </div>

            <!-- Cột 2: Dịch vụ chính -->
            <div>
                <h4 class="text-white font-bold uppercase text-[13px] mb-3 pb-1.5 border-b border-white/15">Dịch vụ chính</h4>
                <ul class="space-y-1.5 text-slate-300">
                    <li><a href="#dich-vu" onclick="filterServices('xe-tai')" class="hover:text-amber-300 transition">• Thuê xe tải chở đồ Đà Nẵng</a></li>
                    <li><a href="#dich-vu" onclick="filterServices('chuyen-tro-az')" class="hover:text-amber-300 transition">• Chuyển trọ trọn gói (A-Z)</a></li>
                    <li><a href="#dich-vu" onclick="filterServices('sinh-vien')" class="hover:text-amber-300 transition">• Chuyển phòng trọ sinh viên giá rẻ</a></li>
                    <li><a href="#dich-vu" onclick="filterServices('chuyen-nha')" class="hover:text-amber-300 transition">• Chuyển nhà / Căn hộ chung cư</a></li>
                    <li><a href="#dich-vu" onclick="filterServices('van-phong')" class="hover:text-amber-300 transition">• Chuyển văn phòng nhỏ</a></li>
                    <li><a href="#dich-vu" onclick="filterServices('boc-xep')" class="hover:text-amber-300 transition">• Bốc xếp / Tháo lắp nội thất</a></li>
                </ul>
            </div>

            <!-- Cột 3: Danh mục nhanh -->
            <div>
                <h4 class="text-white font-bold uppercase text-[13px] mb-3 pb-1.5 border-b border-white/15">Thông tin hữu ích</h4>
                <ul class="space-y-1.5 text-slate-300">
                    <li><a href="#bang-gia" onclick="switchPriceTab('tab-tai-trong')" class="hover:text-amber-300 transition">• Bảng giá xe tải 500kg – 2 tấn</a></li>
                    <li><a href="#bang-gia" onclick="switchPriceTab('tab-chuyen-tro')" class="hover:text-amber-300 transition">• Bảng giá gói chuyển trọ</a></li>
                    <li><a href="#bang-gia" onclick="switchPriceTab('tab-phu-phi')" class="hover:text-amber-300 transition">• Quy định phụ phí minh bạch</a></li>
                    <li><a href="#quy-trinh" class="hover:text-amber-300 transition">• Quy trình đặt xe &amp; vận chuyển</a></li>
                    <li><a href="#tin-tuc" class="hover:text-amber-300 transition">• Kinh nghiệm chuyển nhà, phòng trọ</a></li>
                </ul>
            </div>

            <!-- Cột 4: Thông tin liên hệ -->
            <div>
                <h4 class="text-white font-bold uppercase text-[13px] mb-3 pb-1.5 border-b border-white/15">Liên hệ Vận tải Văn Thành</h4>
                <ul class="space-y-2 text-slate-300">
                    <li class="flex items-start gap-2">
                        <i class="fa-solid fa-location-dot text-brand-accent mt-1"></i>
                        <span>Địa chỉ: TP. Đà Nẵng (Phục vụ toàn khu vực &amp; đi tỉnh)</span>
                    </li>
                    <li class="flex items-center gap-2">
                        <i class="fa-solid fa-phone text-brand-accent"></i>
                        <a href="tel:0774602973" class="font-bold text-white hover:text-amber-300">0774.602.973</a>
                    </li>
                    <li class="flex items-center gap-2">
                        <i class="fa-solid fa-globe text-brand-accent"></i>
                        <span>vantaivanthanh.com</span>
                    </li>
                    <li class="flex items-center gap-2">
                        <i class="fa-brands fa-facebook text-[#4E9BFF]"></i>
                        <a href="https://www.facebook.com/van.thanh.435940" target="_blank" rel="noopener noreferrer" class="hover:text-amber-300">Facebook Vận tải Văn Thành</a>
                    </li>
                </ul>
            </div>
        </div>

        <div class="bg-[#051B3A] py-3 text-center text-[11.5px] text-slate-400">
            <div class="site-container">
                © 2026 Vận tải Văn Thành (vantaivanthanh.com) • Địa chỉ: Đà Nẵng • Hotline/Zalo: 0774.602.973
            </div>
        </div>
    </footer>

    <!-- =========================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
         (Tương thích mượt trên cả máy tính và điện thoại, không tràn viền)
    ========================================================= -->
    <div class="fixed right-3 bottom-4 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0774602973" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo 0774.602.973"
           class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055D4] text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition">
            <span class="hidden md:inline text-[12px] font-bold">Chat Zalo</span>
            <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center">Zalo</span>
        </a>

        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/van.thanh.435940" target="_blank" rel="noopener noreferrer" aria-label="Facebook Vận tải Văn Thành"
           class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1262CA] text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition">
            <span class="hidden md:inline text-[12px] font-bold">Facebook</span>
            <span class="w-6 h-6 rounded-full bg-white text-[#1877F2] flex items-center justify-center">
                <i class="fa-brands fa-facebook-f text-xs"></i>
            </span>
        </a>

        <!-- Nút Hotline nổi bật có hiệu ứng nhịp -->
        <a href="tel:0774602973" aria-label="Gọi Hotline 0774.602.973"
           class="hotline-pulse flex items-center gap-2 bg-brand-accent hover:bg-brand-accentHover text-white rounded-full p-2.5 sm:px-4 sm:py-2.5 shadow-xl transition">
            <span class="hidden md:inline text-[12.5px] font-extrabold tracking-wide">0774.602.973</span>
            <span class="w-6 h-6 rounded-full bg-white text-brand-accent flex items-center justify-center">
                <i class="fa-solid fa-phone-volume text-xs"></i>
            </span>
        </a>
    </div>

    <!-- =========================================================
         GIỎ HÀNG / GIỎ ĐẶT XE CHUẨN FLATSOME DRAWER
    ========================================================= -->
    <div id="cartOverlay" class="fixed inset-0 bg-slate-900/50 z-50 hidden"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 h-full w-[90%] max-w-[380px] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
        <div class="px-4 py-3.5 bg-brand-primary text-white flex items-center justify-between">
            <div class="flex items-center gap-2">
                <i class="fa-solid fa-cart-shopping text-sm"></i>
                <h3 class="font-bold text-[14px] uppercase">Giỏ đặt dịch vụ</h3>
            </div>
            <button id="closeCartBtn" type="button" class="w-8 h-8 rounded-full hover:bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>

        <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3">
            <!-- Danh sách gói dịch vụ đã chọn -->
        </div>

        <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-[13.5px]">
                <span class="font-semibold text-slate-600">Tạm tính ước lượng:</span>
                <span id="cartTotalPrice" class="font-extrabold text-brand-accent text-base">0₫</span>
            </div>
            <button id="checkoutCartBtn" type="button"
                    class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-[13px] transition">
                Chuyển xuống Form đặt xe ngay
            </button>
        </div>
    </aside>

    <!-- =========================================================
         MODAL XEM NHANH DỊCH VỤ (FLATSOME QUICK VIEW)
    ========================================================= -->
    <div id="quickViewModal" class="fixed inset-0 bg-slate-900/60 z-50 hidden items-center justify-center p-3 sm:p-4">
        <div class="bg-white rounded-xl max-w-2xl w-full overflow-hidden shadow-2xl relative max-h-[90vh] flex flex-col">
            <button type="button" onclick="closeQuickView()"
                    class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-900/60 text-white hover:bg-slate-900 flex items-center justify-center">
                <i class="fa-solid fa-xmark text-sm"></i>
            </button>
            <div id="quickViewBody" class="overflow-y-auto"></div>
        </div>
    </div>

    <!-- =========================================================
         MODAL ĐỌC BÀI VIẾT TIN TỨC
    ========================================================= -->
    <div id="articleModal" class="fixed inset-0 bg-slate-900/60 z-50 hidden items-center justify-center p-3 sm:p-4">
        <div class="bg-white rounded-xl max-w-2xl w-full overflow-hidden shadow-2xl relative max-h-[90vh] flex flex-col">
            <button type="button" onclick="closeArticleModal()"
                    class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-900/60 text-white hover:bg-slate-900 flex items-center justify-center">
                <i class="fa-solid fa-xmark text-sm"></i>
            </button>
            <div id="articleModalBody" class="overflow-y-auto"></div>
        </div>
    </div>

    <!-- TOAST THÔNG BÁO NHỎ GỌN (Thay thế hoàn toàn alert) -->
    <div id="toastBox" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 hidden px-4 py-2.5 rounded-full bg-brand-dark text-white text-[12.5px] font-semibold shadow-xl"></div>

    <!-- =========================================================
         JAVASCRIPT XỬ LÝ TƯƠNG TÁC, BANNER 3S, LỌC & GIỎ HÀNG
    ========================================================= -->
    <script>
        // ---------------------------------------------------------
        // 1. HÀM DỰ PHÒNG ẢNH GOOGLE DRIVE (Đảm bảo ảnh luôn hiển thị)
        // ---------------------------------------------------------
        function handleDriveImgError(imgEl, labelText) {
            const gid = imgEl.getAttribute('data-gid');
            const step = Number(imgEl.getAttribute('data-fallback-step') || 0);
            if (gid && step === 0) {
                imgEl.setAttribute('data-fallback-step', '1');
                imgEl.src = `https://drive.google.com/thumbnail?id=${gid}&sz=w1000`;
            } else if (gid && step === 1) {
                imgEl.setAttribute('data-fallback-step', '2');
                imgEl.src = `https://drive.google.com/uc?export=view&id=${gid}`;
            } else {
                imgEl.onerror = null;
                const safeLabel = encodeURIComponent(labelText || 'Van Tai Van Thanh');
                imgEl.src = `https://placehold.co/800x600/0B3C78/FFFFFF?text=${safeLabel}`;
            }
        }

        // ---------------------------------------------------------
        // 2. DỮ LIỆU GÓI DỊCH VỤ CHUẨN FLATSOME (Ảnh thật theo từng danh mục)
        // ---------------------------------------------------------
        const SERVICES_DATA = [
            {
                id: 'sv-1',
                category: 'xe-tai',
                categoryName: 'Thuê xe tải chở đồ',
                title: 'Thuê xe tải 500kg chở đồ nội thành Đà Nẵng',
                gid: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
                originalPrice: 300000,
                salePrice: 250000,
                discount: 17,
                unit: '/chuyến',
                desc: 'Xe tải nhỏ 500kg thùng kín/mui bạt dễ dàng vào hẻm nhỏ, phù hợp chở hàng shop, chuyển đồ ít tại TP. Đà Nẵng.'
            },
            {
                id: 'sv-2',
                category: 'xe-tai',
                categoryName: 'Thuê xe tải chở đồ',
                title: 'Thuê xe tải 1 tấn – 1.5 tấn chở hàng, chuyển đồ',
                gid: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
                originalPrice: 420000,
                salePrice: 350000,
                discount: 17,
                unit: '/chuyến',
                desc: 'Thùng xe rộng 3.0m – 3.5m chở được nhiều hàng hóa, nội thất gia đình, giao nhận nhanh tại Đà Nẵng và đi tỉnh.'
            },
            {
                id: 'sv-3',
                category: 'chuyen-tro-az',
                categoryName: 'Chuyển trọ trọn gói (A-Z)',
                title: 'Gói chuyển trọ trọn gói (A-Z) bao xe & bốc xếp',
                gid: '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0',
                originalPrice: 550000,
                salePrice: 450000,
                discount: 18,
                unit: '/gói',
                desc: 'Trọn gói từ khâu bọc lót, khiêng vác 2 đầu, vận chuyển bằng xe tải thùng kín đến sắp xếp gọn gàng tại phòng mới.'
            },
            {
                id: 'sv-4',
                category: 'sinh-vien',
                categoryName: 'Chuyển trọ sinh viên',
                title: 'Chuyển phòng trọ sinh viên Đà Nẵng giá rẻ',
                gid: '1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt',
                originalPrice: 360000,
                salePrice: 290000,
                discount: 20,
                unit: '/gói',
                desc: 'Ưu đãi đặc biệt dành cho sinh viên các trường Đại học, Cao đẳng tại Đà Nẵng. Nhanh gọn, nhiệt tình, không phụ phí ẩn.'
            },
            {
                id: 'sv-5',
                category: 'chuyen-nha',
                categoryName: 'Chuyển nhà / Chung cư',
                title: 'Chuyển nhà nguyên căn & căn hộ chung cư trọn gói',
                gid: '1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n',
                originalPrice: 1500000,
                salePrice: 1250000,
                discount: 17,
                unit: '/gói',
                desc: 'Quy trình chuyên nghiệp cho căn hộ chung cư & nhà phố: bọc màng PE, tháo lắp giường tủ, bảo đảm an toàn đồ điện máy.'
            },
            {
                id: 'sv-6',
                category: 'van-phong',
                categoryName: 'Chuyển văn phòng nhỏ',
                title: 'Chuyển văn phòng nhỏ, cửa hàng & kho mini',
                gid: '14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN',
                originalPrice: 1150000,
                salePrice: 950000,
                discount: 17,
                unit: '/gói',
                desc: 'Hỗ trợ phân loại hồ sơ, tháo lắp bàn ghế làm việc, di dời máy tính thiết bị văn phòng nhanh ngoài giờ hành chính.'
            },
            {
                id: 'sv-7',
                category: 'boc-xep',
                categoryName: 'Bốc xếp / Tháo lắp',
                title: 'Dịch vụ bốc xếp hàng hóa, chuyển đồ lên xuống lầu',
                gid: '1WmhFO-N9owwlmwGlJu7yyVgqdJyw8k3D',
                originalPrice: 220000,
                salePrice: 180000,
                discount: 18,
                unit: '/người',
                desc: 'Đội ngũ bốc xếp khỏe mạnh, cẩn thận, chuyên xử lý đồ nặng cồng kềnh, tủ lạnh, máy giặt, cầu thang bộ hẹp.'
            },
            {
                id: 'sv-8',
                category: 'boc-xep',
                categoryName: 'Bốc xếp / Tháo lắp',
                title: 'Dịch vụ tháo lắp giường, tủ gỗ & nội thất gia đình',
                gid: '1WmhFO-N9owwlmwGlJu7yyVgqdJyw8k3D',
                originalPrice: 200000,
                salePrice: 150000,
                discount: 25,
                unit: '/món',
                desc: 'Thợ kỹ thuật có đầy đủ dụng cụ chuyên dụng tháo lắp giường ngủ, tủ quần áo, bàn học, kệ tivi chắc chắn như ban đầu.'
            }
        ];

        // Dữ liệu bài viết chi tiết
        const ARTICLES_DATA = [
            {
                title: 'Mẹo chuyển phòng trọ sinh viên Đà Nẵng tiết kiệm, gọn nhẹ chỉ trong 2 giờ',
                category: 'Kinh nghiệm chuyển trọ',
                gid: '1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76',
                content: `
                    <p>Để việc chuyển phòng trọ tại Đà Nẵng diễn ra nhanh chóng và tiết kiệm chi phí nhất, các bạn sinh viên có thể áp dụng 4 bước chuẩn bị đơn giản sau:</p>
                    <ul class="list-disc pl-5 space-y-2 mt-2">
                        <li><strong>Phân loại và thanh lý đồ không dùng:</strong> Giảm bớt đồ cồng kềnh cũ giúp chọn được xe tải 500kg với mức cước tiết kiệm nhất.</li>
                        <li><strong>Đóng gói sẵn vào thùng carton hoặc bao tải dứa:</strong> Ghi chú rõ đồ dễ vỡ bên ngoài để nhân viên xếp lên phần trên cùng của thùng xe.</li>
                        <li><strong>Đặt lịch xe trước 1 ngày:</strong> Liên hệ Vận tải Văn Thành (0774.602.973) trước để nhận ưu đãi giảm 20% gói sinh viên và chọn khung giờ đường thông thoáng.</li>
                        <li><strong>Chuẩn bị lối đi gọn gàng:</strong> Báo trước cho chủ trọ để mở cổng xe tải áp sát nhất, rút ngắn thời gian bốc xếp chỉ còn khoảng 30 – 45 phút.</li>
                    </ul>
                `
            },
            {
                title: 'Cách chọn xe tải 500kg, 1 tấn, 1.5 tấn hay 2 tấn để không tốn tiền oan',
                category: 'Tư vấn thuê xe tải',
                gid: '1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0',
                content: `
                    <p>Việc ước lượng đúng tải trọng xe tải giúp bạn chở hết đồ trong đúng 1 chuyến, tránh trường hợp xe quá nhỏ phải đi 2 chuyến hoặc xe quá lớn gây lãng phí:</p>
                    <ul class="list-disc pl-5 space-y-2 mt-2">
                        <li><strong>Xe 500kg (thùng 2.0m):</strong> Phù hợp phòng trọ sinh viên 1–2 người, không có giường tủ lớn, hoặc chở vài kiện hàng thương mại.</li>
                        <li><strong>Xe 1 tấn (thùng 3.0m):</strong> Phù hợp phòng trọ đầy đủ tiện nghi có tủ lạnh, máy giặt, nệm 1m6, xe máy nhỏ.</li>
                        <li><strong>Xe 1.5 tấn (thùng 3.5m):</strong> Lý tưởng cho căn hộ 1–2 phòng ngủ, nhà trọ gia đình nhỏ hoặc văn phòng 4–6 bàn làm việc.</li>
                        <li><strong>Xe 2 tấn – 2.5 tấn (thùng 4.3m):</strong> Dành cho chuyển nhà nguyên căn, chung cư nhiều nội thất gỗ lớn hoặc vận chuyển hàng đi tỉnh.</li>
                    </ul>
                    <p class="mt-2">Bạn chỉ cần chụp ảnh đồ đạc gửi qua Zalo <strong>0774.602.973</strong>, Văn Thành sẽ tư vấn đúng loại xe tiết kiệm nhất miễn phí!</p>
                `
            },
            {
                title: '5 lưu ý bảo vệ tủ lạnh, máy giặt và đồ gỗ khi chuyển căn hộ chung cư',
                category: 'Chuyển nhà & Chung cư',
                gid: '1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt',
                content: `
                    <p>Thiết bị điện lạnh và nội thất gỗ rất dễ bị trầy xước hoặc hư hỏng nếu vận chuyển sai kỹ thuật. Dưới đây là 5 nguyên tắc Vận tải Văn Thành luôn áp dụng:</p>
                    <ul class="list-disc pl-5 space-y-2 mt-2">
                        <li><strong>Xả đông tủ lạnh trước 4 – 6 giờ:</strong> Rút điện, lấy hết thực phẩm và lau khô nước để tránh rò rỉ vào bo mạch khi nghiêng tủ.</li>
                        <li><strong>Xả sạch nước trong máy giặt:</strong> Cố định dây cấp nước, ống xả và đặt máy thẳng đứng trong suốt quá trình di chuyển.</li>
                        <li><strong>Bọc màng PE và chăn dạ cho nội thất gỗ:</strong> Bảo vệ góc cạnh tủ, bàn ăn, sofa khi di chuyển qua hành lang và cửa thang máy chung cư.</li>
                        <li><strong>Đăng ký thang máy vận chuyển trước với Ban Quản Lý:</strong> Giúp xe tải xuống hầm hoặc bãi đỗ đúng giờ, không phải chờ đợi lâu.</li>
                        <li><strong>Đợi 2 – 3 giờ sau khi đến nhà mới mới cắm điện tủ lạnh:</strong> Giúp gas làm lạnh ổn định hoàn toàn trước khi vận hành lại.</li>
                    </ul>
                `
            }
        ];

        // Trạng thái ứng dụng
        let currentCategory = 'all';
        let currentSearch = '';
        let cart = [];

        // Định dạng tiền VNĐ chuẩn Flatsome
        function formatVND(amount) {
            return Number(amount).toLocaleString('vi-VN') + '₫';
        }

        // ---------------------------------------------------------
        // 3. RENDER DANH SÁCH DỊCH VỤ CHUẨN FLATSOME
        // ---------------------------------------------------------
        function renderServices() {
            const grid = document.getElementById('serviceGrid');
            const filtered = SERVICES_DATA.filter(item => {
                const matchCat = currentCategory === 'all' || item.category === currentCategory;
                const q = currentSearch.trim().toLowerCase();
                const matchSearch = !q ||
                    item.title.toLowerCase().includes(q) ||
                    item.categoryName.toLowerCase().includes(q) ||
                    item.desc.toLowerCase().includes(q);
                return matchCat && matchSearch;
            });

            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-2 md:col-span-3 lg:col-span-4 bg-white rounded-xl border border-slate-200 p-8 text-center">
                        <p class="text-slate-600 text-[13px] mb-3">Không tìm thấy dịch vụ phù hợp với từ khóa của bạn.</p>
                        <button type="button" onclick="resetSearch()" class="px-4 py-2 rounded-lg bg-brand-primary text-white text-[12px] font-semibold">
                            Hiển thị tất cả dịch vụ
                        </button>
                    </div>
                `;
                return;
            }

            grid.innerHTML = filtered.map(item => `
                <div class="flatsome-product-card">
                    <!-- Ảnh dịch vụ + Badge % giảm giá ở góc trái bên trên -->
                    <div class="relative aspect-[4/3] w-full overflow-hidden bg-slate-100 cursor-pointer" onclick="openQuickView('${item.id}')">
                        <span class="flatsome-sale-badge">-${item.discount}%</span>
                        <img src="https://lh3.googleusercontent.com/d/${item.gid}=w700"
                             data-gid="${item.gid}"
                             alt="${item.title}"
                             onerror="handleDriveImgError(this, '${item.categoryName}')"
                             class="w-full h-full object-cover hover:scale-105 transition duration-300">
                    </div>

                    <!-- Thông tin sản phẩm chữ nhỏ chuẩn Flatsome, không tràn hay mất chữ -->
                    <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
                        <div>
                            <p class="text-[10px] sm:text-[11px] uppercase tracking-wide text-slate-400 font-semibold mb-1 truncate">
                                ${item.categoryName}
                            </p>
                            <h3 onclick="openQuickView('${item.id}')"
                                class="cursor-pointer text-[12px] sm:text-[13px] font-semibold text-slate-800 hover:text-brand-primary leading-snug break-words mb-2">
                                ${item.title}
                            </h3>
                        </div>

                        <div class="space-y-2 pt-1">
                            <!-- Giá gốc gạch ngang & Giá ưu đãi chuẩn Flatsome -->
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                                <span class="text-[11px] sm:text-[12px] text-slate-400 line-through">
                                    ${formatVND(item.originalPrice)}
                                </span>
                                <span class="text-[13px] sm:text-[14px] font-extrabold text-brand-accent">
                                    ${formatVND(item.salePrice)}<span class="text-[10.5px] font-medium text-slate-500">${item.unit}</span>
                                </span>
                            </div>

                            <!-- Nút đặt xe / thêm vào giỏ -->
                            <div class="flex items-center gap-1.5">
                                <button type="button" onclick="addToCart('${item.id}')"
                                        class="flex-1 py-1.5 px-2 rounded-md bg-brand-primary hover:bg-brand-dark text-white text-[11px] sm:text-[12px] font-semibold transition text-center">
                                    <i class="fa-solid fa-cart-plus mr-1 text-[10px]"></i>Đặt gói
                                </button>
                                <button type="button" onclick="openQuickView('${item.id}')" aria-label="Xem nhanh"
                                        class="py-1.5 px-2.5 rounded-md border border-slate-200 hover:border-brand-primary text-slate-600 hover:text-brand-primary text-[11px] transition">
                                    <i class="fa-regular fa-eye"></i>
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function filterServices(cat, shouldScroll = false) {
            currentCategory = cat;
            document.querySelectorAll('.cat-filter-btn').forEach(btn => {
                const isActive = btn.getAttribute('data-cat') === cat;
                btn.className = isActive
                    ? 'cat-filter-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap bg-brand-primary text-white border border-brand-primary transition'
                    : 'cat-filter-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition';
            });
            renderServices();
            if (shouldScroll) {
                document.getElementById('dich-vu').scrollIntoView({ behavior: 'smooth', block: 'start' });
            }
        }

        function resetSearch() {
            currentSearch = '';
            currentCategory = 'all';
            document.getElementById('searchInput').value = '';
            document.getElementById('searchStatus').classList.add('hidden');
            filterServices('all');
        }

        // Tìm kiếm từ thanh Header
        document.getElementById('headerSearchForm').addEventListener('submit', function(e) {
            e.preventDefault();
            currentSearch = document.getElementById('searchInput').value.trim();
            const statusBox = document.getElementById('searchStatus');
            const statusText = document.getElementById('searchStatusText');
            if (currentSearch) {
                statusText.textContent = `Kết quả tìm kiếm cho: "${currentSearch}"`;
                statusBox.classList.remove('hidden');
                currentCategory = 'all';
                filterServices('all', true);
            } else {
                resetSearch();
            }
        });

        // ---------------------------------------------------------
        // 4. BANNER TỰ TRƯỢT 3 GIÂY (Tương thích vuốt tay trên điện thoại)
        // ---------------------------------------------------------
        let activeSlide = 0;
        const totalSlides = 2;
        let sliderTimer = null;

        function goToSlide(index) {
            activeSlide = (index + totalSlides) % totalSlides;
            const track = document.getElementById('heroTrack');
            track.style.transform = `translateX(-${activeSlide * 100}%)`;

            document.querySelectorAll('.slider-dot').forEach((dot, idx) => {
                if (idx === activeSlide) {
                    dot.className = 'slider-dot w-5 sm:w-6 h-1.5 sm:h-2 rounded-full bg-brand-accent transition-all';
                } else {
                    dot.className = 'slider-dot w-2 h-1.5 sm:h-2 rounded-full bg-white/55 hover:bg-white transition-all';
                }
            });
        }

        function startAutoSlide() {
            stopAutoSlide();
            // Tự động trượt sang phải sau mỗi 3 giây (3000ms)
            sliderTimer = setInterval(() => {
                goToSlide(activeSlide + 1);
            }, 3000);
        }

        function stopAutoSlide() {
            if (sliderTimer) clearInterval(sliderTimer);
        }

        document.getElementById('nextSlideBtn').addEventListener('click', () => {
            goToSlide(activeSlide + 1);
            startAutoSlide();
        });
        document.getElementById('prevSlideBtn').addEventListener('click', () => {
            goToSlide(activeSlide - 1);
            startAutoSlide();
        });
        document.querySelectorAll('.slider-dot').forEach(dot => {
            dot.addEventListener('click', () => {
                goToSlide(Number(dot.getAttribute('data-index')));
                startAutoSlide();
            });
        });

        // Hỗ trợ tạm dừng khi di chuột và vuốt cảm ứng trên điện thoại
        const heroSlider = document.getElementById('heroSlider');
        heroSlider.addEventListener('mouseenter', stopAutoSlide);
        heroSlider.addEventListener('mouseleave', startAutoSlide);

        let touchStartX = 0;
        heroSlider.addEventListener('touchstart', e => {
            touchStartX = e.changedTouches[0].screenX;
            stopAutoSlide();
        }, { passive: true });
        heroSlider.addEventListener('touchend', e => {
            const touchEndX = e.changedTouches[0].screenX;
            if (touchEndX < touchStartX - 40) goToSlide(activeSlide + 1);
            if (touchEndX > touchStartX + 40) goToSlide(activeSlide - 1);
            startAutoSlide();
        }, { passive: true });

        // ---------------------------------------------------------
        // 5. CHUYỂN TAB BẢNG GIÁ
        // ---------------------------------------------------------
        function switchPriceTab(tabId) {
            document.querySelectorAll('.price-tab-panel').forEach(panel => {
                panel.classList.add('hidden');
            });
            const target = document.getElementById(tabId);
            if (target) target.classList.remove('hidden');

            document.querySelectorAll('.price-tab-btn').forEach(btn => {
                const isActive = btn.getAttribute('data-ptab') === tabId;
                btn.className = isActive
                    ? 'price-tab-btn flex-1 min-w-[140px] px-3 py-3 text-[12px] sm:text-[13px] font-bold text-brand-primary border-b-2 border-brand-primary bg-white transition'
                    : 'price-tab-btn flex-1 min-w-[140px] px-3 py-3 text-[12px] sm:text-[13px] font-semibold text-slate-600 border-b-2 border-transparent hover:text-brand-primary transition';
            });
        }

        // ---------------------------------------------------------
        // 6. GIỎ ĐẶT DỊCH VỤ (FLATSOME CART DRAWER)
        // ---------------------------------------------------------
        function showToast(message) {
            const toast = document.getElementById('toastBox');
            toast.textContent = message;
            toast.classList.remove('hidden');
            clearTimeout(window._toastTimer);
            window._toastTimer = setTimeout(() => {
                toast.classList.add('hidden');
            }, 2400);
        }

        function addToCart(serviceId) {
            const service = SERVICES_DATA.find(s => s.id === serviceId);
            if (!service) return;

            const existing = cart.find(c => c.id === serviceId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...service, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${service.title}" vào giỏ đặt xe`);
        }

        function updateCartQty(serviceId, delta) {
            const item = cart.find(c => c.id === serviceId);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter(c => c.id !== serviceId);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const countBadge = document.getElementById('cartCountBadge');
            const container = document.getElementById('cartItemsContainer');
            const totalEl = document.getElementById('cartTotalPrice');

            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalMoney = cart.reduce((sum, item) => sum + (item.salePrice * item.qty), 0);

            countBadge.textContent = totalQty;
            totalEl.textContent = formatVND(totalMoney);

            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-10 text-slate-500 text-[13px] space-y-2">
                        <i class="fa-solid fa-truck-fast text-3xl text-slate-300"></i>
                        <p>Chưa có gói dịch vụ nào trong giỏ đặt xe.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 rounded-lg border border-slate-200 bg-white">
                    <img src="https://lh3.googleusercontent.com/d/${item.gid}=w200"
                         data-gid="${item.gid}"
                         alt="${item.title}"
                         onerror="handleDriveImgError(this, 'DV')"
                         class="w-16 h-16 rounded object-cover shrink-0">
                    <div class="flex-1 min-w-0">
                        <p class="text-[12px] font-semibold text-slate-800 leading-snug break-words">${item.title}</p>
                        <p class="text-[12.5px] font-bold text-brand-accent mt-1">${formatVND(item.salePrice)}</p>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
                            <span class="text-[12px] font-semibold">${item.qty}</span>
                            <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openCart() {
            document.getElementById('cartOverlay').classList.remove('hidden');
            document.getElementById('cartDrawer').classList.remove('translate-x-full');
        }
        function closeCart() {
            document.getElementById('cartOverlay').classList.add('hidden');
            document.getElementById('cartDrawer').classList.add('translate-x-full');
        }

        document.getElementById('openCartBtn').addEventListener('click', openCart);
        document.getElementById('closeCartBtn').addEventListener('click', closeCart);
        document.getElementById('cartOverlay').addEventListener('click', closeCart);

        document.getElementById('checkoutCartBtn').addEventListener('click', () => {
            if (cart.length > 0) {
                const summary = cart.map(i => `${i.title} (x${i.qty})`).join('; ');
                document.getElementById('qNote').value = `Dịch vụ đã chọn: ${summary}`;
            }
            closeCart();
            document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
        });

        // ---------------------------------------------------------
        // 7. MENU MOBILE DRAWER
        // ---------------------------------------------------------
        function openMobileMenu() {
            document.getElementById('mobileDrawerOverlay').classList.remove('hidden');
            document.getElementById('mobileDrawer').classList.remove('-translate-x-full');
        }
        function closeMobileMenu() {
            document.getElementById('mobileDrawerOverlay').classList.add('hidden');
            document.getElementById('mobileDrawer').classList.add('-translate-x-full');
        }
        document.getElementById('mobileMenuBtn').addEventListener('click', openMobileMenu);
        document.getElementById('closeMobileMenuBtn').addEventListener('click', closeMobileMenu);
        document.getElementById('mobileDrawerOverlay').addEventListener('click', closeMobileMenu);

        // ---------------------------------------------------------
        // 8. MODAL XEM NHANH DỊCH VỤ & ĐỌC BÀI VIẾT
        // ---------------------------------------------------------
        function openQuickView(serviceId) {
            const item = SERVICES_DATA.find(s => s.id === serviceId);
            if (!item) return;
            const modal = document.getElementById('quickViewModal');
            document.getElementById('quickViewBody').innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2">
                    <div class="relative aspect-[4/3] sm:aspect-auto sm:h-full bg-slate-100">
                        <span class="flatsome-sale-badge">-${item.discount}%</span>
                        <img src="https://lh3.googleusercontent.com/d/${item.gid}=w800"
                             data-gid="${item.gid}"
                             alt="${item.title}"
                             onerror="handleDriveImgError(this, '${item.categoryName}')"
                             class="w-full h-full object-cover">
                    </div>
                    <div class="p-5 space-y-3">
                        <p class="text-[11px] font-bold uppercase text-brand-primary">${item.categoryName}</p>
                        <h3 class="text-[16px] font-bold text-slate-800 leading-snug">${item.title}</h3>
                        <div class="flex items-baseline gap-2">
                            <span class="text-[13px] text-slate-400 line-through">${formatVND(item.originalPrice)}</span>
                            <span class="text-lg font-extrabold text-brand-accent">${formatVND(item.salePrice)} <span class="text-xs font-normal text-slate-500">${item.unit}</span></span>
                        </div>
                        <p class="text-[13px] text-slate-600 leading-relaxed">${item.desc}</p>
                        <div class="pt-2 flex flex-col gap-2">
                            <button type="button" onclick="addToCart('${item.id}'); closeQuickView();"
                                    class="w-full py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-bold text-[13px] transition">
                                <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ đặt xe
                            </button>
                            <a href="tel:0774602973"
                               class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-[13px] text-center transition">
                                <i class="fa-solid fa-phone mr-1.5"></i>Gọi báo giá nhanh: 0774.602.973
                            </a>
                        </div>
                    </div>
                </div>
            `;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeQuickView() {
            const modal = document.getElementById('quickViewModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function openArticleModal(index) {
            const post = ARTICLES_DATA[index];
            if (!post) return;
            const modal = document.getElementById('articleModal');
            document.getElementById('articleModalBody').innerHTML = `
                <div class="aspect-[16/9] w-full bg-slate-100">
                    <img src="https://lh3.googleusercontent.com/d/${post.gid}=w1000"
                         data-gid="${post.gid}"
                         alt="${post.title}"
                         onerror="handleDriveImgError(this, 'Tin tức Vận tải Văn Thành')"
                         class="w-full h-full object-cover">
                </div>
                <div class="p-5 sm:p-6 space-y-3">
                    <span class="text-[11px] font-bold uppercase text-brand-accent">${post.category}</span>
                    <h3 class="text-lg font-extrabold text-brand-primary leading-snug">${post.title}</h3>
                    <div class="text-[13.5px] text-slate-700 leading-relaxed space-y-2">
                        ${post.content}
                    </div>
                    <div class="pt-3 border-t border-slate-100 flex flex-wrap gap-2">
                        <a href="#form-bao-gia" onclick="closeArticleModal()"
                           class="px-4 py-2 rounded-lg bg-brand-primary text-white text-[12.5px] font-semibold">
                            Đặt xe ngay
                        </a>
                        <a href="tel:0774602973"
                           class="px-4 py-2 rounded-lg bg-brand-accent text-white text-[12.5px] font-semibold">
                            Hotline: 0774.602.973
                        </a>
                    </div>
                </div>
            `;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeArticleModal() {
            const modal = document.getElementById('articleModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        // Đóng modal khi bấm ra nền ngoài
        document.getElementById('quickViewModal').addEventListener('click', e => {
            if (e.target.id === 'quickViewModal') closeQuickView();
        });
        document.getElementById('articleModal').addEventListener('click', e => {
            if (e.target.id === 'articleModal') closeArticleModal();
        });

        // ---------------------------------------------------------
        // 9. XỬ LÝ FORM BÁO GIÁ TRANG CHỦ (Không dùng alert)
        // ---------------------------------------------------------
        document.getElementById('quoteForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const name = document.getElementById('qName').value.trim();
            const phone = document.getElementById('qPhone').value.trim();
            const service = document.getElementById('qService').value;
            const from = document.getElementById('qFrom').value.trim();
            const to = document.getElementById('qTo').value.trim();

            const fb = document.getElementById('quoteFeedback');
            fb.innerHTML = `
                <p class="font-bold text-emerald-900 mb-1"><i class="fa-solid fa-circle-check mr-1.5"></i>Đã tiếp nhận yêu cầu báo giá thành công!</p>
                <p>Cảm ơn <strong>${name}</strong> (${phone}). Vận tải Văn Thành đã nhận yêu cầu <strong>${service}</strong> tuyến <strong>${from} → ${to}</strong> và sẽ liên hệ báo giá trong ít phút. Cần xe gấp vui lòng gọi ngay <strong>0774.602.973</strong>.</p>
            `;
            fb.classList.remove('hidden');
            this.reset();
            showToast('Đã gửi yêu cầu báo giá thành công!');
        });

        // Khởi chạy ban đầu
        window.onload = function() {
            renderServices();
            updateCartUI();
            startAutoSlide();
        };
    </script>
</body>
</html>
