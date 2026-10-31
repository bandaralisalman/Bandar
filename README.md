# Bandar
موقع تكنولوجيا المعلومات 
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>بندر علي العريني - استشارات وحلول تقنية وهندسية</title>
    <style>
        :root {
            --bg-color: #f8fafc;
            --text-color: #0f172a;
            --card-bg: #ffffff;
            --primary: #0284c7;
            --primary-hover: #0369a1;
            --secondary: #1e293b;
            --border-color: #e2e8f0;
        }
        [data-theme="dark"] {
            --bg-color: #0f172a;
            --text-color: #f8fafc;
            --card-bg: #1e293b;
            --primary: #38bdf8;
            --primary-hover: #0284c7;
            --secondary: #334155;
            --border-color: #334155;
        }
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: system-ui, -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        }
        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            line-height: 1.7;
            transition: background-color 0.3s, color 0.3s;
        }
        header {
            background-color: var(--card-bg);
            border-bottom: 1px solid var(--border-color);
            padding: 1rem 2rem;
            position: sticky;
            top: 0;
            z-index: 100;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .logo {
            font-size: 1.35rem;
            font-weight: 700;
            color: var(--primary);
        }
        .theme-btn {
            background-color: var(--secondary);
            color: #ffffff;
            border: none;
            padding: 0.5rem 1rem;
            border-radius: 0.5rem;
            cursor: pointer;
            font-size: 0.9rem;
            font-weight: 600;
        }
        .hero {
            text-align: center;
            padding: 4rem 1.5rem;
            max-width: 850px;
            margin: 0 auto;
        }
        .hero h1 {
            font-size: 2.4rem;
            margin-bottom: 0.75rem;
            color: var(--primary);
        }
        .hero h2 {
            font-size: 1.25rem;
            font-weight: 600;
            margin-bottom: 1rem;
            opacity: 0.9;
        }
        .hero p {
            font-size: 1.1rem;
            margin-bottom: 2rem;
            opacity: 0.85;
        }
        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 2rem 1.5rem;
        }
        .section-title {
            text-align: center;
            font-size: 1.8rem;
            margin-bottom: 2.5rem;
            color: var(--primary);
        }
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 1.5rem;
        }
        .card {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 0.75rem;
            padding: 1.75rem;
            transition: transform 0.2s, box-shadow 0.2s;
        }
        .card:hover {
            transform: translateY(-4px);
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
        }
        .card h3 {
            color: var(--primary);
            margin-bottom: 0.75rem;
            font-size: 1.25rem;
        }
        .contact-box {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 0.75rem;
            padding: 2.5rem 1.5rem;
            text-align: center;
            margin-top: 2rem;
        }
        .contact-info {
            margin: 1.5rem 0;
            font-size: 1.1rem;
        }
        .btn-group {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 1rem;
            margin-top: 1.5rem;
        }
        .btn {
            display: inline-block;
            background-color: var(--primary);
            color: #ffffff;
            text-decoration: none;
            padding: 0.75rem 1.5rem;
            border-radius: 0.5rem;
            font-weight: 600;
            transition: background-color 0.2s;
        }
        .btn:hover {
            background-color: var(--primary-hover);
        }
        .btn-whatsapp {
            background-color: #16a34a;
        }
        .btn-whatsapp:hover {
            background-color: #15803d;
        }
        footer {
            text-align: center;
            padding: 2rem;
            border-top: 1px solid var(--border-color);
            margin-top: 3rem;
            font-size: 0.95rem;
            opacity: 0.8;
        }
    </style>
</head>
<body>
    <header>
        <div class="logo">بندر علي العريني</div>
        <button class="theme-btn" onclick="toggleTheme()" id="themeBtn">الوضع الليلي</button>
    </header>

    <section class="hero">
        <h1>المهندس والمستشار بندر علي العريني</h1>
        <h2>إدارة شركة أبو فائز العريني للخدمات التقنية وهندسة المياه</h2>
        <p>منصة متكاملة لتقديم الاستشارات الهندسية والحلول التقنية في مجالات هندسة الشبكات والاتصالات، إدارة أنظمة التشغيل وعتاد الحاسوب، وتصميم وتشغيل محطات تحلية المياه.</p>
        <div class="btn-group">
            <a href="#contact" class="btn">تواصل الآن</a>
            <a href="#services" class="btn">استعراض الخدمات</a>
        </div>
    </section>

    <section class="container" id="services">
        <h2 class="section-title">التخصصات والخدمات الهندسية</h2>
        <div class="grid">
            <div class="card">
                <h3>هندسة وأمن الشبكات</h3>
                <p>تصميم وتوزيع شبكات الاتصال اللاسلكي ونقاط الاتصال (Wi-Fi Hotspots)، إدارة التوجيه، وفحص واختبار أمان الشبكات اللاسلكية.</p>
            </div>
            <div class="card">
                <h3>محطات تحلية المياه</h3>
                <p>هندسة وإدارة أنظمة التناضح العكسي (RO)، صيانة وتشغيل مضخات المياه، وإدارة محطات التحلية التجارية بكفاءة عالية.</p>
            </div>
            <div class="card">
                <h3>إدارة الأنظمة والبرمجيات</h3>
                <p>تثبيت وتخصيص أنظمة التشغيل Windows وتوزيعات Linux المتقدمة، إعداد الإقلاع المزدوج، وإدارة الخوادم وأدوات النظام.</p>
            </div>
            <div class="card">
                <h3>صيانة العتاد والتخزين</h3>
                <p>تشخيص أعطال الحواسيب المحمولة والمكتبية، ترقية أقراص التخزين الصلبة (SSD)، تقسيم الأقراص، واستعادة البيانات والأنظمة.</p>
            </div>
        </div>
    </section>

    <section class="container" id="contact">
        <div class="contact-box">
            <h2 class="section-title">بيانات التواصل المباشر</h2>
            <p>للطلبات الهندسية والاستشارات التقنية، يمكنكم التواصل مباشرة عبر القنوات التالية:</p>
            <div class="contact-info">
                <p><strong>الهاتف:</strong> <span dir="ltr">+249 91 188 4685</span></p>
                <p><strong>البريد الإلكتروني:</strong> bandar2391@gmail.com</p>
            </div>
            <div class="btn-group">
                <a href="tel:00249911884685" class="btn">اتصال هاتفي مباشر</a>
                <a href="https://wa.me/249911884685" target="_blank" class="btn btn-whatsapp">مراسلة عبر واتساب</a>
                <a href="mailto:bandar2391@gmail.com" class="btn">إرسال بريد إلكتروني</a>
            </div>
        </div>
    </section>

    <footer>
        <p>جميع الحقوق محفوظة &copy; بندر علي العريني - شركة أبو فائز العريني</p>
    </footer>

    <script>
        function toggleTheme() {
            const body = document.body;
            const btn = document.getElementById('themeBtn');
            if (body.getAttribute('data-theme') === 'dark') {
                body.removeAttribute('data-theme');
                btn.textContent = 'الوضع الليلي';
            } else {
                body.setAttribute('data-theme', 'dark');
                btn.textContent = 'الوضع النهاري';
            }
        }
    </script>
</body>
</html>
