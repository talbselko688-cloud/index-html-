<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>كليمات موريتانية | لتعليم الحسانية</title>
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary-blue: #1A5F7A; /* لون الدراعة */
            --gold: #C19A6B; /* لون الرمل */
            --light-bg: #F9F7F2;
            --white: #ffffff;
            --dark-blue: #0d4a6b;
            --sand-light: #e9d9b7;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Tajawal', sans-serif;
            background-color: var(--light-bg);
            color: #333;
            line-height: 1.6;
        }

        /* الهيدر الجديد */
        header {
            background: linear-gradient(135deg, var(--primary-blue), var(--dark-blue));
            color: var(--white);
            padding: 1rem 0;
            text-align: center;
            position: relative;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
        }

        .header-content {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 1.5rem;
        }

        .logo {
            font-size: 2rem;
            font-weight: 700;
            margin-bottom: 0.5rem;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }

        .logo i {
            color: var(--gold);
        }

        .tagline {
            font-size: 1.1rem;
            opacity: 0.9;
        }

        /* شريط التنقل */
        nav {
            background-color: var(--dark-blue);
            padding: 0.8rem 0;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 8px rgba(0,0,0,0.15);
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 1.5rem;
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .nav-link {
            color: var(--white);
            text-decoration: none;
            padding: 0.6rem 1.2rem;
            border-radius: 30px;
            font-weight: 500;
            transition: all 0.3s ease;
            text-align: center;
            flex: 1;
            max-width: 150px;
            background-color: rgba(255,255,255,0.1);
        }

        .nav-link:hover, 
        .nav-link.active {
            background-color: var(--gold);
            color: var(--dark-blue);
            transform: translateY(-2px);
        }

        .nav-link i {
            display: block;
            font-size: 1.2rem;
            margin-bottom: 0.3rem;
        }

        /* الحاوية الرئيسية */
        .container {
            max-width: 1100px;
            margin: 2rem auto;
            padding: 0 1.5rem;
        }

        /* قسم البطل */
        .hero {
            text-align: center;
            padding: 2.5rem 1.5rem;
            background: linear-gradient(to bottom right, var(--white), var(--sand-light));
            border-radius: 20px;
            box-shadow: 0 8px 25px rgba(0,0,0,0.12);
            margin-bottom: 2.5rem;
            position: relative;
            overflow: hidden;
            border: 1px solid rgba(193, 154, 107, 0.3);
        }

        .hero::before {
            content: "";
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(193,154,107,0.1) 0%, rgba(255,255,255,0) 70%);
            z-index: 0;
        }

        .hero-content {
            position: relative;
            z-index: 1;
            max-width: 800px;
            margin: 0 auto;
        }

        .hero h2 {
            font-size: 2.2rem;
            color: var(--primary-blue);
            margin-bottom: 1rem;
            text-shadow: 1px 1px 3px rgba(0,0,0,0.1);
        }

        .hero p {
            font-size: 1.2rem;
            color: #5a5a5a;
            line-height: 1.8;
            margin-bottom: 1.5rem;
        }

        .cta-button {
            display: inline-block;
            background: var(--primary-blue);
            color: white;
            padding: 0.8rem 2rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: bold;
            font-size: 1.1rem;
            transition: all 0.3s ease;
            border: 2px solid var(--primary-blue);
            margin-top: 1rem;
            box-shadow: 0 4px 15px rgba(26, 95, 122, 0.4);
        }

        .cta-button:hover {
            background: transparent;
            color: var(--primary-blue);
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(26, 95, 122, 0.5);
        }

        /* بطاقات الأغاني */
        .section-title {
            text-align: center;
            font-size: 2rem;
            color: var(--primary-blue);
            margin: 2.5rem 0 1.5rem;
            position: relative;
            padding-bottom: 0.5rem;
        }

        .section-title::after {
            content: "";
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background: var(--gold);
            border-radius: 2px;
        }

        .cards-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 2rem;
            margin-bottom: 3rem;
        }

        .song-card, .vocab-card {
            background: var(--white);
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 6px 20px rgba(0,0,0,0.08);
            transition: all 0.4s ease;
            display: flex;
            flex-direction: column;
            height: 100%;
            border: 1px solid rgba(0,0,0,0.05);
        }

        .song-card:hover, .vocab-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 12px 30px rgba(26, 95, 122, 0.25);
            border-color: rgba(193, 154, 107, 0.3);
        }

        .card-header {
            background: var(--primary-blue);
            color: white;
            padding: 1.2rem 1.5rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .badge {
            background: var(--gold);
            color: white;
            padding: 3px 10px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 500;
        }

        .song-title {
            font-size: 1.4rem;
            font-weight: 700;
            margin-right: 0.5rem;
        }

        .card-body {
            padding: 1.5rem;
            flex-grow: 1;
            display: flex;
            flex-direction: column;
        }

        .lyrics-section {
            background: #f0f8ff;
            padding: 1.2rem;
            border-radius: 10px;
            margin: 1rem 0;
            border-right: 3px solid var(--primary-blue);
            flex-grow: 1;
        }

        .explanation {
            background: #fff8e6;
            padding: 1.2rem;
            border-radius: 10px;
            border-right: 3px solid var(--gold);
            margin-top: auto;
            font-style: normal;
        }

        .explanation strong {
            color: var(--dark-blue);
        }

        /* قسم المفردات */
        .vocab-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 1.5rem;
        }

        .vocab-card {
            border-top: 5px solid var(--gold);
        }

        .word {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--primary-blue);
            text-align: center;
            margin: 0.5rem 0;
            direction: ltr;
            font-family: 'Tajawal', sans-serif;
        }

        .meaning {
            text-align: center;
            font-size: 1.3rem;
            color: var(--dark-blue);
            margin: 0.5rem 0;
            font-weight: 500;
        }

        .example {
            background: #e6f7ff;
            padding: 1rem;
            border-radius: 8px;
            margin: 1rem 0;
            border-right: 2px solid var(--primary-blue);
            font-size: 1.1rem;
        }

        .example-translation {
            background: #e6fff0;
            padding: 1rem;
            border-radius: 8px;
            border-right: 2px solid #2ecc71;
            font-style: italic;
            color: #27ae60;
        }

        /* تذييل الموقع */
        .social-footer {
            background: linear-gradient(to right, var(--dark-blue), var(--primary-blue));
            padding: 2rem 0;
            text-align: center;
        }

        .social-icons {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 1.5rem;
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 1.5rem;
        }

        .social-icon {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: var(--gold);
            color: var(--dark-blue);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            text-decoration: none;
            transition: all 0.3s ease;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
        }

        .social-icon:hover {
            transform: translateY(-5px) scale(1.1);
            background: var(--white);
            color: var(--primary-blue);
            box-shadow: 0 6px 15px rgba(0,0,0,0.25);
        }

        .copyright-footer {
            text-align: center;
            padding: 1.5rem;
            font-size: 0.95rem;
            color: #777;
            background-color: #f5f3eb;
            border-top: 1px solid var(--sand-light);
        }

        /* التصميم المتجاوب */
        @media (max-width: 768px) {
            .logo {
                font-size: 1.6rem;
            }
            
            .hero h2 {
                font-size: 1.8rem;
            }
            
            .hero p {
                font-size: 1rem;
            }
            
            .cards-container, .vocab-container {
                grid-template-columns: 1fr;
            }
            
            .nav-container {
                gap: 0.5rem;
            }
            
            .nav-link {
                padding: 0.5rem 0.8rem;
                font-size: 0.9rem;
                max-width: 120px;
            }
            
            .nav-link i {
                font-size: 1rem;
            }
            
            .word {
                font-size: 1.5rem;
            }
            
            .section-title {
                font-size: 1.7rem;
            }
        }

        @media (max-width: 480px) {
            .header-content, .nav-container {
                padding: 0 1rem;
            }
            
            .logo {
                font-size: 1.4rem;
            }
            
            .tagline {
                font-size: 0.95rem;
            }
            
            .hero {
                padding: 1.8rem 1rem;
            }
            
            .hero h2 {
                font-size: 1.5rem;
            }
            
            .hero p {
                font-size: 0.95rem;
            }
            
            .section-title {
                font-size: 1.5rem;
            }
            
            .social-icons {
                gap: 0.8rem;
            }
            
            .social-icon {
                width: 50px;
                height: 50px;
                font-size: 1.4rem;
            }
            
            .copyright-footer {
                font-size: 0.85rem;
                padding: 1rem;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="header-content">
            <div class="logo">
                <i class="fas fa-music"></i>
                <span>كليمات موريتانية</span>
            </div>
            <p class="tagline">تعلم اللهجة الحسانية من خلال أعذب الأغاني والمعاجم</p>
        </div>
    </header>

    <nav>
        <div class="nav-container">
            <a href="#home" class="nav-link active">
                <i class="fas fa-home"></i>
                الرئيسية
            </a>
            <a href="#songs" class="nav-link">
                <i class="fas fa-music"></i>
                الأغاني
            </a>
            <a href="#vocabulary" class="nav-link">
                <i class="fas fa-book"></i>
                المفردات
            </a>
            <a href="#contact" class="nav-link">
                <i class="fas fa-envelope"></i>
                تواصل
            </a>
        </div>
    </nav>

    <div class="container">
        <section id="home" class="hero">
            <div class="hero-content">
                <h2>أهلاً بيك في عالم الفن الموريتاني الأصيل</h2>
                <p>هنا نشرح لك الكلمات الصعبة ونعلمك "الدراعة" و"الشوار" بأسلوب سهل وممتع مع أمثلة من الحياة اليومية.</p>
                <a href="#vocabulary" class="cta-button">ابدأ التعلم الآن</a>
            </div>
        </section>

        <section id="songs">
            <h2 class="section-title">أغاني حسانية شهيرة</h2>
            <div class="cards-container">
                <div class="song-card">
                    <div class="card-header">
                        <span class="badge">لون طربي</span>
                        <div class="song-title">منين ألا جيتيني</div>
                    </div>
                    <div class="card-body">
                        <div class="lyrics-section">
                            <strong>الكلمات:</strong><br>
                            "منين ألا جيتيني.. ذيك الساعة للي فيها جيتيني..<br>
                            ما تقدر تهرب مني.. أنا الغرام اللي جيتيني.."
                        </div>
                        <div class="explanation">
                            <strong>الشرح بالحسانية:</strong> "منين ألا" تعني "بمجرد أن" أو "في اللحظة التي".<br>
                            <strong>السياق:</strong> تُستخدم للتعبير عن التوقيت المباشر لحدث ما.
                        </div>
                    </div>
                </div>

                <div class="song-card">
                    <div class="card-header">
                        <span class="badge">شوار</span>
                        <div class="song-title">يا للي غلاك اعليّ غالي</div>
                    </div>
                    <div class="card-body">
                        <div class="lyrics-section">
                            <strong>الكلمات:</strong><br>
                            "يا للي غلاك اعليّ غالي.. وأنت ألا هوّ رأس مالي..<br>
                            لو تشوفيني وادا وحالي.. تحكمي بالعمر تأسي غالي.."
                        </div>
                        <div class="explanation">
                            <strong>الشرح:</strong> "غلاك" تعني معزتك أو حبك. "رأس مالي" تعني أنك أغلى ما أملك.<br>
                            <strong>السياق:</strong> تعبير عن الحب الشديد والتقدير لشخص عزيز.
                        </div>
                    </div>
                </div>

                <div class="song-card">
                    <div class="card-header">
                        <span class="badge">دراعة</span>
                        <div class="song-title">يا زينة البدو</div>
                    </div>
                    <div class="card-body">
                        <div class="lyrics-section">
                            <strong>الكلمات:</strong><br>
                            "يا زينة البدو والحضر.. للي سكنتي في دار الهجر..<br>
                            قلبي معاك ومهما بعد الدار..<br>
                            دوماً تبقاي نور في بصري.."
                        </div>
                        <div class="explanation">
                            <strong>الشرح:</strong> "دار الهجر" تعني مكان الغربة.<br>
                            <strong>السياق:</strong> أغنية تعبر عن الحنين إلى الوطن والأشخاص في الغربة.
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section id="vocabulary">
            <h2 class="section-title">مفردات حسانية أساسية</h2>
            <div class="vocab-container">
                <div class="vocab-card">
                    <div class="card-header">
                        <i class="fas fa-spell-check" style="font-size: 1.3rem;"></i>
                        <div class="word">بُركَة</div>
                    </div>
                    <div class="card-body">
                        <div class="meaning">بركة ماء</div>
                        <div class="example">"هَـٰذِي بُركَتنَا لِيّ نَسقِي مِنـْهَا الإبِل"</div>
                        <div class="example-translation">"هذه بركتنا التي نسقي منها الإبل"</div>
                    </div>
                </div>

                <div class="vocab-card">
                    <div class="card-header">
                        <i class="fas fa-spell-check" style="font-size: 1.3rem;"></i>
                        <div class="word">شارُو</div>
                    </div>
                    <div class="card-body">
                        <div class="meaning">صديقي</div>
                        <div class="example">"شارُوي مُحَمَّد جَايِ اليُوم"</div>
                        <div class="example-translation">"صديقي محمد قادم اليوم"</div>
                    </div>
                </div>

                <div class="vocab-card">
                    <div class="card-header">
                        <i class="fas fa-spell-check" style="font-size: 1.3rem;"></i>
                        <div class="word">لْعَصْرِي</div>
                    </div>
                    <div class="card-body">
                        <div class="meaning">سريعاً</div>
                        <div class="example">"وَصَـلُـو لْعَـصْـرِي مَـا تـَأَخِّـرُوش"</div>
                        <div class="example-translation">"وصلوا بسرعة ولم يتأخروا"</div>
                    </div>
                </div>
            </div>
        </section>
    </div>

    <footer class="social-footer">
        <div class="social-icons">
            <a href="#" class="social-icon" aria-label="فيسبوك">
                <i class="fab fa-facebook-f"></i>
            </a>
            <a href="#" class="social-icon" aria-label="انستغرام">
                <i class="fab fa-instagram"></i>
            </a>
            <a href="#" class="social-icon" aria-label="واتساب">
                <i class="fab fa-whatsapp"></i>
            </a>
            <a href="#" class="social-icon" aria-label="يوتيوب">
                <i class="fab fa-youtube"></i>
            </a>
            <a href="#" class="social-icon" aria-label="تيك توك">
                <i class="fab fa-tiktok"></i>
            </a>
        </div>
    </footer>

    <div class="copyright-footer">
        <p>تصميم مشروع "كليمات" - جميع الحقوق محفوظة © 2026 | منصة متخصصة في تعليم اللهجة الحسانية الموريتانية</p>
    </div>

    <script>
        // إضافة تفعيل التنقل عند النقر
        document.querySelectorAll('.nav-link').forEach(link => {
            link.addEventListener('click', function() {
                document.querySelectorAll('.nav-link').forEach(l => l.classList.remove('active'));
                this.classList.add('active');
            });
        });
        
        // تأثير التمرير السلس
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
    </script>
</body>
</html>
