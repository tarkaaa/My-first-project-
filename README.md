<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>منشئ المواقع بالذكاء الاصطناعي</title>
    <style>
        * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
        body { margin: 0; background: #121212; color: #fff; display: flex; flex-direction: column; height: 100vh; }
        header { background: #1e1e1e; padding: 12px 15px; display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid #333; }
        header h1 { font-size: 16px; margin: 0; color: #d97757; }
        input[type="password"], textarea { background: #2a2a2a; border: 1px solid #444; color: #fff; padding: 8px; border-radius: 6px; outline: none; }
        .main-container { display: flex; flex: 1; flex-direction: column; overflow: hidden; }
        .preview-area { flex: 1; background: #fff; position: relative; }
        iframe { width: 100%; height: 100%; border: none; }
        .chat-area { background: #1e1e1e; padding: 10px; border-top: 1px solid #333; display: flex; gap: 8px; }
        textarea { flex: 1; resize: none; height: 50px; font-size: 14px; }
        button { background: #d97757; color: #fff; border: none; padding: 0 18px; border-radius: 6px; font-weight: bold; cursor: pointer; }
        button:disabled { background: #555; }
    </style>
</head>
<body>

<header>
    <h1>صانع المواقع AI</h1>
    <input type="password" id="apiKey" placeholder="ضع مفتاح Gemini API هنا">
</header>

<div class="main-container">
    <div class="preview-area">
        <iframe id="previewFrame" srcdoc="<div style='font-family:sans-serif;text-align:center;padding:50px;color:#666;'><h2>منطقة المعاينة الحية</h2><p>اكتب وصف الموقع في الأسفل واضغط إرسال لرؤية النتيجة هنا</p></div>"></iframe>
    </div>
    <div class="chat-area">
        <textarea id="promptInput" placeholder="مثال: اصنع لي صفحة هبوط لمقهى بألوان دافئة..."></textarea>
        <button id="sendBtn" onclick="generateSite()">إرسال</button>
    </div>
</div>

<script>
    async function generateSite() {
        const apiKey = document.getElementById('apiKey').value.trim();
        const prompt = document.getElementById('promptInput').value.trim();
        const btn = document.getElementById('sendBtn');
        const iframe = document.getElementById('previewFrame');

        if (!apiKey) return alert('الرجاء إدخال مفتاح Gemini API في الأعلى أولاً!');
        if (!prompt) return alert('الرجاء كتابة وصف للموقع الذي تريده!');

        btn.disabled = true;
        btn.innerText = 'جاري البناء...';

        const systemInstruction = "أنت مبرمج مواقع محترف. اكتب كود HTML كامل يتضمن CSS و JavaScript داخله في ملف واحد فقط بناءً على طلب المستخدم. لا تكتب أي شرح أو مقدمات أو علامات ماركداون مثل ```html، أعد الكود الصافي فقط يبدأ بـ <!DOCTYPE html>.";

        try {
            const response = await fetch(`https://googleapis.com{apiKey}`, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({
                    contents: [{ parts: [{ text: systemInstruction + "\n\nطلب المستخدم: " + prompt }] }]
                })
            });

            const data = await response.json();
            if (data.error) throw new Error(data.error.message);

            const candidate = data.candidates.at(0);
            const part = candidate.content.parts.at(0);
            let code = part.text;
            
            code = code.replace(/```html/g, '').replace(/```/g, '').trim();
            iframe.srcdoc = code;
        } catch (error) {
            alert('حدث خطأ: ' + error.message);
        } finally {
            btn.disabled = false;
            btn.innerText = 'إرسال';
        }
    }
</script>

</body>
</html>
