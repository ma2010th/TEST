<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>اختبار الفترة الثانية عن بُعد — مادة الرياضيات (الصف الثاني متوسط)</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Arabic:wght@400;500;600;700&family=Readex+Pro:wght@500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'IBM Plex Sans Arabic', 'Readex Pro', sans-serif;
            background-color: #f8fafc;
            color: #0f172a;
        }

        .display-font {
            font-family: 'Readex Pro', 'IBM Plex Sans Arabic', sans-serif;
        }

        /* ورقة التعليمات المسطرة بخط واضح وجميل */
        .ruled-paper {
            background-color: #fffef9;
            background-image:
                linear-gradient(to left, transparent 58px, #fca5a5 58px, #fca5a5 60px, transparent 60px),
                repeating-linear-gradient(
                    to bottom,
                    transparent 0px,
                    transparent 35px,
                    #cbd5e1 35px,
                    #cbd5e1 36px
                );
            background-position: 0 18px;
        }

        .ruled-line-item {
            line-height: 36px;
            padding-right: 12px;
        }

        .red-pen-mark {
            color: #dc2626;
            font-family: 'Readex Pro', 'IBM Plex Sans Arabic', sans-serif;
        }

        .red-grade-circle {
            border: 3px double #dc2626;
            color: #dc2626;
            transform: rotate(-4deg);
        }

        /* إخفاء كتلة الطباعة في العرض العادي على الشاشة */
        #print-sheet {
            display: none;
        }

        /* إعدادات الطباعة الأفقية في ورقة A4 واحدة */
        @media print {
            @page {
                size: A4 landscape;
                margin: 3.5mm;
            }

            * {
                box-sizing: border-box;
            }

            html, body {
                width: 100% !important;
                max-width: 100% !important;
                height: auto !important;
                min-height: 0 !important;
                overflow: visible !important;
                position: static !important;
                margin: 0 !important;
                padding: 0 !important;
                background: #ffffff !important;
                -webkit-print-color-adjust: exact !important;
                print-color-adjust: exact !important;
            }

            body > *:not(#print-sheet) {
                display: none !important;
            }

            #print-sheet {
                display: block !important;
                position: static !important;
                visibility: visible !important;
                width: 100% !important;
                max-width: 100% !important;
                margin: 0 !important;
                padding: 0 !important;
                background: #ffffff !important;
                color: #0f172a !important;
            }

            .print-header-bar {
                display: flex;
                align-items: center;
                justify-content: space-between;
                border-bottom: 1.5px solid #1e3a8a;
                padding-bottom: 3px;
                margin-bottom: 4px;
            }

            .print-title {
                font-size: 10pt;
                font-weight: 800;
                color: #1e3a8a;
            }

            .print-meta-row {
                display: flex;
                flex-wrap: wrap;
                gap: 10px;
                font-size: 8pt;
                margin-top: 1px;
            }

            .print-score-stamp {
                border: 2px solid #dc2626;
                color: #dc2626;
                border-radius: 7px;
                padding: 2px 9px;
                text-align: center;
                font-weight: 800;
                line-height: 1.15;
            }

            .print-grid {
                display: grid;
                grid-template-columns: repeat(3, minmax(0, 1fr));
                gap: 3.5px;
            }

            .print-q-card {
                border: 1px solid #cbd5e1;
                border-radius: 5px;
                padding: 3px 5px;
                background: #ffffff;
                break-inside: avoid;
                page-break-inside: avoid;
            }

            .print-q-header {
                display: flex;
                align-items: flex-start;
                justify-content: space-between;
                gap: 3px;
                font-size: 6.9pt;
                font-weight: 700;
                line-height: 1.22;
            }

            .print-red-mark {
                color: #dc2626 !important;
                font-weight: 800;
                white-space: nowrap;
            }

            .print-svg-box {
                max-height: 36px;
                overflow: hidden;
                display: flex;
                justify-content: center;
                margin: 1.5px 0;
            }

            .print-svg-box svg {
                max-height: 36px !important;
                width: auto !important;
            }

            .print-q-ans {
                display: flex;
                justify-content: space-between;
                gap: 3px;
                font-size: 6.6pt;
                line-height: 1.2;
                border-top: 1px dashed #e2e8f0;
                margin-top: 1.5px;
                padding-top: 1.5px;
            }

            .print-footer-bar {
                display: flex;
                align-items: center;
                justify-content: space-between;
                border-top: 1.5px solid #1e3a8a;
                margin-top: 4px;
                padding-top: 3px;
                font-size: 8pt;
                font-weight: 700;
            }
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- الشريط العلوي -->
    <header class="bg-[#1e3a8a] text-white shadow-md sticky top-0 z-30">
        <div class="max-w-6xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-white/15 border border-white/25 flex items-center justify-center shrink-0">
                    <svg viewBox="0 0 28 28" class="w-6 h-6" aria-hidden="true">
                        <polygon points="14,4 25,23 3,23" fill="none" stroke="#ffffff" stroke-width="2.3" stroke-linejoin="round"/>
                        <circle cx="14" cy="17" r="2.2" fill="#38bdf8"/>
                    </svg>
                </div>
                <div>
                    <h1 class="display-font text-base sm:text-xl font-bold leading-snug">
                        اختبار الفترة الثانية عن بُعد — مادة الرياضيات (الصف الثاني متوسط)
                    </h1>
                    <p class="text-xs sm:text-sm text-sky-200">
                        الفصل الخامس: الهندسة والاستدلال المكاني
                    </p>
                </div>
            </div>

            <div class="flex items-center gap-2.5">
                <div id="timer-box" class="bg-white/10 border border-white/25 px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-bold flex items-center gap-2">
                    <span>الزمن المتبقي:</span>
                    <span id="timer-value" class="display-font text-base text-sky-200">٣٠:٠٠</span>
                </div>
                <span class="hidden md:inline-flex bg-sky-500/20 border border-sky-300/30 text-sky-100 text-xs font-semibold px-3 py-1.5 rounded-xl">
                    محاولة واحدة لكل اسم
                </span>
            </div>
        </div>
    </header>

    <!-- المحتوى الرئيسي -->
    <main class="flex-1 max-w-5xl w-full mx-auto px-4 py-6">

        <!-- ١. صفحة التعليمات وبيانات الطالب -->
        <section id="instructions-view" class="space-y-6">
            <div class="ruled-paper rounded-2xl shadow-sm border border-amber-200/80 p-6 sm:p-8">
                <div class="flex flex-wrap items-center justify-between gap-3 pb-4 mb-4 border-b border-slate-300/70">
                    <div class="flex items-center gap-2.5">
                        <span class="w-9 h-9 rounded-xl bg-[#1e3a8a] text-white flex items-center justify-center font-bold text-base">١</span>
                        <h2 class="display-font text-lg sm:text-2xl font-bold text-[#1e3a8a]">
                            تعليمات الاختبار
                        </h2>
                    </div>
                    <span class="text-xs sm:text-sm font-bold text-[#1e3a8a] bg-white px-4 py-1.5 rounded-full border border-sky-200 shadow-2xs">
                        الدرجة الكلية: ٢٠ درجة • <span id="instructions-q-count">١٦</span> سؤالاً
                    </span>
                </div>

                <ul class="space-y-1 text-slate-800 font-semibold text-sm sm:text-base">
                    <li class="ruled-line-item">• زمن الاختبار المحدد <span class="text-[#dc2626] font-bold">٣٠ دقيقة فقط</span> يبدأ احتسابه فور الضغط على زر «بدء الاختبار».</li>
                    <li class="ruled-line-item">• <span class="text-[#dc2626] font-bold">لا يمكن للطالب إعادة الاختبار أكثر من مرة</span>.</li>
                    <li class="ruled-line-item">• الاختبار عبارة عن اختبار عن بُعد، يتم إضافة درجة <span class="text-[#1e3a8a] font-bold">٤٥٪</span> على الاختبار عن بُعد و<span class="text-[#1e3a8a] font-bold">٥٥٪</span> على الاختبار الحضوري.</li>
                    <li class="ruled-line-item">• عند انتهاء الوقت أو الضغط على «إنهاء الاختبار والتصحيح» يتم التصحيح تلقائياً باللون الأحمر وعرض الدرجة فوراً.</li>
                    <li class="ruled-line-item text-[#1e3a8a] font-bold">• الرجاء طباعة الورقة وتسليمها للمعلم في الفصل.</li>
                </ul>
            </div>

            <!-- بطاقة بيانات الطالب وزر البدء -->
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6 sm:p-8">
                <h3 class="display-font text-lg font-bold text-slate-900 mb-4 flex items-center gap-2">
                    <span class="w-2.5 h-6 rounded-full bg-[#0284c7] inline-block"></span>
                    بيانات الطالب للبدء
                </h3>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <div>
                        <label for="student-name" class="block text-sm font-bold text-slate-700 mb-1.5">
                            الاسم الثلاثي للطالب <span class="text-[#dc2626]">*</span>
                        </label>
                        <input
                            type="text"
                            id="student-name"
                            placeholder="اكتب اسمك الثلاثي هنا..."
                            autocomplete="off"
                            class="w-full px-4 py-3 rounded-xl border-2 border-slate-200 focus:border-[#1e3a8a] focus:outline-none bg-slate-50 focus:bg-white font-semibold text-slate-900 transition"
                        >
                    </div>

                    <div>
                        <label for="student-class" class="block text-sm font-bold text-slate-700 mb-1.5">
                            الفصل الدراسي <span class="text-[#dc2626]">*</span>
                        </label>
                        <select
                            id="student-class"
                            class="w-full px-4 py-3 rounded-xl border-2 border-slate-200 focus:border-[#1e3a8a] focus:outline-none bg-slate-50 focus:bg-white font-semibold text-slate-900 transition cursor-pointer"
                        >
                            <option value="">اختر الفصل...</option>
                            <option value="ثانية ثالث">ثانية ثالث</option>
                            <option value="ثانية رابع">ثانية رابع</option>
                            <option value="ثانية خامس">ثانية خامس</option>
                        </select>
                    </div>
                </div>

                <!-- تنبيه إذا كان الاسم مسجلاً مسبقاً -->
                <div id="name-attempt-status" class="hidden mt-4 p-3.5 rounded-xl bg-red-50 border border-red-200"></div>

                <div class="mt-6 flex flex-wrap items-center justify-between gap-4 pt-4 border-t border-slate-100">
                    <p class="text-xs sm:text-sm text-slate-500 font-medium">
                        تأكد من صحة اسمك وفصلك قبل البدء؛ إذ لا يُسمح بإعادة المحاولة بنفس الاسم بعد التسليم.
                    </p>
                    <button
                        type="button"
                        onclick="startQuiz()"
                        class="display-font bg-[#1e3a8a] hover:bg-[#172554] active:scale-[0.99] text-white font-bold px-7 py-3.5 rounded-xl shadow-sm transition flex items-center gap-2 cursor-pointer"
                    >
                        <span>بدء الاختبار (٣٠ دقيقة)</span>
                        <span aria-hidden="true">←</span>
                    </button>
                </div>
            </div>
        </section>

        <!-- ٢. شاشة أداء الاختبار -->
        <section id="quiz-view" class="hidden space-y-5">
            <!-- شريط بيانات الطالب والتقدم -->
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 sm:p-5 flex flex-wrap items-center justify-between gap-4">
                <div class="flex flex-wrap items-center gap-3 text-sm font-bold">
                    <span class="bg-blue-50 text-[#1e3a8a] border border-blue-200 px-3 py-1.5 rounded-xl">
                        الطالب: <span id="badge-student-name"></span>
                    </span>
                    <span class="bg-sky-50 text-[#0284c7] border border-sky-200 px-3 py-1.5 rounded-xl">
                        الفصل: <span id="badge-student-class"></span>
                    </span>
                </div>

                <div class="flex items-center gap-3 flex-1 min-w-[210px] max-w-sm">
                    <span class="text-xs sm:text-sm font-bold text-slate-600 shrink-0">
                        تمت الإجابة: <span id="answered-count-text" class="text-[#1e3a8a]">٠ / ١٦</span>
                    </span>
                    <div class="flex-1 h-2.5 bg-slate-200 rounded-full overflow-hidden">
                        <div id="progress-bar-fill" class="h-full bg-[#0284c7] transition-all duration-300" style="width: 0%;"></div>
                    </div>
                </div>
            </div>

            <!-- عرض سؤال واحد في كل صفحة أثناء الاختبار -->
            <div id="questions-container"></div>

            <!-- شريط التنقل بين صفحات الأسئلة وإنهاء الاختبار -->
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 sm:p-5 flex flex-wrap items-center justify-between gap-4">
                <div class="flex items-center gap-2.5">
                    <button
                        type="button"
                        id="prev-question-btn"
                        onclick="goToPreviousQuestion()"
                        class="px-4 py-2.5 rounded-xl border border-slate-300 hover:bg-slate-100 disabled:opacity-40 disabled:pointer-events-none text-slate-700 font-bold text-sm transition cursor-pointer"
                    >
                        → السؤال السابق
                    </button>
                    <span id="question-step-indicator" class="text-xs sm:text-sm font-extrabold text-[#1e3a8a] px-2">
                        سؤال ١ من ١٦
                    </span>
                    <button
                        type="button"
                        id="next-question-btn"
                        onclick="goToNextQuestion()"
                        class="display-font px-5 py-2.5 rounded-xl bg-[#0284c7] hover:bg-[#0369a1] disabled:opacity-40 disabled:pointer-events-none text-white font-bold text-sm transition cursor-pointer"
                    >
                        السؤال التالي ←
                    </button>
                </div>

                <button
                    type="button"
                    onclick="openFinishModal()"
                    class="display-font bg-[#16a34a] hover:bg-[#15803d] text-white font-bold px-7 py-3 rounded-xl shadow-sm transition cursor-pointer"
                >
                    إنهاء الاختبار والتصحيح
                </button>
            </div>
        </section>

        <!-- ٣. شاشة منع إعادة المحاولة بنفس الاسم -->
        <section id="locked-view" class="hidden">
            <div class="bg-white rounded-2xl shadow-sm border border-red-200 overflow-hidden">
                <div class="bg-[#b91c1c] text-white p-6">
                    <h2 class="display-font text-xl sm:text-2xl font-bold">
                        تم إتمام الاختبار مسبقاً بهذا الاسم — لا يُسمح بإعادة المحاولة
                    </h2>
                    <p class="text-xs sm:text-sm text-red-100 mt-1">
                        يُسمح لكل طالب بأداء الاختبار مرة واحدة فقط، ويمكن البدء من المتصفح باسم طالب مختلف.
                    </p>
                </div>

                <div class="p-6 sm:p-8 space-y-6">
                    <div class="flex flex-wrap items-center justify-between gap-4 p-4 sm:p-5 rounded-2xl bg-slate-50 border border-slate-200">
                        <div id="locked-student-info"></div>
                        <div id="locked-score-badge" class="red-grade-circle w-28 h-28 rounded-full flex flex-col items-center justify-center bg-white shrink-0"></div>
                    </div>

                    <div class="flex flex-wrap items-center justify-between gap-3">
                        <button
                            type="button"
                            onclick="returnToInstructionsForNewStudent()"
                            class="px-5 py-3 rounded-xl border border-slate-300 hover:bg-slate-100 text-slate-700 font-bold text-sm transition cursor-pointer"
                        >
                            العودة وإدخال اسم طالب آخر
                        </button>
                        <button
                            type="button"
                            onclick="triggerPrintSheet()"
                            class="display-font bg-[#1e3a8a] hover:bg-[#172554] text-white font-bold px-6 py-3 rounded-xl shadow-sm transition cursor-pointer"
                        >
                            عرض وطباعة ورقة النتيجة (A4 أفقي)
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ٤. شاشة النتيجة والتصحيح اليدوي بالقلم الأحمر -->
        <section id="result-view" class="hidden space-y-6">
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6 sm:p-8">
                <div class="flex flex-wrap items-center justify-between gap-6 pb-6 border-b border-slate-200">
                    <div class="space-y-2">
                        <span class="inline-block text-xs font-bold bg-blue-50 text-[#1e3a8a] border border-blue-200 px-3 py-1 rounded-full">
                            ورقة التصحيح والمراجعة
                        </span>
                        <h2 class="display-font text-xl sm:text-2xl font-bold text-slate-900">
                            الطالب: <span id="res-student-name" class="text-[#1e3a8a]"></span>
                        </h2>
                        <p class="text-sm font-bold text-slate-600">
                            الفصل: <span id="res-student-class" class="text-[#1e3a8a]"></span>
                        </p>
                        <p class="text-sm font-bold text-[#dc2626]">
                            الرجاء طباعة الورقة وتسليمها للمعلم في الفصل.
                        </p>
                        <p id="res-auto-submit-note" class="hidden text-xs sm:text-sm font-bold text-amber-700 bg-amber-50 border border-amber-200 px-3 py-1.5 rounded-lg inline-block"></p>
                    </div>

                    <div class="red-grade-circle w-32 h-32 rounded-full flex flex-col items-center justify-center bg-red-50/40 shrink-0">
                        <span class="text-xs font-bold">الدرجة النهائية</span>
                        <span class="display-font text-2xl font-extrabold my-0.5">
                            <span id="res-score-val"></span> / ٢٠
                        </span>
                        <span class="text-[11px] font-bold">معتمد</span>
                    </div>
                </div>

                <div class="flex flex-wrap items-center justify-between gap-3 pt-4">
                    <div class="text-xs sm:text-sm text-slate-700 font-bold">
                        عدد الإجابات الصحيحة: <span id="res-correct-count" class="text-[#16a34a] font-extrabold"></span> من <span id="res-total-count" class="font-extrabold">١٦</span> سؤالاً
                        <span class="mx-2 text-slate-300">|</span>
                        <span>الزمن المستغرق: <span id="res-time-taken" class="text-[#1e3a8a]"></span></span>
                    </div>

                    <div class="flex flex-wrap items-center gap-2.5">
                        <button
                            type="button"
                            onclick="returnToInstructionsForNewStudent()"
                            class="px-4 py-2.5 rounded-xl border border-slate-300 hover:bg-slate-100 text-slate-700 font-bold text-xs sm:text-sm transition cursor-pointer"
                        >
                            طالب جديد
                        </button>
                        <button
                            type="button"
                            onclick="triggerPrintSheet()"
                            class="display-font bg-[#1e3a8a] hover:bg-[#172554] text-white font-bold px-5 py-2.5 rounded-xl shadow-sm text-xs sm:text-sm transition cursor-pointer"
                        >
                            طباعة النتيجة (ورقة A4 أفقية)
                        </button>
                    </div>
                </div>
            </div>

            <!-- تفاصيل تصحيح الأسئلة بالقلم الأحمر -->
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6 sm:p-8 space-y-4">
                <h3 class="display-font text-lg font-bold text-[#1e3a8a]">
                    تفاصيل تصحيح الأسئلة (القلم الأحمر)
                </h3>
                <div id="graded-review-list" class="space-y-3.5"></div>
            </div>
        </section>

    </main>

    <!-- تذييل الصفحة -->
    <footer class="bg-white border-t border-slate-200 py-4 px-4 mt-8 no-print">
        <div class="max-w-5xl mx-auto flex flex-wrap items-center justify-between gap-4 text-xs sm:text-sm text-slate-600 font-semibold">
            <span>الرجاء طباعة الورقة وتسليمها للمعلم في الفصل.</span>
            <div class="flex items-center gap-2">
                <span>التوقيع:</span>
                <svg viewBox="0 0 120 32" class="w-28 h-7" aria-label="توقيع المعلم">
                    <path d="M 8 22 C 24 6, 38 26, 54 13 C 68 2, 82 24, 98 14 C 106 9, 112 16, 116 13" fill="none" stroke="#1e3a8a" stroke-width="2.2" stroke-linecap="round"/>
                </svg>
            </div>
        </div>
    </footer>

    <!-- نافذة تأكيد إنهاء الاختبار -->
    <div id="finish-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl border border-slate-200 space-y-5">
            <h3 class="display-font text-lg font-bold text-[#1e3a8a]">تأكيد إنهاء الاختبار</h3>
            <p id="finish-modal-msg" class="text-sm text-slate-700 font-semibold leading-relaxed"></p>
            <div class="flex items-center justify-end gap-3 pt-2">
                <button
                    type="button"
                    onclick="closeFinishModal()"
                    class="px-4 py-2.5 rounded-xl border border-slate-300 hover:bg-slate-100 text-slate-700 font-bold text-sm transition cursor-pointer"
                >
                    متابعة الحل
                </button>
                <button
                    type="button"
                    onclick="gradeQuiz(false)"
                    class="display-font px-5 py-2.5 rounded-xl bg-[#16a34a] hover:bg-[#15803d] text-white font-bold text-sm transition cursor-pointer"
                >
                    تأكيد وإنهاء الاختبار
                </button>
            </div>
        </div>
    </div>

    <!-- نافذة التنبيهات -->
    <div id="alert-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-xl border border-slate-200 space-y-4">
            <h3 class="display-font text-base font-bold text-[#dc2626]">تنبيه</h3>
            <p id="alert-modal-msg" class="text-sm text-slate-700 font-semibold leading-relaxed"></p>
            <div class="flex justify-end">
                <button
                    type="button"
                    onclick="closeAlertModal()"
                    class="display-font px-5 py-2 rounded-xl bg-[#1e3a8a] hover:bg-[#172554] text-white font-bold text-sm transition cursor-pointer"
                >
                    حسناً
                </button>
            </div>
        </div>
    </div>

    <!-- ورقة الطباعة الأفقية A4 -->
    <div id="print-sheet" aria-hidden="true"></div>

    <script>
        // الثوابت ومفاتيح التخزين
        const QUIZ_DURATION_SECONDS = 30 * 60; // ٣٠ دقيقة فقط
        const RECORDS_STORAGE_KEY = 'math_grade8_term2_records_v7';
        const ACTIVE_LOCKS_STORAGE_KEY = 'math_grade8_term2_locked_names_v7';

        // متغيرات حالة الجلسة الحالية
        let sessionQuestions = [];
        let currentQuestionIndex = 0;
        let userAnswers = {};
        let quizStartTimestamp = 0;
        let remainingSeconds = QUIZ_DURATION_SECONDS;
        let timerIntervalId = null;
        let isQuizSubmitted = false;
        let activeResultRecord = null;

        // بنك الأسئلة الـ ١٦ (١٠ أسئلة × ١.٥ درجة = ١٥ درجة + ٦ أسئلة × ٠.٨٣٣٣... أو ضبط مباشر للمجموع ٢٠ درجة بالضبط)
        const baseQuestions = [
            {
                id: 1,
                type: 'fill',
                points: 1.5,
                text: 'تُسمى الزاويتان الداخليتان الواقعتان في جهتين مختلفتين من القاطع وغير متجاورتين ........................ .',
                placeholder: 'اكتب الإجابة هنا...',
                correctDisplay: 'متبادلتين داخلياً',
                acceptedAnswers: [
                    'متبادلتين داخليا', 'المتبادلتين داخليا', 'متبادلتان داخليا', 'المتبادلتان داخليا',
                    'متبادلتين داخلياً', 'المتبادلتين داخلياً', 'متبادلتان داخلياً', 'المتبادلتان داخلياً',
                    'متبادلة داخلياً', 'المتبادلة داخلياً', 'متبادلة داخليا', 'المتبادلة داخليا',
                    'متبادلة داخلي', 'المتبادلة داخلي', 'متبادلتان داخلي', 'المتبادلتان داخلي',
                    'زاويتين متبادلتين داخليا', 'زاويتين متبادلتين داخلياً',
                    'زاويتان متبادلتان داخليا', 'زاويتان متبادلتان داخلياً',
                    'زاوية متبادلة داخلياً', 'زاوية متبادلة داخليا', 'زاوية متبادلة داخلي'
                ]
            },
            {
                id: 2,
                type: 'mcq',
                points: 1.5,
                text: 'أوجد قيمة س في الشكل المجاور:',
                svgKey: 'q2',
                options: [
                    { key: 'أ', label: '٢٨°' },
                    { key: 'ب', label: '٦٢°' },
                    { key: 'جـ', label: '١١٨°' },
                    { key: 'د', label: '١٨٠°' }
                ],
                correctKey: 'ب'
            },
            {
                id: 3,
                type: 'mcq',
                points: 1.5,
                text: 'أوجد قيمة س في الشكل المجاور (الزاويتان متكاملتان، قياس إحداهما ١٣٩° والأخرى س°):',
                svgKey: 'q3',
                options: [
                    { key: 'أ', label: '٤١°' },
                    { key: 'ب', label: '٤٩°' },
                    { key: 'جـ', label: '١٣٩°' },
                    { key: 'د', label: '٩٠°' }
                ],
                correctKey: 'أ'
            },
            {
                id: 4,
                type: 'mcq',
                points: 1.5,
                text: 'إذا كان ق ∠ ١ = ١١٠° في الشكل المجاور، فما قياس ∠ ٤ ؟',
                svgKey: 'q4',
                options: [
                    { key: 'أ', label: '٧٠°' },
                    { key: 'ب', label: '٩٠°' },
                    { key: 'جـ', label: '٢٥٠°' },
                    { key: 'د', label: '١١٠°' }
                ],
                correctKey: 'د'
            },
            {
                id: 5,
                type: 'mcq',
                points: 1.5,
                text: 'ما قيمة س في الشكل المجاور؟',
                svgKey: 'q5',
                options: [
                    { key: 'أ', label: '١٥' },
                    { key: 'ب', label: '٢١' },
                    { key: 'جـ', label: '٧٥' },
                    { key: 'د', label: '١٠٥' }
                ],
                correctKey: 'أ'
            },
            {
                id: 10,
                type: 'mcq',
                points: 1.5,
                text: 'استعمل الشكل المجاور الذي فيه △ أ ب جـ ≅ △ هـ و ز : ما قياس ∠ و ؟',
                svgKey: 'q9_10',
                options: [
                    { key: 'أ', label: '١٠٧°' },
                    { key: 'ب', label: '٤٥°' },
                    { key: 'جـ', label: '١٣٥°' },
                    { key: 'د', label: '٢٨°' }
                ],
                correctKey: 'أ'
            },
            {
                id: 21,
                type: 'mcq',
                points: 1.0,
                text: 'استعمل الشكل المجاور الذي فيه △ أ ب جـ ≅ △ هـ و ز : ما طول الضلع ز هـ ؟',
                svgKey: 'q9_10',
                options: [
                    { key: 'أ', label: '٥ ملم' },
                    { key: 'ب', label: '١١ ملم' },
                    { key: 'جـ', label: '٢٨ ملم' },
                    { key: 'د', label: '٤٥ ملم' }
                ],
                correctKey: 'ب'
            },
            {
                id: 11,
                type: 'mcq',
                points: 1.5,
                text: 'ما عدد محاور التماثل في المثلث المتطابق الأضلاع؟',
                options: [
                    { key: 'أ', label: '٠' },
                    { key: 'ب', label: '١' },
                    { key: 'جـ', label: '٢' },
                    { key: 'د', label: '٣' }
                ],
                correctKey: 'د'
            },
            {
                id: 12,
                type: 'fill',
                points: 1.5,
                text: 'أي الرموز الآتية لها تماثل خطي : <span dir="ltr" class="font-mono font-bold mx-1.5 text-[#1e3a8a]">( B , R , S , N )</span> ؟ الإجابة: ........................',
                placeholder: 'اكتب الإجابة هنا...',
                correctDisplay: 'B',
                acceptedAnswers: ['b', 'B', 'حرف b', 'الحرف b', 'الرمز b']
            },
            {
                id: 13,
                type: 'mcq',
                points: 1.5,
                text: 'إذا كان المثلثان في الشكل المجاور متطابقين، فأي الجمل الآتية يمكن أن تكون جملة تطابق؟',
                svgKey: 'q13',
                options: [
                    { key: 'أ', label: '△ ب جـ د ≅ △ هـ و ز' },
                    { key: 'ب', label: '△ ب جـ د ≅ △ و هـ ز' },
                    { key: 'جـ', label: '△ ب جـ د ≅ △ ز هـ و' },
                    { key: 'د', label: '△ ب جـ د ≅ △ ز و هـ' }
                ],
                correctKey: 'أ'
            },
            {
                id: 14,
                type: 'fill',
                points: 1.5,
                text: 'يكون الشكل ........................ إذا أمكن طيه حول مستقيم على أن يتطابق نصفاه.',
                placeholder: 'اكتب الإجابة هنا...',
                correctDisplay: 'متماثلاً',
                acceptedAnswers: [
                    'متماثلا', 'متماثل', 'المتماثل', 'متماثله', 'متماثلاً', 'متماثلة',
                    'متماثل حول محور', 'متماثلا حول محور', 'متماثلاً حول محور',
                    'تماثلا', 'تماثلاً', 'التماثل', 'تماثل'
                ]
            },
            {
                id: 15,
                type: 'mcq',
                points: 1.0,
                text: 'ما العلاقة بين الزاويتين ١ ، ٢ في الشكل المجاور؟',
                svgKey: 'q15',
                options: [
                    { key: 'أ', label: 'متكاملتان' },
                    { key: 'ب', label: 'متتامتان' },
                    { key: 'جـ', label: 'متجاورتان' },
                    { key: 'د', label: 'متقابلتان بالرأس' }
                ],
                correctKey: 'د'
            },
            {
                id: 16,
                type: 'mcq',
                points: 1.0,
                text: 'إذا أجرينا انعكاساً حول محور السينات للنقطة <span class="font-bold mx-1 text-[#1e3a8a]">(-٢ ، ٣)</span>، فإن صورتها تساوي:',
                options: [
                    { key: 'أ', label: '(-٢ ، -٣)' },
                    { key: 'ب', label: '(٢ ، ٣)' },
                    { key: 'جـ', label: '(٢ ، -٣)' },
                    { key: 'د', label: '(-٢ ، ٣)' }
                ],
                correctKey: 'أ'
            },
            {
                id: 18,
                type: 'mcq',
                points: 1.0,
                text: 'ما هي زاوية التماثل الدوراني للمثلث المتطابق الأضلاع؟',
                options: [
                    { key: 'أ', label: '٦٠°' },
                    { key: 'ب', label: '٩٠°' },
                    { key: 'جـ', label: '١٢٠°' },
                    { key: 'د', label: '١٨٠°' }
                ],
                correctKey: 'جـ'
            },
            {
                id: 19,
                type: 'mcq',
                points: 1.0,
                text: 'ما مجموع قياسات الزوايا الداخلية للمثلث؟',
                options: [
                    { key: 'أ', label: '٩٠°' },
                    { key: 'ب', label: '١٨٠°' },
                    { key: 'جـ', label: '٢٧٠°' },
                    { key: 'د', label: '٣٦٠°' }
                ],
                correctKey: 'ب'
            },
            {
                id: 20,
                type: 'mcq',
                points: 1.0,
                text: 'أوجد قياس الزاوية الداخلية في خماسي منتظم.',
                options: [
                    { key: 'أ', label: '٧٢°' },
                    { key: 'ب', label: '١٠٨°' },
                    { key: 'جـ', label: '١٢٠°' },
                    { key: 'د', label: '١٣٥°' }
                ],
                correctKey: 'ب'
            }
        ];

        // ضبط درجات الأسئلة بدقة ليكون المجموع ٢٠ درجة بالضبط (١٠ أسئلة × ١.٥ = ١٥ + ٦ أسئلة × ٠.٨٣٣٣... -> ضبط دقيق: ٨ أسئلة × ١.٥ = ١٢ + ٨ أسئلة × ١ = ٨ ؛ المجموع = ٢٠.٠)
        (function normalizeQuestionPoints() {
            const finalWeights = {
                1: 1.5, 2: 1.5, 3: 1.5, 4: 1.5, 5: 1.5,
                10: 1.5, 21: 1.0, 11: 1.5, 12: 1.0, 13: 1.5, 14: 1.0,
                15: 1.0, 16: 1.0, 18: 1.0, 19: 1.0, 20: 1.0
            };
            baseQuestions.forEach(q => {
                q.points = finalWeights[q.id] ?? 1;
            });
        })();

        // رسومات SVG الهندسية الواضحة للأسئلة
        const svgDiagrams = {
            q2: function () {
                return `
                <svg viewBox="0 0 240 130" class="w-full max-w-[240px] h-auto mx-auto" role="img" aria-label="رسم هندسي لزاويتين متتامتين">
                    <line x1="55" y1="105" x2="195" y2="105" stroke="#0f172a" stroke-width="2.5" stroke-linecap="round"/>
                    <line x1="115" y1="105" x2="115" y2="22" stroke="#0f172a" stroke-width="2.5" stroke-linecap="round"/>
                    <line x1="115" y1="105" x2="188" y2="48" stroke="#1e3a8a" stroke-width="2.5" stroke-linecap="round"/>
                    <path d="M 115 91 L 129 91 L 129 105" fill="none" stroke="#1e3a8a" stroke-width="1.8"/>
                    <circle cx="122" cy="98" r="2" fill="#1e3a8a"/>
                    <path d="M 115 72 A 33 33 0 0 1 141 85" fill="none" stroke="#dc2626" stroke-width="2"/>
                    <text x="121" y="63" font-size="13" font-weight="bold" fill="#dc2626" text-anchor="middle">س°</text>
                    <text x="166" y="84" font-size="13" font-weight="bold" fill="#0f172a" text-anchor="middle">٢٨°</text>
                </svg>`;
            },
            q3: function () {
                return `
                <svg viewBox="0 0 240 130" class="w-full max-w-[240px] h-auto mx-auto" role="img" aria-label="رسم هندسي لزاويتين متكاملتين على خط مستقيم">
                    <line x1="25" y1="95" x2="215" y2="95" stroke="#0f172a" stroke-width="2.5" stroke-linecap="round"/>
                    <line x1="120" y1="95" x2="178" y2="28" stroke="#1e3a8a" stroke-width="2.5" stroke-linecap="round"/>
                    <path d="M 152 95 A 32 32 0 0 0 141 70" fill="none" stroke="#dc2626" stroke-width="2"/>
                    <text x="159" y="83" font-size="13" font-weight="bold" fill="#dc2626" text-anchor="middle">س°</text>
                    <path d="M 92 95 A 28 28 0 0 1 120 67" fill="none" stroke="#0284c7" stroke-width="2"/>
                    <text x="86" y="76" font-size="13" font-weight="bold" fill="#0f172a" text-anchor="middle">١٣٩°</text>
                </svg>`;
            },
            q4: function () {
                return `
                <svg viewBox="0 0 250 135" class="w-full max-w-[250px] h-auto mx-auto" role="img" aria-label="مستقيمان متوازيان يقطعهما قاطع">
                    <line x1="25" y1="36" x2="225" y2="36" stroke="#0f172a" stroke-width="2.5" stroke-linecap="round"/>
                    <line x1="25" y1="98" x2="225" y2="98" stroke="#0f172a" stroke-width="2.5" stroke-linecap="round"/>
                    <polygon points="118,36 111,32 111,40" fill="#0f172a"/>
                    <polygon points="118,98 111,94 111,102" fill="#0f172a"/>
                    <line x1="162" y1="14" x2="86" y2="122" stroke="#1e3a8a" stroke-width="2.5" stroke-linecap="round"/>
                    <text x="131" y="28" font-size="12" font-weight="bold" fill="#1e3a8a">١</text>
                    <text x="154" y="51" font-size="12" font-weight="bold" fill="#0f172a">٢</text>
                    <text x="122" y="51" font-size="12" font-weight="bold" fill="#0f172a">٣</text>
                    <text x="98" y="88" font-size="12" font-weight="bold" fill="#dc2626">٤</text>
                </svg>`;
            },
            q5: function () {
                return `
                <svg viewBox="0 0 250 135" class="w-full max-w-[250px] h-auto mx-auto" role="img" aria-label="مستقيمان متقاطعان">
                    <line x1="25" y1="68" x2="225" y2="68" stroke="#0f172a" stroke-width="2.5"/>
                    <polygon points="25,68 35,63 35,73" fill="#0f172a"/>
                    <polygon points="225,68 215,63 215,73" fill="#0f172a"/>
                    <line x1="105" y1="18" x2="145" y2="118" stroke="#1e3a8a" stroke-width="2.5"/>
                    <polygon points="105,18 103,29 113,26" fill="#1e3a8a"/>
                    <polygon points="145,118 137,109 147,107" fill="#1e3a8a"/>
                    <path d="M 103 68 A 22 22 0 0 1 112 48" fill="none" stroke="#dc2626" stroke-width="2"/>
                    <text x="90" y="61" font-size="13" font-weight="bold" fill="#dc2626" text-anchor="middle">٥س°</text>
                    <path d="M 147 68 A 22 22 0 0 1 138 88" fill="none" stroke="#0f172a" stroke-width="2"/>
                    <text x="158" y="81" font-size="13" font-weight="bold" fill="#0f172a" text-anchor="middle">٧٥°</text>
                </svg>`;
            },
            q9_10: function () {
                return `
                <svg viewBox="0 0 320 140" class="w-full max-w-[320px] h-auto mx-auto" role="img" aria-label="مثلثان متطابقان">
                    <polygon points="32,115 135,115 135,28" fill="#eff6ff" stroke="#1e3a8a" stroke-width="2.2" stroke-linejoin="round"/>
                    <text x="24" y="124" font-size="12" font-weight="bold" fill="#0f172a">أ</text>
                    <text x="53" y="108" font-size="11" font-weight="bold" fill="#64748b" fill-opacity="0.65" text-anchor="middle">٢٨°</text>
                    <text x="141" y="124" font-size="12" font-weight="bold" fill="#0f172a">ب</text>
                    <text x="139" y="24" font-size="12" font-weight="bold" fill="#0f172a">جـ</text>
                    <text x="122" y="54" font-size="11" font-weight="bold" fill="#1e3a8a">٤٥°</text>
                    <text x="80" y="131" font-size="11" font-weight="bold" fill="#0f172a" text-anchor="middle">٥ ملم</text>
                    <text x="72" y="64" font-size="11" font-weight="bold" fill="#0f172a" text-anchor="middle">١١ ملم</text>

                    <polygon points="185,115 288,115 288,28" fill="#f0fdf4" stroke="#15803d" stroke-width="2.2" stroke-linejoin="round"/>
                    <text x="176" y="124" font-size="12" font-weight="bold" fill="#0f172a">هـ</text>
                    <text x="294" y="124" font-size="12" font-weight="bold" fill="#0f172a">و</text>
                    <text x="292" y="24" font-size="12" font-weight="bold" fill="#0f172a">ز</text>
                </svg>`;
            },
            q13: function () {
                return `
                <svg viewBox="0 0 320 135" class="w-full max-w-[320px] h-auto mx-auto" role="img" aria-label="جملة تطابق مثلثين بالأخضر والأحمر مع الأضلاع المتناظرة">
                    <!-- المثلث الأخضر: ب جـ د -->
                    <polygon points="32,106 122,106 77,26" fill="#dcfce7" stroke="#15803d" stroke-width="2.4" stroke-linejoin="round"/>
                    <text x="24" y="117" font-size="12" font-weight="bold" fill="#14532d">جـ</text>
                    <text x="128" y="117" font-size="12" font-weight="bold" fill="#14532d">ب</text>
                    <text x="77" y="17" font-size="12" font-weight="bold" fill="#14532d" text-anchor="middle">د</text>

                    <!-- المثلث الأحمر: و هـ ز -->
                    <polygon points="198,106 288,106 243,26" fill="#fee2e2" stroke="#dc2626" stroke-width="2.4" stroke-linejoin="round"/>
                    <text x="190" y="117" font-size="12" font-weight="bold" fill="#991b1b">و</text>
                    <text x="294" y="117" font-size="12" font-weight="bold" fill="#991b1b">هـ</text>
                    <text x="243" y="17" font-size="12" font-weight="bold" fill="#991b1b" text-anchor="middle">ز</text>
                    <!-- علامات تطابق الأضلاع المتناظرة للمثلث الأحمر -->
                    <line x1="240" y1="102" x2="240" y2="110" stroke="#dc2626" stroke-width="2"/>
                    <line x1="246" y1="102" x2="246" y2="110" stroke="#dc2626" stroke-width="2"/>
                    <line x1="216" y1="63" x2="223" y2="67" stroke="#dc2626" stroke-width="2"/>
                    <line x1="263" y1="67" x2="270" y2="63" stroke="#dc2626" stroke-width="2"/>
                    <line x1="265" y1="70" x2="272" y2="66" stroke="#dc2626" stroke-width="2"/>
                </svg>`;
            },
            q15: function () {
                return `
                <svg viewBox="0 0 240 120" class="w-full max-w-[240px] h-auto mx-auto" role="img" aria-label="زاويتان متقابلتان بالرأس">
                    <line x1="35" y1="25" x2="205" y2="95" stroke="#0f172a" stroke-width="2.5" stroke-linecap="round"/>
                    <line x1="35" y1="95" x2="205" y2="25" stroke="#1e3a8a" stroke-width="2.5" stroke-linecap="round"/>
                    <text x="64" y="65" font-size="14" font-weight="bold" fill="#dc2626" text-anchor="middle">١</text>
                    <text x="176" y="65" font-size="14" font-weight="bold" fill="#1e3a8a" text-anchor="middle">٢</text>
                </svg>`;
            }
        };

        // دوال مساعدة
        function toArabicDigits(num) {
            const arabicMap = ['٠', '١', '٢', '٣', '٤', '٥', '٦', '٧', '٨', '٩'];
            return String(num).replace(/\d/g, d => arabicMap[Number(d)]);
        }

        function formatScoreDisplay(val) {
            const rounded = Math.round(val * 100) / 100;
            const str = Number.isInteger(rounded) ? String(rounded) : rounded.toFixed(1).replace(/\.0$/, '');
            return toArabicDigits(str);
        }

        function formatSecondsToClock(sec) {
            const safeSec = Math.max(0, Math.floor(sec));
            const mins = Math.floor(safeSec / 60);
            const rem = safeSec % 60;
            const mm = String(mins).padStart(2, '0');
            const ss = String(rem).padStart(2, '0');
            return toArabicDigits(`${mm}:${ss}`);
        }

        function normalizeName(name) {
            return (name || '')
                .trim()
                .replace(/\s+/g, ' ')
                .replace(/[إأآا]/g, 'ا')
                .replace(/ى/g, 'ي')
                .replace(/ة/g, 'ه')
                .replace(/[\u064B-\u065F]/g, '')
                .toLowerCase();
        }

        function normalizeAnswerText(txt) {
            return (txt || '')
                .trim()
                .replace(/\s+/g, ' ')
                .replace(/[إأآا]/g, 'ا')
                .replace(/ى/g, 'ي')
                .replace(/ة/g, 'ه')
                .replace(/[\u064B-\u065F]/g, '')
                .toLowerCase();
        }

        // إدارة سجل المحاولات المكتملة
        function loadRecordsMap() {
            try {
                const raw = localStorage.getItem(RECORDS_STORAGE_KEY);
                const parsed = raw ? JSON.parse(raw) : {};
                return (parsed && typeof parsed === 'object') ? parsed : {};
            } catch (e) {
                return {};
            }
        }

        function saveRecordForStudent(studentName, recordObj) {
            const norm = normalizeName(studentName);
            if (!norm) return;
            const map = loadRecordsMap();
            map[norm] = recordObj;
            try {
                localStorage.setItem(RECORDS_STORAGE_KEY, JSON.stringify(map));
            } catch (e) {
                // تجاهل خطأ التخزين في حال عدم توفره
            }
        }

        function getRecordByName(studentName) {
            const norm = normalizeName(studentName);
            if (!norm) return null;
            const map = loadRecordsMap();
            return map[norm] || null;
        }

        // إدارة قائمة الأسماء المحجوزة أو المكتملة لمنع تكرار المحاولة بنفس الاسم
        function loadLockedNamesMap() {
            try {
                const raw = localStorage.getItem(ACTIVE_LOCKS_STORAGE_KEY);
                const parsed = raw ? JSON.parse(raw) : {};
                return (parsed && typeof parsed === 'object') ? parsed : {};
            } catch (e) {
                return {};
            }
        }

        function lockStudentNameAttempt(studentName, classroom, statusLabel = 'completed') {
            const norm = normalizeName(studentName);
            if (!norm) return;
            const locks = loadLockedNamesMap();
            const prev = locks[norm] || {};
            locks[norm] = {
                studentName: (studentName || '').trim(),
                classroom: (classroom || prev.classroom || 'ثانية ثالث').trim(),
                status: prev.status === 'completed' ? 'completed' : statusLabel,
                updatedAt: new Date().toISOString()
            };
            try {
                localStorage.setItem(ACTIVE_LOCKS_STORAGE_KEY, JSON.stringify(locks));
            } catch (e) {
                // تجاهل خطأ التخزين في حال عدم توفره
            }
        }

        function getBlockedAttemptInfo(studentName) {
            const norm = normalizeName(studentName);
            if (!norm) return null;
            const existingRecord = getRecordByName(studentName);
            if (existingRecord) {
                return {
                    isCompleted: true,
                    record: existingRecord,
                    studentName: existingRecord.studentName,
                    classroom: existingRecord.classroom
                };
            }
            const locks = loadLockedNamesMap();
            if (locks[norm]) {
                return {
                    isCompleted: false,
                    record: null,
                    studentName: locks[norm].studentName || (studentName || '').trim(),
                    classroom: locks[norm].classroom || 'ثانية ثالث'
                };
            }
            return null;
        }

        // خلط الأسئلة عشوائياً لكل طالب
        function shuffleQuestionsList(list) {
            const arr = list.slice();
            for (let i = arr.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                const tmp = arr[i];
                arr[i] = arr[j];
                arr[j] = tmp;
            }
            return arr;
        }

        // نوافذ التنبيه والتأكيد
        function showAlertModal(message) {
            const msgEl = document.getElementById('alert-modal-msg');
            const modalEl = document.getElementById('alert-modal');
            if (msgEl && modalEl) {
                msgEl.textContent = message;
                modalEl.classList.remove('hidden');
            }
        }

        function closeAlertModal() {
            const modalEl = document.getElementById('alert-modal');
            if (modalEl) modalEl.classList.add('hidden');
        }

        // التبديل بين الشاشات
        function showView(viewId) {
            ['instructions-view', 'quiz-view', 'locked-view', 'result-view'].forEach(id => {
                const el = document.getElementById(id);
                if (el) {
                    if (id === viewId) el.classList.remove('hidden');
                    else el.classList.add('hidden');
                }
            });
        }

        function returnToInstructionsForNewStudent() {
            const nameInput = document.getElementById('student-name');
            if (nameInput) nameInput.value = '';
            const statusBox = document.getElementById('name-attempt-status');
            if (statusBox) {
                statusBox.classList.add('hidden');
                statusBox.innerHTML = '';
            }
            const timerValueEl = document.getElementById('timer-value');
            if (timerValueEl) timerValueEl.textContent = formatSecondsToClock(QUIZ_DURATION_SECONDS);
            showView('instructions-view');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function handleNameInputCheck() {
            const nameInput = document.getElementById('student-name');
            const statusBox = document.getElementById('name-attempt-status');
            if (!nameInput || !statusBox) return;

            const blocked = getBlockedAttemptInfo(nameInput.value);
            if (blocked && blocked.isCompleted && blocked.record) {
                const existing = blocked.record;
                statusBox.classList.remove('hidden');
                statusBox.innerHTML = `
                    <div class="flex flex-wrap items-center justify-between gap-2 text-xs sm:text-sm">
                        <span class="font-bold text-red-700">
                            تنبيه: تم إتمام الاختبار مسبقاً باسم «${existing.studentName}» (${existing.classroom}) — الدرجة: ${formatScoreDisplay(existing.score)} / ٢٠. لا يُسمح بإعادة المحاولة بنفس الاسم.
                        </span>
                        <button type="button" onclick="openExistingResult('${encodeURIComponent(normalizeName(existing.studentName))}')"
                            class="bg-[#1e3a8a] hover:bg-[#172554] text-white font-bold px-3 py-1.5 rounded-lg text-xs transition cursor-pointer">
                            عرض ورقة النتيجة
                        </button>
                    </div>
                `;
            } else if (blocked) {
                statusBox.classList.remove('hidden');
                statusBox.innerHTML = `
                    <div class="flex flex-wrap items-center justify-between gap-2 text-xs sm:text-sm">
                        <span class="font-bold text-red-700">
                            تنبيه: الاسم «${blocked.studentName}» (${blocked.classroom}) مسجل مسبقاً في محاولة اختبار على هذا المتصفح. لا يُسمح بتكرار الاختبار بنفس الاسم.
                        </span>
                    </div>
                `;
            } else {
                statusBox.classList.add('hidden');
                statusBox.innerHTML = '';
            }
        }

        function openExistingResult(encodedNormKey) {
            const normKey = decodeURIComponent(encodedNormKey || '');
            const map = loadRecordsMap();
            const rec = map[normKey];
            if (!rec) return;
            activeResultRecord = rec;
            renderResultAndPrintSheet(rec);
            showView('result-view');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // بدء الاختبار وتشغيل المؤقت التنازلي (٣٠ دقيقة)
        function startQuiz() {
            const nameInput = document.getElementById('student-name');
            const classInput = document.getElementById('student-class');
            const studentName = (nameInput ? nameInput.value : '').trim();
            const classroom = (classInput ? classInput.value : '').trim();

            if (!studentName) {
                showAlertModal('يرجى كتابة الاسم الثلاثي للطالب قبل بدء الاختبار.');
                if (nameInput) nameInput.focus();
                return;
            }
            if (!classroom) {
                showAlertModal('يرجى اختيار الفصل الدراسي (ثانية ثالث، ثانية رابع، ثانية خامس).');
                if (classInput) classInput.focus();
                return;
            }

            const blockedInfo = getBlockedAttemptInfo(studentName);
            if (blockedInfo) {
                const lockInfoEl = document.getElementById('locked-student-info');
                const lockScoreEl = document.getElementById('locked-score-badge');
                if (blockedInfo.isCompleted && blockedInfo.record) {
                    const existingRecord = blockedInfo.record;
                    activeResultRecord = existingRecord;
                    renderResultAndPrintSheet(existingRecord);
                    if (lockInfoEl) {
                        lockInfoEl.innerHTML = `
                            <p class="text-sm sm:text-base font-bold text-slate-800">الطالب: <span class="text-[#1e3a8a]">${existingRecord.studentName}</span></p>
                            <p class="text-xs sm:text-sm font-semibold text-slate-600 mt-1">الفصل: <span class="text-[#1e3a8a]">${existingRecord.classroom}</span></p>
                            <p class="text-xs text-red-700 font-bold mt-2">تم إنهاء المحاولة مسبقاً ولا يُسمح بإعادتها بنفس الاسم. الرجاء طباعة الورقة وتسليمها للمعلم في الفصل.</p>
                        `;
                    }
                    if (lockScoreEl) {
                        lockScoreEl.innerHTML = `
                            <div class="text-xs font-bold">الدرجة النهائية</div>
                            <div class="text-2xl font-extrabold my-0.5">${formatScoreDisplay(existingRecord.score)} / ٢٠</div>
                            <div class="text-[11px] font-bold">معتمد</div>
                        `;
                    }
                } else {
                    if (lockInfoEl) {
                        lockInfoEl.innerHTML = `
                            <p class="text-sm sm:text-base font-bold text-slate-800">الطالب: <span class="text-[#1e3a8a]">${blockedInfo.studentName}</span></p>
                            <p class="text-xs sm:text-sm font-semibold text-slate-600 mt-1">الفصل: <span class="text-[#1e3a8a]">${blockedInfo.classroom}</span></p>
                            <p class="text-xs text-red-700 font-bold mt-2">لا يمكن تكرار الاختبار بنفس الاسم؛ يرجى استخدام اسم طالب مختلف إذا كنت طالباً آخر.</p>
                        `;
                    }
                    if (lockScoreEl) {
                        lockScoreEl.innerHTML = `
                            <div class="text-xs font-bold">محظور</div>
                            <div class="text-lg font-extrabold my-0.5">تكرار الاسم</div>
                            <div class="text-[11px] font-bold">مرة واحدة</div>
                        `;
                    }
                }
                showView('locked-view');
                return;
            }

            // حجز الاسم فوراً عند بدء الاختبار لمنع تكراره بنفس الاسم
            lockStudentNameAttempt(studentName, classroom, 'started');

            sessionQuestions = shuffleQuestionsList(baseQuestions);
            currentQuestionIndex = 0;
            userAnswers = {};
            quizStartTimestamp = Date.now();
            remainingSeconds = QUIZ_DURATION_SECONDS;
            isQuizSubmitted = false;

            const badgeName = document.getElementById('badge-student-name');
            const badgeClass = document.getElementById('badge-student-class');
            if (badgeName) badgeName.textContent = studentName;
            if (badgeClass) badgeClass.textContent = classroom;

            renderQuizQuestions();
            showView('quiz-view');
            updateProgressDisplay();
            startCountdownTimer();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function startCountdownTimer() {
            if (timerIntervalId) {
                clearInterval(timerIntervalId);
                timerIntervalId = null;
            }

            const timerBox = document.getElementById('timer-box');
            const timerValueEl = document.getElementById('timer-value');

            const tick = () => {
                if (isQuizSubmitted) {
                    clearInterval(timerIntervalId);
                    timerIntervalId = null;
                    return;
                }

                const elapsed = Math.floor((Date.now() - quizStartTimestamp) / 1000);
                remainingSeconds = Math.max(0, QUIZ_DURATION_SECONDS - elapsed);

                if (timerValueEl) {
                    timerValueEl.textContent = formatSecondsToClock(remainingSeconds);
                }

                if (timerBox) {
                    if (remainingSeconds <= 180) {
                        timerBox.classList.remove('bg-white/10', 'border-white/25');
                        timerBox.classList.add('bg-red-600/90', 'border-red-300', 'animate-pulse');
                    } else {
                        timerBox.classList.remove('bg-red-600/90', 'border-red-300', 'animate-pulse');
                        timerBox.classList.add('bg-white/10', 'border-white/25');
                    }
                }

                if (remainingSeconds <= 0) {
                    clearInterval(timerIntervalId);
                    timerIntervalId = null;
                    gradeQuiz(true);
                }
            };

            tick();
            timerIntervalId = setInterval(tick, 1000);
        }

        function renderQuizQuestions() {
            const container = document.getElementById('questions-container');
            if (!container || !sessionQuestions.length) return;

            const safeIdx = Math.max(0, Math.min(currentQuestionIndex, sessionQuestions.length - 1));
            currentQuestionIndex = safeIdx;
            const q = sessionQuestions[safeIdx];
            const qNumArabic = toArabicDigits(safeIdx + 1);
            const totalArabic = toArabicDigits(sessionQuestions.length);
            const ptsText = toArabicDigits(q.points);

            let diagramHtml = '';
            if (q.svgKey && typeof svgDiagrams[q.svgKey] === 'function') {
                diagramHtml = `<div class="my-3 p-3 bg-slate-50 border border-slate-200 rounded-xl flex items-center justify-center">${svgDiagrams[q.svgKey]()}</div>`;
            }

            let bodyHtml = '';
            if (q.type === 'mcq' && Array.isArray(q.options)) {
                bodyHtml = `
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 mt-4">
                        ${q.options.map(opt => {
                            const isChecked = userAnswers[q.id] === opt.key;
                            return `
                                <label class="flex items-center gap-3 p-3.5 rounded-xl border cursor-pointer transition select-none ${
                                    isChecked
                                        ? 'bg-blue-50 border-[#1e3a8a] ring-2 ring-[#1e3a8a]/20'
                                        : 'bg-white border-slate-200 hover:border-[#0284c7] hover:bg-sky-50/40'
                                }">
                                    <input type="radio" name="q_${q.id}" value="${opt.key}" ${isChecked ? 'checked' : ''}
                                        onchange="selectMcqOption(${q.id}, '${opt.key}')"
                                        class="w-4 h-4 accent-[#1e3a8a] cursor-pointer">
                                    <span class="font-extrabold text-[#1e3a8a] text-sm">${opt.key})</span>
                                    <span class="font-bold text-slate-800 text-sm sm:text-base">${opt.label}</span>
                                </label>
                            `;
                        }).join('')}
                    </div>
                `;
            } else {
                const currentVal = userAnswers[q.id] || '';
                bodyHtml = `
                    <div class="mt-4">
                        <input type="text" value="${currentVal.replace(/"/g, '&quot;')}"
                            placeholder="${q.placeholder || 'اكتب إجابتك هنا...'}"
                            oninput="updateFillAnswer(${q.id}, this.value)"
                            class="w-full sm:w-96 px-4 py-3 rounded-xl border-2 border-slate-200 focus:border-[#1e3a8a] focus:outline-none bg-slate-50 focus:bg-white font-bold text-slate-800 text-sm sm:text-base transition">
                    </div>
                `;
            }

            container.innerHTML = `
                <article class="bg-white rounded-2xl p-6 shadow-sm border border-slate-200 min-h-[260px] flex flex-col justify-between">
                    <div>
                        <div class="flex items-start justify-between gap-3 pb-3 border-b border-slate-100">
                            <div class="flex items-start gap-3">
                                <span class="w-9 h-9 rounded-full bg-[#1e3a8a] text-white font-extrabold text-sm flex items-center justify-center shrink-0 mt-0.5">${qNumArabic}</span>
                                <div>
                                    <span class="text-xs font-bold text-slate-400 block mb-0.5">صفحة السؤال ${qNumArabic} من ${totalArabic}</span>
                                    <h3 class="text-base sm:text-lg font-extrabold text-slate-900 leading-relaxed">${q.text}</h3>
                                </div>
                            </div>
                            <span class="text-xs font-extrabold text-[#0284c7] bg-sky-50 border border-sky-200 px-3 py-1 rounded-full shrink-0">${ptsText} ${q.points === 1 ? 'درجة' : 'درجات'}</span>
                        </div>
                        ${diagramHtml}
                        ${bodyHtml}
                    </div>
                </article>
            `;

            const stepEl = document.getElementById('question-step-indicator');
            const prevBtn = document.getElementById('prev-question-btn');
            const nextBtn = document.getElementById('next-question-btn');

            if (stepEl) {
                stepEl.textContent = `سؤال ${qNumArabic} من ${totalArabic}`;
            }
            if (prevBtn) {
                prevBtn.disabled = safeIdx === 0;
            }
            if (nextBtn) {
                nextBtn.disabled = safeIdx >= sessionQuestions.length - 1;
            }
        }

        function goToPreviousQuestion() {
            if (currentQuestionIndex > 0) {
                currentQuestionIndex -= 1;
                renderQuizQuestions();
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }
        }

        function goToNextQuestion() {
            if (currentQuestionIndex < sessionQuestions.length - 1) {
                currentQuestionIndex += 1;
                renderQuizQuestions();
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }
        }

        function selectMcqOption(qId, optKey) {
            userAnswers[qId] = optKey;
            renderQuizQuestions();
            updateProgressDisplay();
        }

        function updateFillAnswer(qId, val) {
            userAnswers[qId] = val;
            updateProgressDisplay();
        }

        function isQuestionAnswered(q) {
            const ans = userAnswers[q.id];
            if (ans === undefined || ans === null) return false;
            return String(ans).trim().length > 0;
        }

        function updateProgressDisplay() {
            const total = sessionQuestions.length || baseQuestions.length;
            const answeredCount = sessionQuestions.filter(isQuestionAnswered).length;
            const countEl = document.getElementById('answered-count-text');
            const barEl = document.getElementById('progress-bar-fill');

            if (countEl) {
                countEl.textContent = `${toArabicDigits(answeredCount)} / ${toArabicDigits(total)}`;
            }
            if (barEl) {
                const pct = total > 0 ? Math.round((answeredCount / total) * 100) : 0;
                barEl.style.width = `${pct}%`;
            }
        }

        function openFinishModal() {
            if (isQuizSubmitted) return;
            const unanswered = [];
            sessionQuestions.forEach((q, idx) => {
                if (!isQuestionAnswered(q)) unanswered.push(idx + 1);
            });

            const msgEl = document.getElementById('finish-modal-msg');
            const modalEl = document.getElementById('finish-modal');
            if (msgEl && modalEl) {
                if (unanswered.length > 0) {
                    const nums = unanswered.map(n => toArabicDigits(n)).join(' ، ');
                    msgEl.innerHTML = `تنبيه: لم تقم بالإجابة عن <strong>${toArabicDigits(unanswered.length)}</strong> سؤال/أسئلة (أرقام: <span class="text-red-600 font-bold">${nums}</span>).<br>هل ترغب في اعتماد الإجابات الحالية وتصحيح الاختبار؟`;
                } else {
                    msgEl.textContent = `لقد أجبت عن جميع الأسئلة (${toArabicDigits(sessionQuestions.length)} سؤالاً). هل أنت متأكد من إنهاء الاختبار وعرض التصحيح اليدوي والنتيجة؟`;
                }
                modalEl.classList.remove('hidden');
            }
        }

        function closeFinishModal() {
            const modalEl = document.getElementById('finish-modal');
            if (modalEl) modalEl.classList.add('hidden');
        }

        function gradeQuiz(autoByTimer = false) {
            if (isQuizSubmitted) return;
            isQuizSubmitted = true;

            if (timerIntervalId) {
                clearInterval(timerIntervalId);
                timerIntervalId = null;
            }
            closeFinishModal();

            const nameInput = document.getElementById('student-name');
            const classInput = document.getElementById('student-class');
            const studentName = (nameInput ? nameInput.value : '').trim() || 'طالب';
            const classroom = (classInput ? classInput.value : '').trim() || 'ثانية ثالث';

            const elapsedSeconds = Math.min(
                QUIZ_DURATION_SECONDS,
                Math.max(1, Math.floor((Date.now() - quizStartTimestamp) / 1000))
            );

            let totalScore = 0;
            let correctCount = 0;

            const evaluatedItems = sessionQuestions.map((q, idx) => {
                const rawUserVal = userAnswers[q.id];
                const userStr = rawUserVal !== undefined && rawUserVal !== null ? String(rawUserVal).trim() : '';
                let isCorrect = false;
                let studentAnswerLabel = 'لم يُجب';
                let correctAnswerLabel = '';

                if (q.type === 'mcq') {
                    const chosenOpt = (q.options || []).find(o => o.key === userStr);
                    if (chosenOpt) {
                        studentAnswerLabel = `${chosenOpt.key}) ${chosenOpt.label.replace(/<[^>]*>/g, '')}`;
                    }
                    const rightOpt = (q.options || []).find(o => o.key === q.correctKey);
                    correctAnswerLabel = rightOpt
                        ? `${rightOpt.key}) ${rightOpt.label.replace(/<[^>]*>/g, '')}`
                        : q.correctKey;

                    isCorrect = userStr === q.correctKey;
                } else {
                    studentAnswerLabel = userStr || 'لم يُجب';
                    correctAnswerLabel = q.correctDisplay || '';
                    const normUser = normalizeAnswerText(userStr);
                    const acceptedList = (q.acceptedAnswers || []).map(a => normalizeAnswerText(a));
                    if (normUser && acceptedList.includes(normUser)) {
                        isCorrect = true;
                    }
                }

                const earnedPoints = isCorrect ? q.points : 0;
                totalScore += earnedPoints;
                if (isCorrect) correctCount += 1;

                return {
                    displayIndex: idx + 1,
                    questionId: q.id,
                    type: q.type,
                    text: q.text,
                    svgKey: q.svgKey || null,
                    points: q.points,
                    earnedPoints: earnedPoints,
                    isCorrect: isCorrect,
                    studentAnswerLabel: studentAnswerLabel,
                    correctAnswerLabel: correctAnswerLabel
                };
            });

            const roundedScore = Math.round(totalScore * 100) / 100;

            const record = {
                studentName: studentName,
                classroom: classroom,
                score: roundedScore,
                maxScore: 20,
                correctCount: correctCount,
                totalQuestions: sessionQuestions.length,
                timeSpentText: formatSecondsToClock(elapsedSeconds),
                autoByTimer: Boolean(autoByTimer),
                completedAt: new Date().toLocaleDateString('ar-SA'),
                items: evaluatedItems
            };

            saveRecordForStudent(studentName, record);
            lockStudentNameAttempt(studentName, classroom, 'completed');
            activeResultRecord = record;

            renderResultAndPrintSheet(record);
            showView('result-view');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function renderResultAndPrintSheet(record) {
            const nameEl = document.getElementById('res-student-name');
            const classEl = document.getElementById('res-student-class');
            const scoreEl = document.getElementById('res-score-val');
            const correctCountEl = document.getElementById('res-correct-count');
            const timeTakenEl = document.getElementById('res-time-taken');
            const noticeEl = document.getElementById('res-auto-submit-note');
            const reviewListEl = document.getElementById('graded-review-list');
            const printSheetEl = document.getElementById('print-sheet');

            if (nameEl) nameEl.textContent = record.studentName;
            if (classEl) classEl.textContent = record.classroom;
            if (scoreEl) scoreEl.textContent = formatScoreDisplay(record.score);
            if (correctCountEl) correctCountEl.textContent = toArabicDigits(record.correctCount);
            const totalCountEl = document.getElementById('res-total-count');
            if (totalCountEl) totalCountEl.textContent = toArabicDigits(record.totalQuestions || baseQuestions.length);
            if (timeTakenEl) timeTakenEl.textContent = record.timeSpentText;

            if (noticeEl) {
                if (record.autoByTimer) {
                    noticeEl.classList.remove('hidden');
                    noticeEl.textContent = 'تم تسليم الاختبار وتصحيحه تلقائياً لانتهاء مدة ٣٠ دقيقة.';
                } else {
                    noticeEl.classList.add('hidden');
                }
            }

            if (reviewListEl) {
                reviewListEl.innerHTML = record.items.map(item => {
                    const numAr = toArabicDigits(item.displayIndex);
                    const ptsAr = toArabicDigits(item.points);
                    const earnedAr = formatScoreDisplay(item.earnedPoints);
                    const redMark = item.isCorrect
                        ? `<span class="red-pen-mark text-xl font-black px-2 py-0.5 rounded-lg bg-red-50/80">✓</span>`
                        : `<span class="red-pen-mark text-xl font-black px-2 py-0.5 rounded-lg bg-red-50/80">✗</span>`;

                    let svgBox = '';
                    if (item.svgKey && typeof svgDiagrams[item.svgKey] === 'function') {
                        svgBox = `<div class="my-2 p-2 bg-slate-50 border border-slate-200 rounded-lg flex justify-center">${svgDiagrams[item.svgKey]()}</div>`;
                    }

                    return `
                        <div class="p-4 rounded-xl border ${item.isCorrect ? 'border-emerald-200 bg-emerald-50/20' : 'border-red-200 bg-red-50/20'}">
                            <div class="flex items-start justify-between gap-3">
                                <div class="flex items-start gap-2.5">
                                    <span class="w-7 h-7 rounded-full bg-[#1e3a8a] text-white text-xs font-extrabold flex items-center justify-center shrink-0 mt-0.5">${numAr}</span>
                                    <div class="text-sm sm:text-base font-extrabold text-slate-900">${item.text}</div>
                                </div>
                                <div class="flex items-center gap-2 shrink-0">
                                    <span class="red-pen-mark text-xs sm:text-sm font-black">${earnedAr} / ${ptsAr}</span>
                                    ${redMark}
                                </div>
                            </div>
                            ${svgBox}
                            <div class="mt-2.5 pt-2 border-t border-slate-200/80 flex flex-wrap items-center justify-between gap-2 text-xs sm:text-sm font-bold">
                                <div>
                                    <span class="text-slate-600">إجابة الطالب: </span>
                                    <span class="${item.isCorrect ? 'text-emerald-700' : 'text-red-700'}">${item.studentAnswerLabel}</span>
                                </div>
                                <div>
                                    <span class="text-slate-600">الإجابة الصحيحة: </span>
                                    <span class="text-[#1e3a8a]">${item.correctAnswerLabel}</span>
                                </div>
                            </div>
                        </div>
                    `;
                }).join('');
            }

            if (printSheetEl) {
                const cardsHtml = record.items.map(item => {
                    const numAr = toArabicDigits(item.displayIndex);
                    const ptsAr = toArabicDigits(item.points);
                    const earnedAr = formatScoreDisplay(item.earnedPoints);
                    const markSym = item.isCorrect ? '✓' : '✗';
                    const plainTitle = item.text.replace(/<[^>]*>/g, '');

                    let miniSvg = '';
                    if (item.svgKey && typeof svgDiagrams[item.svgKey] === 'function') {
                        miniSvg = `<div class="print-svg-box">${svgDiagrams[item.svgKey]()}</div>`;
                    }

                    return `
                        <div class="print-q-card">
                            <div class="print-q-header">
                                <span>س${numAr}: ${plainTitle}</span>
                                <span class="print-red-mark">${earnedAr}/${ptsAr} ${markSym}</span>
                            </div>
                            ${miniSvg}
                            <div class="print-q-ans">
                                <div><span class="text-slate-600">إجابته:</span> <strong class="print-red-mark">${item.studentAnswerLabel}</strong></div>
                                <div><span class="text-slate-600">الصحيحة:</span> <strong class="text-slate-900">${item.correctAnswerLabel}</strong></div>
                            </div>
                        </div>
                    `;
                }).join('');

                printSheetEl.innerHTML = `
                    <div class="print-header-bar">
                        <div>
                            <div class="print-title">اختبار الفترة الثانية عن بُعد — مادة الرياضيات (الصف الثاني متوسط)</div>
                            <div class="print-meta-row">
                                <span><strong>الطالب:</strong> ${record.studentName}</span>
                                <span><strong>الفصل:</strong> ${record.classroom}</span>
                                <span><strong>الزمن:</strong> ${record.timeSpentText}</span>
                                <span><strong>التاريخ:</strong> ${record.completedAt}</span>
                            </div>
                        </div>
                        <div class="print-score-stamp">
                            <div style="font-size: 9pt;">الدرجة النهائية</div>
                            <div style="font-size: 13pt;">${formatScoreDisplay(record.score)} / ٢٠</div>
                        </div>
                    </div>

                    <div class="print-grid">
                        ${cardsHtml}
                    </div>

                    <div class="print-footer-bar">
                        <span>الرجاء طباعة الورقة وتسليمها للمعلم في الفصل.</span>
                        <span class="inline-flex items-center gap-2">
                            <span>التوقيع:</span>
                            <svg viewBox="0 0 110 28" class="w-24 h-6 inline-block" aria-label="توقيع المعلم">
                                <path d="M 8 20 C 22 6, 34 24, 48 12 C 60 2, 72 22, 86 13 C 94 8, 100 15, 104 12" fill="none" stroke="#1e3a8a" stroke-width="2" stroke-linecap="round"/>
                            </svg>
                        </span>
                    </div>
                `;
            }
        }

        function triggerPrintSheet() {
            if (!activeResultRecord) {
                const nameInput = document.getElementById('student-name');
                const classroomInput = document.getElementById('student-class');
                const found = getRecordByName(nameInput ? nameInput.value : '');
                if (found) {
                    activeResultRecord = found;
                } else {
                    activeResultRecord = {
                        studentName: (nameInput && nameInput.value.trim()) ? nameInput.value.trim() : 'طالب',
                        classroom: (classroomInput && classroomInput.value.trim()) ? classroomInput.value.trim() : 'ثانية ثالث',
                        score: 0,
                        maxScore: 20,
                        correctCount: 0,
                        totalQuestions: baseQuestions.length,
                        timeSpentText: formatSecondsToClock(0),
                        autoByTimer: false,
                        completedAt: new Date().toLocaleDateString('ar-SA'),
                        items: baseQuestions.map((q, idx) => ({
                            displayIndex: idx + 1,
                            questionId: q.id,
                            type: q.type,
                            text: q.text,
                            svgKey: q.svgKey || null,
                            points: q.points,
                            earnedPoints: 0,
                            isCorrect: false,
                            studentAnswerLabel: 'لم يُجب',
                            correctAnswerLabel: q.type === 'mcq'
                                ? ((q.options || []).find(o => o.key === q.correctKey)?.label || q.correctKey)
                                : (q.correctDisplay || '')
                        }))
                    };
                }
            }
            renderResultAndPrintSheet(activeResultRecord);
            setTimeout(() => {
                window.print();
            }, 60);
        }

        // تهيئة التطبيق عند تحميل الصفحة
        window.addEventListener('DOMContentLoaded', () => {
            showView('instructions-view');
            const nameInput = document.getElementById('student-name');
            if (nameInput) {
                nameInput.addEventListener('input', handleNameInputCheck);
            }
        });
    </script>
</body>
</html>
