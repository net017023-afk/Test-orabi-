<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>إبراهيم عرابي | مصور محترف</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;900&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #d4af37;
            --secondary: #1a1a1a;
            --accent: #c9a227;
            --light: #f5f5f5;
            --dark: #0f0f0f;
            --text: #e0e0e0;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Cairo', sans-serif;
            background: var(--dark);
            color: var(--text);
            overflow-x: hidden;
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 20px 50px;
            background: rgba(15, 15, 15, 0.95);
            backdrop-filter: blur(10px);
            z-index: 1000;
            border-bottom: 1px solid rgba(212, 175, 55, 0.2);
            transition: all 0.3s ease;
        }

        nav.scrolled {
            padding: 15px 50px;
            background: rgba(15, 15, 15, 0.98);
        }

        .nav-container {
            max-width: 1400px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--primary);
            text-decoration: none;
            position: relative;
        }

        .logo::after {
            content: '';
            position: absolute;
            bottom: -5px;
            right: 0;
            width: 0;
            height: 2px;
            background: var(--primary);
            transition: width 0.3s ease;
        }

        .logo:hover::after {
            width: 100%;
        }

        .nav-links {
            display: flex;
            gap: 40px;
            list-style: none;
        }

        .nav-links a {
            color: var(--text);
            text-decoration: none;
            font-weight: 500;
            position: relative;
            transition: color 0.3s ease;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            right: 0;
            width: 0;
            height: 2px;
            background: var(--primary);
            transition: width 0.3s ease;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            background: linear-gradient(135deg, var(--dark) 0%, #1a1a2e 100%);
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><circle cx="50" cy="50" r="40" fill="none" stroke="%23d4af37" stroke-width="0.5" opacity="0.1"/></svg>');
            background-size: 100px 100px;
            animation: float 20s infinite linear;
        }

        @keyframes float {
            0% { transform: translateY(0) rotate(0deg); }
            100% { transform: translateY(-100px) rotate(360deg); }
        }

        .hero-content {
            text-align: center;
            z-index: 2;
            padding: 20px;
        }

        .hero h1 {
            font-size: 4.5rem;
            font-weight: 900;
            margin-bottom: 20px;
            background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 50%, #fff 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            animation: fadeInUp 1s ease;
        }

        .hero .subtitle {
            font-size: 1.8rem;
            color: var(--text);
            margin-bottom: 30px;
            font-weight: 300;
            animation: fadeInUp 1s ease 0.2s both;
        }

        .hero .tagline {
            font-size: 1.2rem;
            color: rgba(255,255,255,0.7);
            max-width: 600px;
            margin: 0 auto 40px;
            line-height: 1.8;
            animation: fadeInUp 1s ease 0.4s both;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .cta-button {
            display: inline-block;
            padding: 15px 40px;
            background: transparent;
            border: 2px solid var(--primary);
            color: var(--primary);
            text-decoration: none;
            font-weight: 600;
            font-size: 1.1rem;
            border-radius: 50px;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
            animation: fadeInUp 1s ease 0.6s both;
        }

        .cta-button::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: var(--primary);
            transition: left 0.3s ease;
            z-index: -1;
        }

        .cta-button:hover {
            color: var(--dark);
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(212, 175, 55, 0.3);
        }

        .cta-button:hover::before {
            left: 0;
        }

        .scroll-indicator {
            position: absolute;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%);
            animation: bounce 2s infinite;
        }

        .scroll-indicator i {
            font-size: 2rem;
            color: var(--primary);
        }

        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% { transform: translateX(-50%) translateY(0); }
            40% { transform: translateX(-50%) translateY(-20px); }
            60% { transform: translateX(-50%) translateY(-10px); }
        }

        /* About Section */
        .about {
            padding: 100px 50px;
            background: var(--secondary);
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            color: var(--primary);
            margin-bottom: 60px;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 80px;
            height: 3px;
            background: var(--primary);
            margin: 15px auto 0;
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
        }

        .about-text {
            font-size: 1.1rem;
            line-height: 2;
            color: rgba(255,255,255,0.8);
        }

        .about-text p {
            margin-bottom: 20px;
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 30px;
            margin-top: 40px;
        }

        .stat-item {
            text-align: center;
            padding: 20px;
            background: rgba(212, 175, 55, 0.1);
            border-radius: 10px;
            border: 1px solid rgba(212, 175, 55, 0.2);
            transition: transform 0.3s ease;
        }

        .stat-item:hover {
            transform: translateY(-5px);
            background: rgba(212, 175, 55, 0.15);
        }

        .stat-number {
            font-size: 2.5rem;
            font-weight: 700;
            color: var(--primary);
            display: block;
        }

        .stat-label {
            font-size: 0.9rem;
            color: rgba(255,255,255,0.6);
            margin-top: 5px;
        }

        .about-image {
            position: relative;
            text-align: center;
        }

        .about-image-placeholder {
            width: 100%;
            max-width: 400px;
            height: 500px;
            background: linear-gradient(135deg, #2a2a2a 0%, #1a1a1a 100%);
            border-radius: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            border: 2px dashed var(--primary);
            margin: 0 auto;
            position: relative;
            overflow: hidden;
        }

        .about-image-placeholder::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(45deg, transparent, rgba(212, 175, 55, 0.1), transparent);
            animation: shine 3s infinite;
        }

        @keyframes shine {
            0% { transform: translateX(-100%) translateY(-100%) rotate(45deg); }
            100% { transform: translateX(100%) translateY(100%) rotate(45deg); }
        }

        .about-image-placeholder i {
            font-size: 4rem;
            color: var(--primary);
            margin-bottom: 20px;
            z-index: 2;
        }

        .about-image-placeholder span {
            color: rgba(255,255,255,0.5);
            font-size: 1.1rem;
            z-index: 2;
        }

        /* Gallery Section */
        .gallery {
            padding: 100px 50px;
            background: var(--dark);
        }

        .gallery-filter {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-bottom: 50px;
            flex-wrap: wrap;
        }

        .filter-btn {
            padding: 10px 25px;
            background: transparent;
            border: 1px solid rgba(255,255,255,0.2);
            color: var(--text);
            cursor: pointer;
            border-radius: 25px;
            font-family: 'Cairo', sans-serif;
            font-size: 1rem;
            transition: all 0.3s ease;
        }

        .filter-btn:hover,
        .filter-btn.active {
            background: var(--primary);
            border-color: var(--primary);
            color: var(--dark);
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 25px;
            max-width: 1400px;
            margin: 0 auto;
        }

        .gallery-item {
            position: relative;
            aspect-ratio: 1;
            background: var(--secondary);
            border-radius: 15px;
            overflow: hidden;
            cursor: pointer;
            transition: all 0.4s ease;
            border: 1px solid rgba(255,255,255,0.1);
        }

        .gallery-item:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.4);
            border-color: var(--primary);
        }

        .gallery-item-placeholder {
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            background: linear-gradient(135deg, #1a1a1a 0%, #2a2a2a 100%);
            transition: all 0.3s ease;
        }

        .gallery-item:hover .gallery-item-placeholder {
            background: linear-gradient(135deg, #2a2a2a 0%, #1a1a1a 100%);
        }

        .gallery-item-placeholder i {
            font-size: 3rem;
            color: var(--primary);
            margin-bottom: 15px;
            opacity: 0.7;
        }

        .gallery-item-placeholder span {
            color: rgba(255,255,255,0.5);
            font-size: 0.9rem;
        }

        .gallery-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            padding: 30px;
            background: linear-gradient(to top, rgba(0,0,0,0.9), transparent);
            transform: translateY(100%);
            transition: transform 0.3s ease;
        }

        .gallery-item:hover .gallery-overlay {
            transform: translateY(0);
        }

        .gallery-title {
            font-size: 1.2rem;
            color: var(--primary);
            margin-bottom: 5px;
        }

        .gallery-category {
            font-size: 0.9rem;
            color: rgba(255,255,255,0.7);
        }

        /* Services Section */
        .services {
            padding: 100px 50px;
            background: var(--secondary);
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .service-card {
            background: rgba(255,255,255,0.03);
            padding: 40px 30px;
            border-radius: 20px;
            text-align: center;
            border: 1px solid rgba(255,255,255,0.1);
            transition: all 0.4s ease;
            position: relative;
            overflow: hidden;
        }

        .service-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, rgba(212, 175, 55, 0.1) 0%, transparent 100%);
            opacity: 0;
            transition: opacity 0.3s ease;
        }

        .service-card:hover::before {
            opacity: 1;
        }

        .service-card:hover {
            transform: translateY(-10px);
            border-color: var(--primary);
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
        }

        .service-icon {
            font-size: 3rem;
            color: var(--primary);
            margin-bottom: 20px;
            position: relative;
        }

        .service-title {
            font-size: 1.5rem;
            color: #fff;
            margin-bottom: 15px;
            position: relative;
        }

        .service-desc {
            color: rgba(255,255,255,0.7);
            line-height: 1.8;
            position: relative;
        }

        /* Contact Section */
        .contact {
            padding: 100px 50px;
            background: var(--dark);
            position: relative;
        }

        .contact::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 1px;
            background: linear-gradient(90deg, transparent, var(--primary), transparent);
        }

        .contact-content {
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
        }

        .contact-text {
            font-size: 1.2rem;
            color: rgba(255,255,255,0.8);
            margin-bottom: 50px;
            line-height: 1.8;
        }

        .contact-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-bottom: 50px;
        }

        .contact-item {
            padding: 30px;
            background: rgba(255,255,255,0.03);
            border-radius: 15px;
            border: 1px solid rgba(255,255,255,0.1);
            transition: all 0.3s ease;
        }

        .contact-item:hover {
            border-color: var(--primary);
            transform: translateY(-5px);
            background: rgba(212, 175, 55, 0.05);
        }

        .contact-icon {
            font-size: 2.5rem;
            color: var(--primary);
            margin-bottom: 15px;
        }

        .contact-label {
            font-size: 1.1rem;
            color: #fff;
            margin-bottom: 10px;
            font-weight: 600;
        }

        .contact-value {
            color: rgba(255,255,255,0.7);
            font-size: 1rem;
        }

        .contact-value a {
            color: var(--primary);
            text-decoration: none;
            transition: color 0.3s ease;
        }

        .contact-value a:hover {
            color: #fff;
        }

        .social-links {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 40px;
        }

        .social-link {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: rgba(255,255,255,0.05);
            border: 1px solid rgba(255,255,255,0.2);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--text);
            font-size: 1.3rem;
            transition: all 0.3s ease;
            text-decoration: none;
        }

        .social-link:hover {
            background: var(--primary);
            border-color: var(--primary);
            color: var(--dark);
            transform: translateY(-5px) rotate(360deg);
        }

        /* Footer */
        footer {
            padding: 30px 50px;
            background: var(--secondary);
            text-align: center;
            border-top: 1px solid rgba(255,255,255,0.1);
        }

        .footer-text {
            color: rgba(255,255,255,0.5);
            font-size: 0.9rem;
        }

        .footer-text span {
            color: var(--primary);
        }

        /* Responsive */
        @media (max-width: 768px) {
            nav {
                padding: 15px 20px;
            }

            .nav-links {
                display: none;
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .hero .subtitle {
                font-size: 1.2rem;
            }

            .about-content {
                grid-template-columns: 1fr;
                gap: 40px;
            }

            .stats {
                grid-template-columns: 1fr;
            }

            .gallery-grid {
                grid-template-columns: 1fr;
            }

            .services-grid,
            .contact-grid {
                grid-template-columns: 1fr;
            }
        }

        /* Loading Animation */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.8s ease;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav id="navbar">
        <div class="nav-container">
            <a href="#" class="logo">إبراهيم عرابي</a>
            <ul class="nav-links">
                <li><a href="#home">الرئيسية</a></li>
                <li><a href="#about">من أنا</a></li>
                <li><a href="#gallery">أعمالي</a></li>
                <li><a href="#services">خدماتي</a></li>
                <li><a href="#contact">تواصل معي</a></li>
            </ul>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-content">
            <h1>إبراهيم عرابي</h1>
            <p class="subtitle">مصور محترف</p>
            <p class="tagline">ألتقط اللحظات وأحولها إلى ذكريات خالدة. متخصص في التصوير الفوتوغرافي الاحترافي والفني.</p>
            <a href="#gallery" class="cta-button">شاهد أعمالي</a>
        </div>
        <div class="scroll-indicator">
            <i class="fas fa-chevron-down"></i>
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <div class="container">
            <h2 class="section-title fade-in">من أنا</h2>
            <div class="about-content">
                <div class="about-text fade-in">
                    <p>
                        أنا إبراهيم عرابي، مصور محترف بخبرة واسعة في مجال التصوير الفوتوغرافي. أؤمن بأن كل صورة تحكي قصة، وأن اللحظة الجميلة تستحق أن تُحفظ للأبد.
                    </p>
                    <p>
                        أعمل في مجالات متعددة تشمل التصوير الفني، تصوير المناسبات، تصوير المنتجات، والبورتريه. أسعى دائماً لتقديم أعلى مستويات الجودة والإبداع في كل عمل أقوم به.
                    </p>
                    <div class="stats">
                        <div class="stat-item">
                            <span class="stat-number">+500</span>
                            <span class="stat-label">عمل منفذ</span>
                        </div>
                        <div class="stat-item">
                            <span class="stat-number">+50</span>
                            <span class="stat-label">عميل سعيد</span>
                        </div>
                        <div class="stat-item">
                            <span class="stat-number">5+</span>
                            <span class="stat-label">سنوات خبرة</span>
                        </div>
                    </div>
                </div>
                <div class="about-image fade-in">
                    <div class="about-image-placeholder">
                        <i class="fas fa-user"></i>
                        <span>ضع صورتك هنا</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Gallery Section -->
    <section class="gallery" id="gallery">
        <div class="container">
            <h2 class="section-title fade-in">معرض أعمالي</h2>
            <div class="gallery-filter fade-in">
                <button class="filter-btn active" onclick="filterGallery('all')">الكل</button>
                <button class="filter-btn" onclick="filterGallery('portrait')">بورتريه</button>
                <button class="filter-btn" onclick="filterGallery('events')">مناسبات</button>
                <button class="filter-btn" onclick="filterGallery('nature')">طبيعة</button>
                <button class="filter-btn" onclick="filterGallery('product')">منتجات</button>
            </div>
            <div class="gallery-grid" id="galleryGrid">
                <div class="gallery-item" data-category="portrait">
                    <div class="gallery-item-placeholder">
                        <i class="fas fa-image"></i>
                        <span>صورة 1</span>
                    </div>
                    <div class="gallery-overlay">
                        <h3 class="gallery-title">بورتريه فني</h3>
                        <p class="gallery-category">بورتريه</p>
                    </div>
                </div>
                <div class="gallery-item" data-category="events">
                    <div class="gallery-item-placeholder">
                        <i class="fas fa-image"></i>
                        <span>صورة 2</span>
                    </div>
                    <div class="gallery-overlay">
                        <h3 class="gallery-title">حفل زفاف</h3>
                        <p class="gallery-category">مناسبات</p>
                    </div>
                </div>
                <div class="gallery-item" data-category="nature">
                    <div class="gallery-item-placeholder">
                        <i class="fas fa-image"></i>
                        <span>صورة 3</span>
                    </div>
                    <div class="gallery-overlay">
                        <h3 class="gallery-title">مناظر طبيعية</h3>
                        <p class="gallery-category">طبيعة</p>
                    </div>
                </div>
                <div class="gallery-item" data-category="product">
                    <div class="gallery-item-placeholder">
                        <i class="fas fa-image"></i>
                        <span>صورة 4</span>
                    </div>
                    <div class="gallery-overlay">
                        <h3 class="gallery-title">تصوير منتجات</h3>
                        <p class="gallery-category">منتجات</p>
                    </div>
                </div>
                <div class="gallery-item" data-category="portrait">
                    <div class="gallery-item-placeholder">
                        <i class="fas fa-image"></i>
                        <span>صورة 5</span>
                    </div>
                    <div class="gallery-overlay">
                        <h3 class="gallery-title">جلسة تصوير</h3>
                        <p class="gallery-category">بورتريه</p>
                    </div>
                </div>
                <div class="gallery-item" data-category="events">
                    <div class="gallery-item-placeholder">
                        <i class="fas fa-image"></i>
                        <span>صورة 6</span>
                    </div>
                    <div class="gallery-overlay">
                        <h3 class="gallery-title">مناسبة خاصة</h3>
                        <p class="gallery-category">مناسبات</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="services">
        <div class="container">
            <h2 class="section-title fade-in">خدماتي</h2>
            <div class="services-grid">
                <div class="service-card fade-in">
                    <div class="service-icon">
                        <i class="fas fa-camera"></i>
                    </div>
                    <h3 class="service-title">تصوير البورتريه</h3>
                    <p class="service-desc">جلسات تصوير شخصية واحترافية تبرز شخصيتك بأفضل صورة</p>
                </div>
                <div class="service-card fade-in">
                    <div class="service-icon">
                        <i class="fas fa-ring"></i>
                    </div>
                    <h3 class="service-title">تصوير المناسبات</h3>
                    <p class="service-desc">تغطية كاملة لحفلات الزفاف والخطوبة والمناسبات الخاصة</p>
                </div>
                <div class="service-card fade-in">
                    <div class="service-icon">
                        <i class="fas fa-box-open"></i>
                    </div>
                    <h3 class="service-title">تصوير المنتجات</h3>
                    <p class="service-desc">صور احترافية للمنتجات تساعد في تسويق علامتك التجارية</p>
                </div>
                <div class="service-card fade-in">
                    <div class="service-icon">
                        <i class="fas fa-building"></i>
                    </div>
                    <h3 class="service-title">تصوير تجاري</h3>
                    <p class="service-desc">حلول تصوير متكاملة للشركات والمؤسسات</p>
                </div>
                <div class="service-card fade-in">
                    <div class="service-icon">
                        <i class="fas fa-mountain"></i>
                    </div>
                    <h3 class="service-title">تصوير الطبيعة</h3>
                    <p class="service-desc">لقطات فنية للمناظر الطبيعية والمعالم السياحية</p>
                </div>
                <div class="service-card fade-in">
                    <div class="service-icon">
                        <i class="fas fa-video"></i>
                    </div>
                    <h3 class="service-title">مونتاج الفيديو</h3>
                    <p class="service-desc">تحرير ومونتاج احترافي للفيديوهات والمقاطع</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="container">
            <h2 class="section-title fade-in">تواصل معي</h2>
            <div class="contact-content">
                <p class="contact-text fade-in">
                    جاهز لتحويل لحظاتك إلى ذكريات خالدة؟ تواصل معي الآن لمناقشة مشروعك التصويري
                </p>
                <div class="contact-grid">
                    <div class="contact-item fade-in">
                        <div class="contact-icon">
                            <i class="fas fa-phone"></i>
                        </div>
                        <h3 class="contact-label">الهاتف</h3>
                        <p class="contact-value">
                            <a href="tel:+201234567890">+20 123 456 7890</a>
                        </p>
                    </div>
                    <div class="contact-item fade-in">
                        <div class="contact-icon">
                            <i class="fas fa-envelope"></i>
                        </div>
                        <h3 class="contact-label">البريد الإلكتروني</h3>
                        <p class="contact-value">
                            <a href="mailto:ibrahim@example.com">ibrahim@example.com</a>
                        </p>
                    </div>
                    <div class="contact-item fade-in">
                        <div class="contact-icon">
                            <i class="fas fa-map-marker-alt"></i>
                        </div>
                        <h3 class="contact-label">الموقع</h3>
                        <p class="contact-value">القاهرة، مصر</p>
                    </div>
                </div>
                <div class="social-links fade-in">
                    <a href="#" class="social-link" title="Instagram">
                        <i class="fab fa-instagram"></i>
                    </a>
                    <a href="#" class="social-link" title="Facebook">
                        <i class="fab fa-facebook-f"></i>
                    </a>
                    <a href="#" class="social-link" title="Twitter">
                        <i class="fab fa-twitter"></i>
                    </a>
                    <a href="#" class="social-link" title="WhatsApp">
                        <i class="fab fa-whatsapp"></i>
                    </a>
                    <a href="#" class="social-link" title="Behance">
                        <i class="fab fa-behance"></i>
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p class="footer-text">
            جميع الحقوق محفوظة © 2024 <span>إبراهيم عرابي</span>
        </p>
    </footer>

    <script>
        // Navbar scroll effect
        window.addEventListener('scroll', function() {
            const navbar = document.getElementById('navbar');
            if (window.scrollY > 50) {
                navbar.classList.add('scrolled');
            } else {
                navbar.classList.remove('scrolled');
            }
        });

        // Smooth scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Gallery filter
        function filterGallery(category) {
            const items = document.querySelectorAll('.gallery-item');
            const buttons = document.querySelectorAll('.filter-btn');

            buttons.forEach(btn => {
                btn.classList.remove('active');
                if (btn.textContent.includes(getCategoryName(category))) {
                    btn.classList.add('active');
                }
            });

            items.forEach(item => {
                if (category === 'all' || item.dataset.category === category) {
                    item.style.display = 'block';
                    setTimeout(() => {
                        item.style.opacity = '1';
                        item.style.transform = 'scale(1)';
                    }, 10);
                } else {
                    item.style.opacity = '0';
                    item.style.transform = 'scale(0.8)';
                    setTimeout(() => {
                        item.style.display = 'none';
                    }, 300);
                }
            });
        }

        function getCategoryName(cat) {
            const names = {
                'all': 'الكل',
                'portrait': 'بورتريه',
                'events': 'مناسبات',
                'nature': 'طبيعة',
                'product': 'منتجات'
            };
            return names[cat] || 'الكل';
        }

        // Fade in animation on scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver(function(entries) {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.fade-in').forEach(el => {
            observer.observe(el);
        });

        // Gallery item click - placeholder for lightbox
        document.querySelectorAll('.gallery-item').forEach(item => {
            item.addEventListener('click', function() {
                // Here you can add a lightbox functionality
                alert('هنا يمكنك إضافة صورة حقيقية مع عرض Lightbox');
            });
        });
    </script>
</body>
</html>
