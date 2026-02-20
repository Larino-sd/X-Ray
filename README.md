<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>نظام التشخيص الذكي - Larino AI</title>
    
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;500;800&display=swap" rel="stylesheet">

    <script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@latest/dist/tf.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/@teachablemachine/image@latest/dist/teachablemachine-image.min.js"></script>

    <style>
        :root {
            --primary-glow: #00f2ff;
            --secondary-glow: #7000ff;
            --bg-dark: #050a14;
            --glass-bg: rgba(255, 255, 255, 0.05);
            --glass-border: rgba(255, 255, 255, 0.1);
            --text-main: #ffffff;
            --text-muted: #a0a0a0;
            --danger: #ff2a2a;
            --success: #00ff88;
        }

        * { box-sizing: border-box; margin: 0; padding: 0; outline: none; }

        body {
            font-family: 'Tajawal', sans-serif;
            background-color: var(--bg-dark);
            color: var(--text-main);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            overflow-x: hidden;
            background-image: 
                radial-gradient(circle at 10% 20%, rgba(112, 0, 255, 0.1) 0%, transparent 40%),
                radial-gradient(circle at 90% 80%, rgba(0, 242, 255, 0.08) 0%, transparent 40%);
        }

        .grid-bg {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background-image: 
                linear-gradient(var(--glass-border) 1px, transparent 1px),
                linear-gradient(90deg, var(--glass-border) 1px, transparent 1px);
            background-size: 50px 50px;
            opacity: 0.1;
            z-index: -1;
            animation: moveGrid 20s linear infinite;
        }

        @keyframes moveGrid {
            0% { transform: translateY(0) rotateX(20deg); }
            100% { transform: translateY(50px) rotateX(20deg); }
        }

        .container {
            width: 90%;
            max-width: 1000px;
            background: var(--glass-bg);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border: 1px solid var(--glass-border);
            border-radius: 24px;
            padding: 40px;
            box-shadow: 0 0 40px rgba(0, 0, 0, 0.5);
            position: relative;
            z-index: 10;
            display: grid;
            grid-template-columns: 1fr;
            gap: 30px;
        }

        @media (min-width: 768px) { .container { grid-template-columns: 1.2fr 0.8fr; } }

        header { grid-column: 1 / -1; text-align: center; margin-bottom: 20px; }

        h1 {
            font-size: 2.5rem;
            font-weight: 800;
            background: linear-gradient(90deg, #fff, var(--primary-glow));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 10px;
        }

        .subtitle { color: var(--text-muted); font-size: 1rem; font-weight: 300; }

        .webcam-section {
            position: relative;
            background: #000;
            border-radius: 16px;
            overflow: hidden;
            border: 1px solid rgba(0, 242, 255, 0.3);
            box-shadow: 0 0 15px rgba(0, 242, 255, 0.1);
            min-height: 300px;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        /* تعديل: الماسح مخفي افتراضياً */
        .scanner-line {
            display: none; /* مخفي في البداية */
            position: absolute;
            top: 0; left: 0; width: 100%; height: 2px;
            background: var(--primary-glow);
            box-shadow: 0 0 10px var(--primary-glow), 0 0 20px var(--primary-glow);
            z-index: 5;
        }

        /* كلاس جديد لتفعيل الحركة */
        .scanner-active {
            display: block !important;
            animation: scan 3s ease-in-out infinite;
        }

        @keyframes scan {
            0% { top: 0%; opacity: 0; }
            10% { opacity: 1; }
            90% { opacity: 1; }
            100% { top: 100%; opacity: 0; }
        }

        .webcam-placeholder {
            color: var(--text-muted);
            font-size: 0.9rem;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 10px;
            text-align: center;
            padding: 20px;
        }

        #webcam-container canvas { width: 100% !important; height: 100% !important; object-fit: cover; }

        .results-section { display: flex; flex-direction: column; gap: 20px; }

        .status-card {
            background: rgba(255, 255, 255, 0.03);
            border-radius: 12px;
            padding: 15px;
            border-left: 3px solid var(--primary-glow);
        }

        .status-title { font-size: 0.8rem; color: var(--text-muted); margin-bottom: 5px; text-transform: uppercase; }
        .diagnosis-text { font-size: 1.5rem; font-weight: bold; color: #fff; min-height: 40px; }

        .label-container { display: flex; flex-direction: column; gap: 15px; margin-top: 20px; }
        .label-header { display: flex; justify-content: space-between; margin-bottom: 5px; font-size: 0.9rem; }
        .progress-track { width: 100%; height: 8px; background: rgba(255, 255, 255, 0.1); border-radius: 4px; overflow: hidden; }
        .progress-bar { height: 100%; width: 0%; background: linear-gradient(90deg, var(--primary-glow), var(--secondary-glow)); border-radius: 4px; transition: width 0.3s; }

        .controls { grid-column: 1 / -1; display: flex; justify-content: center; gap: 20px; margin-top: 20px; }

        .btn {
            background: transparent;
            color: var(--primary-glow);
            border: 1px solid var(--primary-glow);
            padding: 12px 30px;
            font-family: 'Tajawal', sans-serif;
            font-size: 1rem;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            text-transform: uppercase;
        }
        .btn:hover { background: var(--primary-glow); color: #000; box-shadow: 0 0 20px var(--primary-glow); }

        footer { margin-top: 50px; text-align: center; width: 100%; padding-bottom: 20px; }
        .disclaimer { background: rgba(255, 42, 42, 0.1); border: 1px solid rgba(255, 42, 42, 0.2); color: #ffaaaa; padding: 10px 20px; border-radius: 8px; font-size: 0.85rem; display: inline-block; margin-bottom: 15px; }
        .credits { font-size: 0.9rem; color: var(--text-muted); }
        .credits span { color: var(--primary-glow); }

        @media (max-width: 600px) {
            .container { padding: 20px; width: 95%; }
            h1 { font-size: 1.8rem; }
            .controls { flex-direction: column; width: 100%; }
        }
    </style>
</head>
<body>

    <div class="grid-bg"></div>

    <div class="container">
        <header>
            <h1>الماسح الطبي الذكي</h1>
            <p class="subtitle">نظام الكشف المبكر عن الالتهاب الرئوي باستخدام الذكاء الاصطناعي</p>
        </header>

        <div class="webcam-section">
            <div class="scanner-line" id="scanner"></div>
            <div id="webcam-container"></div>
            <div class="webcam-placeholder" id="placeholder">
                <i style="font-size: 2rem; margin-bottom: 10px;">📷</i>
                <span>النظام في وضع الاستعداد.<br>اضغط "تشغيل النظام" للبدء.</span>
            </div>
        </div>

        <div class="results-section">
            <div class="status-card">
                <div class="status-title">التشخيص الحالي</div>
                <div class="diagnosis-text" id="main-diagnosis">في الانتظار...</div>
            </div>

            <div class="status-card">
                <div class="status-title">تحليل البيانات (الاحتمالات)</div>
                <div class="label-container" id="label-container"></div>
            </div>
        </div>

        <div class="controls">
            <button class="btn" type="button" onclick="init()">تشغيل النظام</button>
        </div>
    </div>

    <footer>
        <div class="disclaimer">⚠ تنبيه: هذا النموذج لا يستطيع العمل في البيئة المفتوحة بكل دقة.</div>
        <div class="credits">تصميم <span style="font-family: 'Courier New';">larino</span></div>
    </footer>

    <script type="text/javascript">
        const URL = "https://teachablemachine.withgoogle.com/models/vzu4MxAHn/";
        let model, webcam, labelContainer, maxPredictions;
        let isRunning = false;

        async function init() {
            if (isRunning) return;

            const placeholder = document.getElementById('placeholder');
            const scanner = document.getElementById('scanner');
            const mainDiagnosis = document.getElementById('main-diagnosis');

            placeholder.innerHTML = "<span>جاري طلب صلاحيات الكاميرا والاتصال بالسيرفر...</span>";
            mainDiagnosis.innerText = "جاري التحضير...";

            const modelURL = URL + "model.json";
            const metadataURL = URL + "metadata.json";

            try {
                model = await tmImage.load(modelURL, metadataURL);
                maxPredictions = model.getTotalClasses();

                const flip = true;
                webcam = new tmImage.Webcam(400, 400, flip);
                await webcam.setup();
                await webcam.play();
                
                isRunning = true;
                window.requestAnimationFrame(loop);

                placeholder.style.display = 'none';
                document.getElementById("webcam-container").appendChild(webcam.canvas);
                
                // تفعيل الماسح الضوئي هنا فقط بعد نجاح الكاميرا
                scanner.classList.add('scanner-active');

                labelContainer = document.getElementById("label-container");
                labelContainer.innerHTML = "";

                for (let i = 0; i < maxPredictions; i++) {
                    let className = model.getClassLabels()[i]; 
                    let displayName = className;
                    if(className.toLowerCase().includes("pneumonia")) displayName = "التهاب رئوي (Pneumonia)";
                    if(className.toLowerCase().includes("normal")) displayName = "سليم (Normal)";

                    let div = document.createElement("div");
                    div.className = "label-item";
                    div.innerHTML = `
                        <div class="label-header"><span>${displayName}</span><span id="percent-${i}">0%</span></div>
                        <div class="progress-track"><div class="progress-bar" id="bar-${i}"></div></div>
                    `;
                    labelContainer.appendChild(div);
                }

            } catch (error) {
                console.error(error);
                // رسالة خطأ واضحة للمستخدم
                placeholder.innerHTML = `
                    <span style='color:var(--danger); font-weight:bold;'>❌ خطأ في النظام</span>
                    <span style='font-size:0.8rem; margin-top:5px;'>
                        لا يمكن تشغيل الكاميرا من الملفات مباشرة.<br>
                        يجب رفع الصفحة على استضافة (مثل Netlify)<br>
                        أو استخدام سيرفر محلي (Localhost).
                    </span>
                `;
                mainDiagnosis.innerText = "خطأ في الاتصال";
                mainDiagnosis.style.color = "var(--danger)";
            }
        }

        async function loop() {
            webcam.update();
            await predict();
            window.requestAnimationFrame(loop);
        }

        async function predict() {
            const prediction = await model.predict(webcam.canvas);
            let highestProb = 0;
            let bestClassName = "";

            for (let i = 0; i < maxPredictions; i++) {
                const probability = prediction[i].probability.toFixed(2);
                const percentage = (probability * 100).toFixed(0) + "%";
                
                document.getElementById(`percent-${i}`).innerText = percentage;
                document.getElementById(`bar-${i}`).style.width = percentage;
                
                const barElement = document.getElementById(`bar-${i}`);
                if (prediction[i].probability > 0.8) {
                    barElement.style.background = "var(--primary-glow)";
                    barElement.style.boxShadow = "0 0 15px var(--primary-glow)";
                } else {
                    barElement.style.background = "rgba(255,255,255,0.2)";
                    barElement.style.boxShadow = "none";
                }

                if (prediction[i].probability > highestProb) {
                    highestProb = prediction[i].probability;
                    let rawName = prediction[i].className;
                    if(rawName.toLowerCase().includes("pneumonia")) {
                        bestClassName = "⚠ اشتباه التهاب رئوي";
                        document.getElementById('main-diagnosis').style.color = "var(--danger)";
                    } else if(rawName.toLowerCase().includes("normal")) {
                        bestClassName = "✔ الحالة سليمة";
                        document.getElementById('main-diagnosis').style.color = "var(--success)";
                    } else {
                        bestClassName = rawName;
                        document.getElementById('main-diagnosis').style.color = "#fff";
                    }
                }
            }

            if (highestProb > 0.60) {
                document.getElementById('main-diagnosis').innerText = bestClassName;
            } else {
                document.getElementById('main-diagnosis').innerText = "تحليل الصورة...";
                document.getElementById('main-diagnosis').style.color = "var(--text-muted)";
            }
        }
    </script>
</body>
</html>
# X-Ray
