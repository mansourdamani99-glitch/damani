<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>الحقني | المساعدة العاجلة على الطريق - الفضاء الذكي</title>
    <!-- Fonts & Icons -->
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <!-- Supabase JS -->
    <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Cairo', sans-serif;
            background: radial-gradient(ellipse at 30% 40%, #0a0f1e, #03050b);
            color: #eef5ff;
            scroll-behavior: smooth;
            overflow-x: hidden;
            position: relative;
        }

        .stars {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .star {
            position: absolute;
            background-color: #fff;
            border-radius: 50%;
            opacity: 0.8;
            box-shadow: 0 0 8px rgba(255,255,200,0.8);
            animation: floatStar linear infinite;
        }

        @keyframes floatStar {
            0% {
                transform: translateY(0vh) translateX(0) rotate(0deg);
                opacity: 0.3;
            }
            50% {
                opacity: 1;
            }
            100% {
                transform: translateY(100vh) translateX(20px) rotate(360deg);
                opacity: 0.2;
            }
        }

        @keyframes twinkle {
            0% { opacity: 0.2; transform: scale(1);}
            100% { opacity: 1; transform: scale(1.3);}
        }

        .container {
            position: relative;
            z-index: 2;
            max-width: 1400px;
            margin: 0 auto;
            padding: 1rem 2rem;
        }

        .glow-text {
            text-shadow: 0 0 6px #b0f0ff, 0 0 12px #4effdc, 0 0 20px #00a6c4;
            transition: all 0.3s ease;
        }

        h1, h2, h3, .logo {
            font-weight: 700;
        }

        h2 {
            font-size: 2rem;
            margin-bottom: 1rem;
            border-right: 4px solid #0ff;
            padding-right: 1rem;
            display: inline-block;
            text-shadow: 0 0 5px cyan;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            background: rgba(0,0,0,0.65);
            backdrop-filter: blur(12px);
            border-radius: 60px;
            padding: 0.8rem 2rem;
            margin-bottom: 2rem;
            border: 1px solid rgba(0,255,255,0.2);
            box-shadow: 0 0 20px rgba(0,180,220,0.2);
        }

        .logo i {
            font-size: 2rem;
            color: #0ff;
            margin-left: 0.5rem;
        }

        .nav-links {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
        }

        .nav-links a {
            color: #eef5ff;
            text-decoration: none;
            font-weight: 500;
            padding: 0.5rem 1rem;
            border-radius: 40px;
            transition: 0.2s;
            letter-spacing: 0.5px;
            position: relative;
        }

        .nav-links a:hover, .nav-links a.active {
            background: rgba(0, 255, 255, 0.2);
            text-shadow: 0 0 6px cyan;
            box-shadow: 0 0 10px rgba(0,255,255,0.4);
        }

        .page {
            display: none;
            animation: fadeSlide 0.5s ease-out;
            background: rgba(8, 12, 25, 0.55);
            backdrop-filter: blur(2px);
            border-radius: 2rem;
            padding: 2rem;
            margin-top: 1rem;
            border: 1px solid rgba(0, 255, 255, 0.25);
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
        }

        .active-page {
            display: block;
        }

        @keyframes fadeSlide {
            from { opacity: 0; transform: translateY(15px);}
            to { opacity: 1; transform: translateY(0);}
        }

        .services-grid, .features-grid, .faq-grid, .solutions-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 1.8rem;
            margin-top: 2rem;
        }

        .card {
            background: rgba(0, 0, 0, 0.65);
            backdrop-filter: blur(5px);
            border-radius: 1.5rem;
            padding: 1.5rem;
            transition: 0.25s;
            border: 1px solid rgba(0, 255, 255, 0.3);
            box-shadow: 0 8px 20px rgba(0,0,0,0.5);
        }

        .card i {
            font-size: 2.5rem;
            color: #0ff;
            margin-bottom: 1rem;
        }

        .card h3 {
            margin-bottom: 0.8rem;
            font-size: 1.5rem;
        }

        .card p {
            color: #ccddf8;
            line-height: 1.5;
        }

        .card:hover {
            transform: translateY(-8px);
            border-color: #0ff;
            box-shadow: 0 0 25px rgba(0,255,255,0.4);
        }

        .benefits-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
            gap: 1.8rem;
            margin-top: 2rem;
        }
        .benefit-card {
            background: rgba(15, 25, 45, 0.35);
            backdrop-filter: blur(12px);
            border-radius: 1.8rem;
            padding: 1.5rem;
            text-align: center;
            border: 1px solid rgba(0, 255, 255, 0.4);
            transition: all 0.3s cubic-bezier(0.2, 0.9, 0.4, 1.1);
            animation: glowPulse 2.5s infinite ease-in-out;
            box-shadow: 0 0 15px rgba(0, 255, 255, 0.2);
        }
        .benefit-card:hover {
            transform: scale(1.02);
            border-color: #0ff;
            box-shadow: 0 0 35px rgba(0, 255, 255, 0.7);
            animation: none;
        }
        @keyframes glowPulse {
            0% {
                border-color: rgba(0, 255, 255, 0.2);
                box-shadow: 0 0 5px rgba(0, 255, 255, 0.1);
                background: rgba(15, 25, 45, 0.25);
            }
            50% {
                border-color: rgba(0, 255, 255, 0.9);
                box-shadow: 0 0 25px rgba(0, 255, 255, 0.6);
                background: rgba(20, 40, 70, 0.45);
            }
            100% {
                border-color: rgba(0, 255, 255, 0.2);
                box-shadow: 0 0 5px rgba(0, 255, 255, 0.1);
                background: rgba(15, 25, 45, 0.25);
            }
        }
        .benefit-card p {
            font-size: 1rem;
            font-weight: 500;
            letter-spacing: 0.3px;
            color: #eef5ff;
            text-shadow: 0 0 5px rgba(0,255,255,0.5);
        }
        .benefit-card i {
            font-size: 2rem;
            color: #0ff;
            margin-bottom: 0.8rem;
            display: inline-block;
            filter: drop-shadow(0 0 6px cyan);
        }

        .btn {
            background: linear-gradient(95deg, #00b8b0, #0088aa);
            border: none;
            padding: 0.7rem 1.4rem;
            border-radius: 2rem;
            font-family: 'Cairo', sans-serif;
            font-weight: bold;
            color: white;
            cursor: pointer;
            transition: 0.2s;
            box-shadow: 0 0 8px cyan;
            font-size: 1rem;
        }

        .btn-outline {
            background: transparent;
            border: 1px solid #0ff;
            color: #0ff;
        }

        .btn:hover {
            transform: scale(1.02);
            background: #00d4ff;
            color: #010101;
            box-shadow: 0 0 15px cyan;
        }

        .modern-input, .modern-textarea {
            width: 100%;
            padding: 0.9rem 1.5rem;
            margin: 0.8rem 0;
            background: rgba(20, 30, 55, 0.5);
            backdrop-filter: blur(8px);
            border: 1px solid rgba(0, 255, 200, 0.6);
            border-radius: 60px;
            color: #ffffff;
            font-family: 'Cairo', sans-serif;
            font-size: 1rem;
            transition: all 0.3s ease;
            outline: none;
            box-shadow: 0 0 8px rgba(0, 255, 200, 0.2);
        }
        .modern-textarea {
            border-radius: 2rem;
            resize: vertical;
        }
        .modern-input:focus, .modern-textarea:focus {
            border-color: #0ff;
            background: rgba(30, 50, 85, 0.7);
            box-shadow: 0 0 20px rgba(0, 255, 255, 0.5);
            transform: scale(1.01);
        }

        .footer-social {
            margin-top: 3rem;
            background: rgba(0,0,0,0.7);
            backdrop-filter: blur(12px);
            border-radius: 2rem;
            padding: 2rem;
            border: 1px solid rgba(0,255,255,0.3);
            text-align: center;
        }
        .social-icons {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin: 1.5rem 0;
            flex-wrap: wrap;
        }
        .social-icons a {
            color: #0ff;
            font-size: 2rem;
            transition: 0.2s;
            display: inline-block;
        }
        .social-icons a:hover {
            transform: scale(1.2);
            text-shadow: 0 0 15px cyan;
            color: white;
        }
        .contact-info p {
            margin: 0.5rem 0;
            font-size: 1rem;
        }
        hr {
            border-color: rgba(0,255,255,0.3);
            margin: 1rem 0;
        }

        .order-list {
            background: rgba(0,0,0,0.5);
            border-radius: 1rem;
            padding: 1rem;
        }

        .order-item {
            border-bottom: 1px solid cyan;
            padding: 1rem;
            margin-bottom: 0.5rem;
        }

        @media (max-width: 780px) {
            .container { padding: 1rem; }
            nav { flex-direction: column; gap: 1rem; }
            h2 { font-size: 1.6rem; }
        }

        .status-badge {
            display: inline-block;
            padding: 0.2rem 1rem;
            border-radius: 30px;
            font-size: 0.75rem;
            font-weight: bold;
        }
        .status-pending { background: #f0b400; color: #1e1a00; }
        .status-progress { background: #0a6eff; color: white; }
        .status-completed { background: #00cc88; color: #002b1a; }
        .status-cancelled { background: #aa2e4e; color: white; }
        
        .extra-sections {
            margin-top: 3rem;
            display: flex;
            flex-direction: column;
            gap: 2rem;
        }
        .info-block {
            background: rgba(5, 10, 25, 0.7);
            border-radius: 1.8rem;
            padding: 1.8rem;
            border: 1px solid rgba(0, 255, 255, 0.2);
            transition: 0.3s;
        }
        .info-block h3 {
            font-size: 1.8rem;
            margin-bottom: 1rem;
            color: #0ff;
        }
        .solutions-grid div {
            padding: 0.5rem;
            font-size: 1rem;
        }

        .developers-section {
            display: flex;
            justify-content: center;
            gap: 2.5rem;
            flex-wrap: wrap;
            margin: 1.5rem 0;
            padding: 1rem;
            background: rgba(0, 0, 0, 0.3);
            border-radius: 3rem;
            border: 1px dashed rgba(0,255,255,0.4);
        }
        .dev-card {
            display: flex;
            align-items: center;
            gap: 0.8rem;
            background: rgba(0, 20, 40, 0.6);
            backdrop-filter: blur(10px);
            padding: 0.6rem 1.8rem;
            border-radius: 3rem;
            border: 1px solid rgba(0,255,200,0.5);
            transition: 0.2s;
        }
        .dev-card:hover {
            transform: scale(1.05);
            box-shadow: 0 0 20px cyan;
        }
        .fading-star {
            display: inline-block;
            font-size: 1.4rem;
            color: #ffdd44;
            text-shadow: 0 0 8px gold;
            animation: starFade 1.8s infinite ease-in-out;
        }
        @keyframes starFade {
            0% { opacity: 0.2; transform: scale(0.8); text-shadow: 0 0 2px gold;}
            50% { opacity: 1; transform: scale(1.3); text-shadow: 0 0 15px #ffaa33;}
            100% { opacity: 0.2; transform: scale(0.8); text-shadow: 0 0 2px gold;}
        }
        .dev-name {
            font-size: 1.3rem;
            font-weight: 600;
            background: linear-gradient(135deg, #aaffff, #00d4ff);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            letter-spacing: 0.5px;
        }
        .auth-status {
            background: rgba(0,255,255,0.15);
            padding: 0.5rem 1rem;
            border-radius: 40px;
            font-size: 0.9rem;
        }
        .auth-status button {
            background: transparent;
            border: 1px solid #0ff;
            color: #0ff;
            padding: 0.2rem 0.8rem;
            border-radius: 30px;
            cursor: pointer;
            margin-right: 0.5rem;
        }
        .auth-status button:hover {
            background: #0ff;
            color: #000;
        }
        .user-card {
            background: rgba(0,255,255,0.1);
            border-radius: 1rem;
            padding: 1rem;
            margin-bottom: 1rem;
            text-align: center;
        }
    </style>
</head>
<body>
<div class="stars" id="starsContainer"></div>
<div class="container">
    <nav>
        <div class="logo glow-text"><i class="fas fa-car-crash"></i> الحقني</div>
        <div class="nav-links" id="navLinks">
            <a href="#" data-page="home" class="active">🏠 الرئيسية</a>
            <a href="#" data-page="services">🛠️ الخدمات</a>
            <a href="#" data-page="request">📢 طلب مساعدة</a>
            <a href="#" data-page="myorders">📋 طلباتي</a>
            <a href="#" data-page="features">✨ الميزات</a>
            <a href="#" data-page="faq">❓ الأسئلة</a>
            <a href="#" data-page="contact">📞 تواصل</a>
        </div>
    </nav>

    <!-- PAGE: HOME -->
    <div id="home" class="page active-page">
        <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; margin-bottom: 1rem;">
            <h2 class="glow-text">⭐ مرحباً بك في الحقني</h2>
            <div id="authStatus" class="auth-status">🔐 جاري التحميل...</div>
        </div>

        <!-- تسجيل الدخول / إنشاء حساب -->
        <div class="card" style="max-width: 500px; margin: 0 auto 2rem auto;">
            <div style="display: flex; gap: 1rem; margin-bottom: 1rem; border-bottom: 1px solid rgba(0,255,255,0.3); padding-bottom: 0.5rem;">
                <button id="showLoginBtn" class="btn-outline btn" style="flex:1;">تسجيل الدخول</button>
                <button id="showSignupBtn" class="btn-outline btn" style="flex:1;">إنشاء حساب</button>
            </div>
            <div id="loginBox">
                <input type="email" id="loginEmail" placeholder="البريد الإلكتروني" class="modern-input">
                <input type="password" id="loginPassword" placeholder="كلمة المرور" class="modern-input">
                <button id="doLoginBtn" class="btn" style="width:100%">دخول</button>
            </div>
            <div id="signupBox" style="display:none;">
                <input type="text" id="signupName" placeholder="الاسم الكامل" class="modern-input">
                <input type="email" id="signupEmail" placeholder="البريد الإلكتروني" class="modern-input">
                <input type="tel" id="signupPhone" placeholder="رقم الهاتف" class="modern-input">
                <input type="password" id="signupPassword" placeholder="كلمة المرور" class="modern-input">
                <button id="doSignupBtn" class="btn" style="width:100%">إنشاء حساب</button>
            </div>
            <div id="authMessage" style="margin-top: 0.5rem; font-size: 0.8rem; text-align: center; color: #ffaa66;"></div>
        </div>

        <p style="font-size:1.2rem; margin-top:1rem;">تطبيق المساعدة العاجلة للسيارات والشاحنات في الجزائر — 24 ساعة، سرعة فائقة، خدمات متكاملة.</p>
        <div class="services-grid" style="margin-top:2rem;">
            <div class="card"><i class="fas fa-wrench"></i><h3>ميكانيكي متنقل</h3><p>إصلاح عاجل في موقع العطل.</p></div>
            <div class="card"><i class="fas fa-gas-pump"></i><h3>توصيل وقود</h3><p>نفذ البنزين؟ نوصل لك الوقود أينما كنت.</p></div>
            <div class="card"><i class="fas fa-oil-can"></i><h3>زيوت وقطع غيار</h3><p>توصيل الزيوت المناسبة وقطع الغيار.</p></div>
            <div class="card"><i class="fas fa-truck"></i><h3>ديبناج (سحب)</h3><p>شاحنة رفع لنقل سيارتك إلى أقرب ورشة.</p></div>
        </div>
        <div style="margin-top:2rem;text-align:center;">
            <button class="btn" id="quickRequestBtnHome">📱 اطلب المساعدة الآن</button>
        </div>

        <div class="extra-sections">
            <div class="info-block">
                <h3><i class="fas fa-lightbulb"></i> فكرة الموقع ورؤيته</h3>
                <p>“الحقني” هو منصة جزائرية ذكية تربط السائقين (شاحنات وسيارات) بأسرع مزودي خدمات الطوارئ على الطريق.</p>
            </div>
        </div>
    </div>

    <!-- SERVICES PAGE -->
    <div id="services" class="page">
        <h2 class="glow-text">🚛 جميع الخدمات</h2>
        <div class="services-grid">
            <div class="card"><i class="fas fa-tools"></i><h3>إصلاح ميكانيكي</h3><p>ميكانيكي محترف يصل إلى موقعك خلال دقائق.</p></div>
            <div class="card"><i class="fas fa-tint"></i><h3>توصيل الزيوت</h3><p>زيت محرك حسب الطلب.</p></div>
            <div class="card"><i class="fas fa-charging-station"></i><h3>توصيل الوقود</h3><p>بنزين، ديزل — نصل لأي مكان.</p></div>
            <div class="card"><i class="fas fa-car-battery"></i><h3>بطارية وقطع غيار</h3><p>توصيل بطاريات، إطارات.</p></div>
            <div class="card"><i class="fas fa-truck-moving"></i><h3>خدمة السحب</h3><p>سيارة ديبناج مجهزة.</p></div>
        </div>
    </div>

    <!-- REQUEST PAGE -->
    <div id="request" class="page">
        <h2 class="glow-text">📢 طلب مساعدة فورية</h2>
        <div class="card" style="max-width:700px; margin:1rem auto;">
            <div id="requestWarning" style="background:#aa3333; padding:0.5rem; border-radius:1rem; margin-bottom:1rem; display:none;"></div>
            <form id="helpRequestForm">
                <label>نوع الخدمة *</label>
                <select id="serviceType" required class="modern-input">
                    <option value="ميكانيكي متنقل">🔧 ميكانيكي متنقل</option>
                    <option value="توصيل وقود">⛽ توصيل وقود</option>
                    <option value="توصيل زيوت">🛢️ توصيل زيوت</option>
                    <option value="قطع غيار">⚙️ قطع غيار</option>
                    <option value="ديبناج (سحب)">🚚 ديبناج / سحب</option>
                </select>
                <label>وصف المشكلة</label>
                <textarea rows="2" id="problemDesc" placeholder="مثال: السيارة لا تدور..." class="modern-textarea"></textarea>
                <label>رقم هاتفك *</label>
                <input type="tel" id="phoneReq" placeholder="05xxxxxxxx" required class="modern-input">
                <label>الموقع الجغرافي</label>
                <div style="display:flex; gap:0.5rem; flex-wrap:wrap;">
                    <button type="button" id="getLocationBtn" class="btn btn-outline" style="flex:1"><i class="fas fa-location-dot"></i> 📍 تحديد موقعي</button>
                    <input type="text" id="locationLink" placeholder="رابط الخريطة أو العنوان" class="modern-input" style="flex:2">
                </div>
                <p id="locationMsg" style="font-size:0.8rem; color:#aaf"></p>
                <button type="submit" class="btn" style="width:100%; margin-top:1rem;">✨ إرسال الطلب ✨</button>
            </form>
        </div>
    </div>

    <!-- MY ORDERS -->
    <div id="myorders" class="page">
        <h2 class="glow-text">📋 طلباتي</h2>
        <div id="ordersContainer" class="order-list"><p style="text-align:center;">✨ جاري تحميل الطلبات... ✨</p></div>
        <button id="refreshOrdersBtn" class="btn btn-outline" style="margin-top:1rem;">🔄 تحديث الطلبات</button>
    </div>

    <!-- FEATURES -->
    <div id="features" class="page">
        <h2 class="glow-text">💎 مميزات التطبيق</h2>
        <div class="features-grid">
            <div class="card"><i class="fas fa-bolt"></i><h3>هز الهاتف</h3><p>هز جهازك لفتح طلب مساعدة بسرعة.</p></div>
            <div class="card"><i class="fas fa-moon"></i><h3>وضع ليلي</h3><p>واجهة مريحة مع نجوم متلألئة.</p></div>
            <div class="card"><i class="fas fa-chart-line"></i><h3>متابعة الطلبات</h3><p>حالة الطلب محدثة من قاعدة البيانات.</p></div>
        </div>
    </div>

    <!-- FAQ -->
    <div id="faq" class="page">
        <h2 class="glow-text">❓ الأسئلة الشائعة</h2>
        <div class="faq-grid">
            <div class="card"><h3>كيف أطلب المساعدة؟</h3><p>سجل دخولك أولاً، ثم اذهب إلى صفحة طلب مساعدة.</p></div>
            <div class="card"><h3>هل التطبيق مجاني؟</h3><p>نعم، جميع الخدمات مجانية.</p></div>
        </div>
    </div>

    <!-- CONTACT PAGE -->
    <div id="contact" class="page">
        <h2 class="glow-text">📞 تواصل مع فريق الحقني</h2>
        <div class="card">
            <p><i class="fas fa-envelope"></i> البريد الإلكتروني: support@alhaqni.com</p>
            <div class="developers-section">
                <div class="dev-card"><span class="fading-star">⭐</span><span class="dev-name">دماني نعيمة</span></div>
                <div class="dev-card"><span class="fading-star">⭐</span><span class="dev-name">بلعدل فاطيمة</span></div>
            </div>
            <hr>
            <h3>الإبلاغ عن مشكلة</h3>
            <form id="reportIssue">
                <textarea rows="3" placeholder="تفاصيل المشكلة..." id="reportMsg" class="modern-textarea" required></textarea>
                <button type="submit" class="btn">إرسال التبليغ</button>
            </form>
        </div>
    </div>

    <div class="footer-social">
        <div class="social-icons">
            <a href="#"><i class="fab fa-facebook-f"></i></a>
            <a href="#"><i class="fab fa-instagram"></i></a>
            <a href="#"><i class="fab fa-twitter"></i></a>
        </div>
        <p>© 2025 الحقني — مساعدة الطريق بلا حدود</p>
    </div>
</div>

<script>
    // ==================== SUPABASE SETUP ====================
    const SUPABASE_URL = 'https://mpbnwlzlxnqkhugdxmtb.supabase.co';
    const SUPABASE_ANON_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Im1wYm53bHpseG5xa2h1Z2R4bXRiIiwicm9sZSI6ImFub24iLCJpYXQiOjE3Nzc1NTE4MjEsImV4cCI6MjA5MzEyNzgyMX0.l5GJ4Wiol38evG7GSX8GzENwyC_tKWd0-P4Y1gZ9kyI';
    
    const supabase = window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
    
    let currentUser = null;

    // ==================== AUTH UI ====================
    const authStatusDiv = document.getElementById('authStatus');
    const loginBox = document.getElementById('loginBox');
    const signupBox = document.getElementById('signupBox');
    const authMessage = document.getElementById('authMessage');

    document.getElementById('showLoginBtn').addEventListener('click', () => {
        loginBox.style.display = 'block';
        signupBox.style.display = 'none';
    });
    document.getElementById('showSignupBtn').addEventListener('click', () => {
        loginBox.style.display = 'none';
        signupBox.style.display = 'block';
    });

    // تسجيل الدخول
    document.getElementById('doLoginBtn').addEventListener('click', async () => {
        const email = document.getElementById('loginEmail').value;
        const password = document.getElementById('loginPassword').value;
        if (!email || !password) {
            authMessage.innerHTML = '⚠️ الرجاء ملء جميع الحقول';
            return;
        }
        const { data, error } = await supabase.auth.signInWithPassword({ email, password });
        if (error) {
            authMessage.innerHTML = '❌ ' + error.message;
            return;
        }
        authMessage.innerHTML = '✅ تم تسجيل الدخول بنجاح!';
        currentUser = data.user;
        updateAuthUI();
        await loadOrders();
    });

    // إنشاء حساب
    document.getElementById('doSignupBtn').addEventListener('click', async () => {
        const fullName = document.getElementById('signupName').value;
        const email = document.getElementById('signupEmail').value;
        const phone = document.getElementById('signupPhone').value;
        const password = document.getElementById('signupPassword').value;
        if (!fullName || !email || !phone || !password) {
            authMessage.innerHTML = '⚠️ الرجاء ملء جميع الحقول';
            return;
        }
        const { data, error } = await supabase.auth.signUp({ email, password });
        if (error) {
            authMessage.innerHTML = '❌ ' + error.message;
            return;
        }
        if (data.user) {
            // إضافة بيانات المستخدم إلى جدول users
            const { error: insertError } = await supabase
                .from('users')
                .insert([{ id: data.user.id, email: email, full_name: fullName, phone: phone }]);
            if (insertError) console.error('Insert error:', insertError);
        }
        authMessage.innerHTML = '✅ تم إنشاء الحساب! يمكنك تسجيل الدخول الآن.';
        document.getElementById('showLoginBtn').click();
        document.getElementById('signupName').value = '';
        document.getElementById('signupEmail').value = '';
        document.getElementById('signupPhone').value = '';
        document.getElementById('signupPassword').value = '';
    });

    // تسجيل الخروج
    window.logout = async () => {
        await supabase.auth.signOut();
        currentUser = null;
        updateAuthUI();
        renderOrdersList([]);
        authMessage.innerHTML = 'تم تسجيل الخروج';
    };

    function updateAuthUI() {
        if (currentUser) {
            authStatusDiv.innerHTML = `👤 ${currentUser.email} <button onclick="logout()">تسجيل خروج</button>`;
        } else {
            authStatusDiv.innerHTML = '🔐 غير مسجل دخول';
        }
    }

    // التحقق من الجلسة الحالية
    async function checkSession() {
        const { data: { session } } = await supabase.auth.getSession();
        if (session) {
            currentUser = session.user;
            updateAuthUI();
            await loadOrders();
        } else {
            renderOrdersList([]);
        }
    }

    // ==================== ORDERS FUNCTIONS ====================
    async function loadOrders() {
        if (!currentUser) {
            renderOrdersList([]);
            return;
        }
        const { data, error } = await supabase
            .from('requests')
            .select('*')
            .eq('user_id', currentUser.id)
            .order('created_at', { ascending: false });
        
        if (error) {
            console.error('Error loading orders:', error);
            renderOrdersList([]);
        } else {
            renderOrdersList(data || []);
        }
    }

    function renderOrdersList(orders) {
        const container = document.getElementById('ordersContainer');
        if (!container) return;
        if (!orders || orders.length === 0) {
            container.innerHTML = '<p style="text-align:center;">✨ لا توجد طلبات بعد. قم بتقديم طلب جديد ✨</p>';
            return;
        }
        container.innerHTML = '';
        orders.forEach(order => {
            let statusClass = '';
            if (order.status === 'pending') statusClass = 'status-pending';
            else if (order.status === 'in_progress') statusClass = 'status-progress';
            else if (order.status === 'completed') statusClass = 'status-completed';
            else if (order.status === 'cancelled') statusClass = 'status-cancelled';
            let statusText = { pending: 'قيد الانتظار', in_progress: 'قيد التنفيذ', completed: 'مكتمل', cancelled: 'ملغي' }[order.status] || 'قيد الانتظار';
            
            const div = document.createElement('div');
            div.className = 'order-item';
            div.innerHTML = `
                <strong><i class="fas fa-concierge-bell"></i> ${order.service_type}</strong><br>
                📞 ${order.phone} &nbsp;| 📍 ${order.location || 'موقع غير محدد'}<br>
                📝 ${order.description || 'لا يوجد وصف'}<br>
                <span class="status-badge ${statusClass}">${statusText}</span>
                <small style="float:left;">${new Date(order.created_at).toLocaleString('ar-DZ')}</small>
                <div style="clear:both"></div>
            `;
            container.appendChild(div);
        });
    }

    async function addRequestToSupabase(serviceType, phone, location, description) {
        if (!currentUser) {
            alert('⚠️ الرجاء تسجيل الدخول أولاً');
            return false;
        }
        
        const { data, error } = await supabase
            .from('requests')
            .insert([{
                user_id: currentUser.id,
                service_type: serviceType,
                phone: phone,
                location: location,
                description: description,
                status: 'pending'
            }]);
        
        if (error) {
            console.error('Error adding request:', error);
            alert('❌ حدث خطأ: ' + error.message);
            return false;
        }
        alert('✅ تم إرسال الطلب بنجاح!');
        await loadOrders();
        return true;
    }

    // ==================== PAGE NAVIGATION ====================
    const pages = ['home', 'services', 'request', 'myorders', 'features', 'faq', 'contact'];
    function showPage(pageId) {
        pages.forEach(p => {
            const el = document.getElementById(p);
            if (el) el.classList.remove('active-page');
        });
        document.getElementById(pageId).classList.add('active-page');
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.classList.remove('active');
            if (link.getAttribute('data-page') === pageId) link.classList.add('active');
        });
        window.scrollTo({ top: 0 });
    }
    
    document.querySelectorAll('.nav-links a').forEach(link => {
        link.addEventListener('click', (e) => {
            e.preventDefault();
            showPage(link.getAttribute('data-page'));
        });
    });
    document.getElementById('quickRequestBtnHome')?.addEventListener('click', () => showPage('request'));
    document.getElementById('refreshOrdersBtn')?.addEventListener('click', () => loadOrders());

    // ==================== REQUEST FORM ====================
    const formReq = document.getElementById('helpRequestForm');
    if (formReq) {
        formReq.addEventListener('submit', async (e) => {
            e.preventDefault();
            if (!currentUser) {
                alert('⚠️ الرجاء تسجيل الدخول أولاً');
                showPage('home');
                return;
            }
            const serviceType = document.getElementById('serviceType').value;
            const problemDesc = document.getElementById('problemDesc').value;
            const phoneReq = document.getElementById('phoneReq').value;
            let locationLink = document.getElementById('locationLink').value;
            if (!phoneReq) {
                alert("الرجاء إدخال رقم الهاتف");
                return;
            }
            if (!locationLink) locationLink = "لم يتم تحديد الموقع";
            await addRequestToSupabase(serviceType, phoneReq, locationLink, problemDesc);
            formReq.reset();
            showPage('myorders');
        });
    }

    // تحديد الموقع
    document.getElementById('getLocationBtn')?.addEventListener('click', () => {
        if (navigator.geolocation) {
            navigator.geolocation.getCurrentPosition(pos => {
                const mapsLink = `https://www.google.com/maps?q=${pos.coords.latitude},${pos.coords.longitude}`;
                document.getElementById('locationLink').value = mapsLink;
                document.getElementById('locationMsg').innerHTML = '✅ تم تحديد موقعك بنجاح';
            }, () => {
                document.getElementById('locationMsg').innerHTML = '⚠️ تعذر تحديد الموقع';
            });
        } else {
            alert("المتصفح لا يدعم تحديد الموقع");
        }
    });

    // هز الهاتف
    let lastShake = 0;
    if (window.DeviceMotionEvent) {
        window.addEventListener('devicemotion', (e) => {
            let acc = e.accelerationIncludingGravity;
            if (acc && (Math.abs(acc.x) > 15 || Math.abs(acc.y) > 15 || Math.abs(acc.z) > 15)) {
                const now = Date.now();
                if (now - lastShake > 1500) {
                    lastShake = now;
                    if (confirm('🚨 هزاز الهاتف تم تفعيله! هل تريد طلب مساعدة عاجلة؟')) {
                        if (currentUser) {
                            showPage('request');
                        } else {
                            alert('الرجاء تسجيل الدخول أولاً');
                            showPage('home');
                        }
                    }
                }
            }
        });
    }

    // الإبلاغ عن مشكلة
    document.getElementById('reportIssue')?.addEventListener('submit', (e) => {
        e.preventDefault();
        alert('شكراً لك، تم استلام بلاغك');
        e.target.reset();
    });

    // توليد النجوم
    function generateMovingStars() {
        const starsDiv = document.getElementById('starsContainer');
        starsDiv.innerHTML = '';
        for (let i = 0; i < 200; i++) {
            let star = document.createElement('div');
            star.classList.add('star');
            star.style.width = (Math.random() * 3 + 1) + 'px';
            star.style.height = star.style.width;
            star.style.left = Math.random() * 100 + '%';
            star.style.top = Math.random() * 100 + '%';
            star.style.animation = `floatStar ${8 + Math.random() * 15}s linear infinite`;
            starsDiv.appendChild(star);
        }
    }
    generateMovingStars();

    // إنشاء جدول requests تلقائياً إذا لم يكن موجوداً
    async function initDatabase() {
        try {
            // محاولة إنشاء جدول requests
            const { error } = await supabase.from('requests').select('count', { count: 'exact', head: true });
            if (error && error.message.includes('does not exist')) {
                console.log('⚠️ جدول requests غير موجود، يرجى إنشاؤه يدوياً في Supabase باستخدام SQL التالي:');
                console.log(`
CREATE TABLE IF NOT EXISTS requests (
    id SERIAL PRIMARY KEY,
    user_id UUID REFERENCES auth.users(id),
    service_type TEXT,
    description TEXT,
    phone TEXT,
    location TEXT,
    status TEXT DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT NOW()
);

ALTER TABLE requests ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own requests" ON requests
    FOR SELECT USING (auth.uid() = user_id);
    
CREATE POLICY "Users can insert own requests" ON requests
    FOR INSERT WITH CHECK (auth.uid() = user_id);
`);
            }
        } catch(e) {
            console.log('تحقق من وجود الجداول في Supabase');
        }
    }
    initDatabase();
    checkSession();
</script>
</body>
</html>
