<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>التشخيص الذكي للالتهاب الرئوي | Teachable Machine</title>
    <!-- Font Awesome for icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Cairo', sans-serif;
            background: linear-gradient(145deg, #f0f7fc 0%, #e6f0f9 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
            color: #1e3c5c;
        }

        .medical-card {
            max-width: 1300px;
            width: 100%;
            background: rgba(255, 255, 255, 0.85);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border-radius: 48px;
            box-shadow: 0 20px 40px rgba(0, 35, 65, 0.15), 0 8px 20px rgba(0, 60, 110, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.5);
            overflow: hidden;
            padding: 30px;
        }

        /* Header with medical theme */
        .header {
            text-align: center;
            margin-bottom: 40px;
            position: relative;
        }

        .header h1 {
            font-size: 2.8rem;
            font-weight: 700;
            color: #0b4b7a;
            letter-spacing: -0.5px;
            text-shadow: 2px 2px 4px rgba(0,70,120,0.1);
        }

        .header h1 i {
            color: #2a86da;
            margin-left: 15px;
            font-size: 3rem;
            background: white;
            padding: 10px;
            border-radius: 50%;
            box-shadow: 0 5px 15px rgba(0,110,255,0.2);
        }

        .subhead {
            font-size: 1.3rem;
            color: #2d628b;
            background: rgba(255,255,255,0.7);
            display: inline-block;
            padding: 8px 30px;
            border-radius: 60px;
            margin-top: 15px;
            font-weight: 400;
            border: 1px solid #cbe4f5;
        }

        /* Main grid layout */
        .main-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-bottom: 30px;
        }

        /* Card style */
        .card {
            background: white;
            border-radius: 36px;
            padding: 30px 25px;
            box-shadow: 0 15px 30px rgba(19, 66, 105, 0.1);
            border: 1px solid rgba(160, 210, 255, 0.3);
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 25px 40px rgba(0, 87, 151, 0.15);
        }

        .card-title {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 1.9rem;
            font-weight: 600;
            color: #15507b;
            margin-bottom: 25px;
            border-bottom: 3px solid #d4e8fc;
            padding-bottom: 15px;
        }

        .card-title i {
            background: #d4e8fc;
            padding: 12px;
            border-radius: 50%;
            color: #0d6efd;
            font-size: 1.5rem;
        }

        /* Input area styles */
        .file-upload-area {
            border: 3px dashed #b8d9f0;
            border-radius: 30px;
            padding: 40px 20px;
            text-align: center;
            background: #f8fcff;
            cursor: pointer;
            transition: all 0.3s;
            margin-bottom: 20px;
        }

        .file-upload-area:hover {
            border-color: #2a86da;
            background: #eff7ff;
        }

        .file-upload-area i {
            font-size: 4rem;
            color: #2a86da;
            opacity: 0.7;
            margin-bottom: 15px;
        }

        .file-upload-area p {
            font-size: 1.3rem;
            color: #1e5a88;
        }

        .file-upload-area small {
            color: #6c8fb0;
            font-size: 1rem;
        }

        #fileInput {
            display: none;
        }

        .camera-controls {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .video-container {
            width: 100%;
            border-radius: 28px;
            overflow: hidden;
            background: #1a2e40;
            aspect-ratio: 1/1;
            display: flex;
            justify-content: center;
            align-items: center;
            border: 3px solid #aac9e6;
        }

        #video, #canvas {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .button-group {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
        }

        .btn {
            border: none;
            background: linear-gradient(145deg, #e1efff, #cde4fe);
            color: #0b4b7a;
            font-size: 1.2rem;
            font-weight: 600;
            padding: 16px 30px;
            border-radius: 60px;
            cursor: pointer;
            transition: all 0.2s;
            flex: 1 1 auto;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            border: 1px solid rgba(255,255,255,0.6);
            box-shadow: 0 5px 15px rgba(0,50,90,0.1);
        }

        .btn-primary {
            background: linear-gradient(145deg, #1d6fb0, #15558a);
            color: white;
            box-shadow: 0 8px 20px rgba(21, 85, 138, 0.3);
        }

        .btn-primary:hover {
            background: linear-gradient(145deg, #227bc4, #1961a0);
            transform: scale(1.02);
        }

        .btn:active {
            transform: scale(0.98);
        }

        .btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        /* Preview section */
        .preview-container {
            margin: 25px 0;
            background: #f0f6fd;
            border-radius: 28px;
            padding: 25px;
            text-align: center;
        }

        .preview-title {
            font-size: 1.4rem;
            color: #15568a;
            margin-bottom: 15px;
            font-weight: 600;
        }

        #imagePreview {
            max-width: 100%;
            max-height: 300px;
            border-radius: 24px;
            box-shadow: 0 10px 20px rgba(0,30,60,0.2);
            border: 4px solid white;
        }

        .preview-placeholder {
            background: #dcebf9;
            height: 200px;
            border-radius: 24px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #477aa5;
            font-size: 1.3rem;
            gap: 15px;
        }

        /* Results area */
        .results-card {
            background: white;
            border-radius: 36px;
            padding: 30px;
            box-shadow: 0 15px 30px rgba(19, 66, 105, 0.1);
            border: 1px solid rgba(160, 210, 255, 0.3);
        }

        .results-header {
            display: flex;
            align-items: center;
            gap: 15px;
            font-size: 2rem;
            font-weight: 700;
            color: #15507b;
            margin-bottom: 30px;
        }

        .results-header i {
            background: #d4e8fc;
            padding: 15px;
            border-radius: 50%;
        }

        .class-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-bottom: 25px;
            background: #f1f8ff;
            padding: 15px 20px;
            border-radius: 50px;
            border: 1px solid #cde0f0;
        }

        .class-name {
            font-size: 1.6rem;
            font-weight: 600;
            color: #15568a;
        }

        .confidence-bar-container {
            width: 60%;
            height: 30px;
            background: #d4e0ea;
            border-radius: 30px;
            overflow: hidden;
            box-shadow: inset 0 2px 5px rgba(0,0,0,0.1);
        }

        .confidence-bar {
            height: 100%;
            width: 0%;
            background: linear-gradient(90deg, #2a86da, #64b5f6);
            border-radius: 30px;
            transition: width 0.5s ease;
            position: relative;
        }

        .confidence-percent {
            font-size: 1.5rem;
            font-weight: 700;
            color: #0a4c78;
            min-width: 80px;
            text-align: left;
        }

        .diagnosis-tag {
            background: #e9f2fa;
            padding: 15px 25px;
            border-radius: 60px;
            font-size: 1.4rem;
            color: #1b5a8c;
            margin-top: 25px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
            border: 1px solid #add3f2;
        }

        .footer-note {
            text-align: center;
            margin-top: 30px;
            color: #6183a5;
            font-size: 1.1rem;
            background: rgba(255,255,255,0.6);
            padding: 15px;
            border-radius: 60px;
        }

        .loader {
            border: 5px solid #e5f0ff;
            border-top: 5px solid #1d6fb0;
            border-radius: 50%;
            width: 50px;
            height: 50px;
            animation: spin 1s linear infinite;
            margin: 20px auto;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        @media (max-width: 900px) {
            .main-grid { grid-template-columns: 1fr; }
            .header h1 { font-size: 2.2rem; }
        }
    </style>
</head>
<body>
    <div class="medical-card">
        <!-- Header -->
        <div class="header">
            <h1>
                <i class="fas fa-lungs"></i> 
                كاشف الالتهاب الرئوي الذكي
            </h1>
            <div class="subhead">
                <i class="fas fa-microchip"></i> 
                مدعوم بتقنية Teachable Machine
            </div>
        </div>

        <!-- Main content grid -->
        <div class="main-grid">
            <!-- Right side: Input options -->
            <div class="card">
                <div class="card-title">
                    <i class="fas fa-upload"></i>
                    <span>تحميل صورة الأشعة</span>
                </div>
                
                <!-- Upload from file -->
                <div class="file-upload-area" id="fileUploadArea">
                    <i class="fas fa-cloud-upload-alt"></i>
                    <p>انقر أو اسحب صورة الأشعة السينية</p>
                    <small>يدعم PNG, JPG, JPEG</small>
                    <input type="file" id="fileInput" accept="image/*">
                </div>

                <!-- Camera option -->
                <div class="camera-controls">
                    <div class="video-container">
                        <video id="video" autoplay playsinline style="display: none;"></video>
                        <canvas id="canvas" style="display: none;"></canvas>
                        <div class="preview-placeholder" id="cameraPlaceholder">
                            <i class="fas fa-camera"></i>
                            <span>الكاميرا غير مفعلة</span>
                        </div>
                    </div>
                    <div class="button-group">
                        <button class="btn" id="startCameraBtn"><i class="fas fa-camera"></i> تشغيل الكاميرا</button>
                        <button class="btn" id="captureBtn" disabled><i class="fas fa-camera-retro"></i> التقاط صورة</button>
                        <button class="btn" id="stopCameraBtn" disabled><i class="fas fa-stop-circle"></i> إيقاف</button>
                    </div>
                </div>

                <!-- Preview area -->
                <div class="preview-container">
                    <div class="preview-title">
                        <i class="fas fa-eye"></i> معاينة الصورة
                    </div>
                    <div id="previewContent">
                        <div class="preview-placeholder">
                            <i class="fas fa-image"></i>
                            <span>لم يتم اختيار صورة بعد</span>
                        </div>
                    </div>
                </div>

                <!-- Action buttons -->
                <div class="button-group">
                    <button class="btn btn-primary" id="analyzeBtn" disabled>
                        <i class="fas fa-stethoscope"></i> تحليل الصورة
                    </button>
                    <button class="btn" id="resetBtn">
                        <i class="fas fa-redo-alt"></i> إعادة تعيين
                    </button>
                </div>
            </div>

            <!-- Left side: Results -->
            <div class="results-card">
                <div class="results-header">
                    <i class="fas fa-chart-bar"></i>
                    <span>نتائج التحليل</span>
                </div>

                <!-- Dynamic results will be injected here -->
                <div id="resultsContainer">
                    <div class="class-row">
                        <span class="class-name" id="className0">... جاري التحميل</span>
                        <div class="confidence-bar-container">
                            <div class="confidence-bar" id="bar0" style="width:0%"></div>
                        </div>
                        <span class="confidence-percent" id="pct0">0%</span>
                    </div>
                    <div class="class-row">
                        <span class="class-name" id="className1">... جاري التحميل</span>
                        <div class="confidence-bar-container">
                            <div class="confidence-bar" id="bar1" style="width:0%"></div>
                        </div>
                        <span class="confidence-percent" id="pct1">0%</span>
                    </div>
                    <div id="extraClasses" style="display: none;"></div> <!-- for extra classes if any -->
                </div>

                <!-- Diagnosis interpretation -->
                <div class="diagnosis-tag" id="diagnosisMessage">
                    <i class="fas fa-info-circle"></i>
                    <span>انتظر حتى يتم تحميل النموذج...</span>
                </div>
                <div class="footer-note">
                    <i class="fas fa-shield-alt"></i> هذه أداة مساعدة وليست تشخيصًا نهائيًا. استشر طبيبك دائمًا.
                </div>
            </div>
        </div>
    </div>

    <!-- Load TensorFlow and TM libraries -->
    <script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@latest/dist/tf.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/@teachablemachine/image@latest/dist/teachablemachine-image.min.js"></script>

    <script>
        (function() {
            // Configuration
            const modelURL = 'https://teachablemachine.withgoogle.com/models/vzu4MxAHn/';
            // TM typically uses model.json and metadata.json
            // We'll let tmImage.load handle the full URL
            let model, maxPredictions;
            let isModelLoaded = false;
            
            // DOM elements
            const fileInput = document.getElementById('fileInput');
            const fileUploadArea = document.getElementById('fileUploadArea');
            const video = document.getElementById('video');
            const canvas = document.getElementById('canvas');
            const startCameraBtn = document.getElementById('startCameraBtn');
            const captureBtn = document.getElementById('captureBtn');
            const stopCameraBtn = document.getElementById('stopCameraBtn');
            const analyzeBtn = document.getElementById('analyzeBtn');
            const resetBtn = document.getElementById('resetBtn');
            const previewContent = document.getElementById('previewContent');
            const cameraPlaceholder = document.getElementById('cameraPlaceholder');
            const className0 = document.getElementById('className0');
            const className1 = document.getElementById('className1');
            const bar0 = document.getElementById('bar0');
            const bar1 = document.getElementById('bar1');
            const pct0 = document.getElementById('pct0');
            const pct1 = document.getElementById('pct1');
            const diagnosisMessage = document.getElementById('diagnosisMessage').querySelector('span');
            const extraClassesDiv = document.getElementById('extraClasses');

            // State
            let currentImage = null; // HTMLImageElement or null
            let stream = null;
            let isCameraActive = false;

            // Load the model immediately
            async function loadModel() {
                try {
                    diagnosisMessage.innerText = 'جاري تحميل نموذج الذكاء الاصطناعي...';
                    // Use tmImage.load which expects the URL to the model.json (without metadata.json)
                    // For TM, modelURL should point to the folder containing model.json and metadata.json
                    model = await tmImage.load(modelURL + 'model.json', modelURL + 'metadata.json');
                    maxPredictions = model.getTotalClasses();
                    
                    // Update class names dynamically from metadata
                    const metadata = await fetch(modelURL + 'metadata.json').then(r => r.json());
                    const classNames = metadata.labels; // array of class names
                    
                    // Display class names
                    if (classNames.length >= 2) {
                        className0.innerText = classNames[0];
                        className1.innerText = classNames[1];
                    } else {
                        // Fallback
                        className0.innerText = 'الفئة الأولى';
                        className1.innerText = 'الفئة الثانية';
                    }

                    // If there are more than 2 classes, create rows for them
                    for (let i = 2; i < classNames.length; i++) {
                        const row = document.createElement('div');
                        row.className = 'class-row';
                        row.id = `classRow${i}`;
                        row.innerHTML = `
                            <span class="class-name" id="className${i}">${classNames[i]}</span>
                            <div class="confidence-bar-container">
                                <div class="confidence-bar" id="bar${i}" style="width:0%"></div>
                            </div>
                            <span class="confidence-percent" id="pct${i}">0%</span>
                        `;
                        document.getElementById('resultsContainer').appendChild(row);
                    }

                    isModelLoaded = true;
                    diagnosisMessage.innerText = 'النموذج جاهز. حمّل صورة للتحليل.';
                } catch (error) {
                    console.error('Model loading error:', error);
                    diagnosisMessage.innerText = 'فشل تحميل النموذج. تأكد من الاتصال وحاول مجددًا.';
                }
            }

            // Predict from image element
            async function predict(imageElement) {
                if (!isModelLoaded || !model) {
                    alert('النموذج لا يزال قيد التحميل، انتظر قليلاً.');
                    return;
                }

                diagnosisMessage.innerText = 'جاري التحليل...';
                // Disable analyze button during prediction
                analyzeBtn.disabled = true;

                try {
                    const prediction = await model.predict(imageElement);
                    
                    // Update bars and percentages
                    for (let i = 0; i < prediction.length; i++) {
                        const bar = document.getElementById(`bar${i}`);
                        const pct = document.getElementById(`pct${i}`);
                        if (bar && pct) {
                            const confidence = (prediction[i].probability * 100).toFixed(2);
                            bar.style.width = confidence + '%';
                            pct.innerText = confidence + '%';
                        }
                    }

                    // Find the class with highest confidence
                    let maxIdx = 0;
                    for (let i = 1; i < prediction.length; i++) {
                        if (prediction[i].probability > prediction[maxIdx].probability) {
                            maxIdx = i;
                        }
                    }

                    // Get class names from displayed text
                    const topClass = document.getElementById(`className${maxIdx}`)?.innerText || 'غير معروف';
                    const topConf = (prediction[maxIdx].probability * 100).toFixed(1);

                    // Customize message based on class name (you can adapt)
                    if (topClass.includes('Pneumonia') || topClass.includes('التهاب')) {
                        diagnosisMessage.innerText = `🔴 التشخيص المحتمل: التهاب رئوي (نسبة الثقة ${topConf}%)`;
                    } else if (topClass.includes('Normal') || topClass.includes('طبيعي')) {
                        diagnosisMessage.innerText = `🟢 التشخيص المحتمل: طبيعي (نسبة الثقة ${topConf}%)`;
                    } else {
                        diagnosisMessage.innerText = `🔵 النتيجة: ${topClass} (${topConf}%)`;
                    }

                } catch (error) {
                    console.error('Prediction error:', error);
                    diagnosisMessage.innerText = 'حدث خطأ أثناء التحليل. حاول مرة أخرى.';
                } finally {
                    analyzeBtn.disabled = false;
                }
            }

            // Handle file selection
            fileUploadArea.addEventListener('click', () => fileInput.click());
            fileInput.addEventListener('change', (e) => {
                const file = e.target.files[0];
                if (file) {
                    const reader = new FileReader();
                    reader.onload = (event) => {
                        const img = new Image();
                        img.onload = () => {
                            // Display preview
                            previewContent.innerHTML = `<img src="${event.target.result}" id="imagePreview" style="max-width:100%; max-height:300px; border-radius:24px;">`;
                            currentImage = img; // store the image element
                            analyzeBtn.disabled = false;
                        };
                        img.src = event.target.result;
                    };
                    reader.readAsDataURL(file);
                }
            });

            // Camera functions
            startCameraBtn.addEventListener('click', async () => {
                try {
                    stream = await navigator.mediaDevices.getUserMedia({ video: true });
                    video.srcObject = stream;
                    video.style.display = 'block';
                    cameraPlaceholder.style.display = 'none';
                    await video.play();
                    isCameraActive = true;
                    captureBtn.disabled = false;
                    stopCameraBtn.disabled = false;
                    startCameraBtn.disabled = true;
                } catch (error) {
                    alert('تعذر الوصول إلى الكاميرا. تأكد من الإذن.');
                }
            });

            captureBtn.addEventListener('click', () => {
                if (!isCameraActive) return;
                
                // Set canvas dimensions to video dimensions
                canvas.width = video.videoWidth;
                canvas.height = video.videoHeight;
                const context = canvas.getContext('2d');
                context.drawImage(video, 0, 0, canvas.width, canvas.height);
                
                // Convert to image
                const img = new Image();
                img.onload = () => {
                    // Display preview
                    previewContent.innerHTML = `<img src="${img.src}" id="imagePreview" style="max-width:100%; max-height:300px; border-radius:24px;">`;
                    currentImage = img;
                    analyzeBtn.disabled = false;
                };
                img.src = canvas.toDataURL('image/png');
            });

            stopCameraBtn.addEventListener('click', () => {
                if (stream) {
                    stream.getTracks().forEach(track => track.stop());
                    stream = null;
                }
                video.style.display = 'none';
                cameraPlaceholder.style.display = 'flex';
                isCameraActive = false;
                captureBtn.disabled = true;
                stopCameraBtn.disabled = true;
                startCameraBtn.disabled = false;
            });

            // Analyze button click
            analyzeBtn.addEventListener('click', () => {
                if (currentImage) {
                    predict(currentImage);
                } else {
                    alert('يرجى اختيار صورة أولاً.');
                }
            });

            // Reset button
            resetBtn.addEventListener('click', () => {
                // Clear file input
                fileInput.value = '';
                // Reset preview
                previewContent.innerHTML = `<div class="preview-placeholder"><i class="fas fa-image"></i><span>لم يتم اختيار صورة بعد</span></div>`;
                currentImage = null;
                analyzeBtn.disabled = true;
                
                // Reset bars
                for (let i = 0; i < maxPredictions || 2; i++) {
                    const bar = document.getElementById(`bar${i}`);
                    const pct = document.getElementById(`pct${i}`);
                    if (bar) bar.style.width = '0%';
                    if (pct) pct.innerText = '0%';
                }
                diagnosisMessage.innerText = 'النموذج جاهز. حمّل صورة للتحليل.';
            });

            // Initialize by loading model
            loadModel();
        })();
    </script>
</body>
</html>
