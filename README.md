# Futurebot-project
<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FutureBot | تقييم المشروع</title>

<style>
body{
    margin:0;
    font-family: 'Cairo', sans-serif;
    background: linear-gradient(135deg,#081c3a,#0f2e5a,#1b5fa7);
    color:white;
    display:flex;
    justify-content:center;
    align-items:center;
    min-height:100vh;
}

.container{
    width:90%;
    max-width:750px;
    background: rgba(255,255,255,0.05);
    padding:40px;
    border-radius:25px;
    box-shadow:0 0 50px rgba(0,150,255,0.4);
    text-align:center;
}

.robot{
    font-size:65px;
    margin-bottom:10px;
}

h1{
    color:#4fc3f7;
    margin-bottom:5px;
}

p{
    color:#cfd8dc;
}

input, textarea, select{
    width:90%;
    padding:14px;
    margin:12px 0;
    border-radius:12px;
    border:none;
    font-size:15px;
    outline:none;
}

textarea{
    resize:none;
}

button{
    padding:14px 30px;
    background:#4fc3f7;
    border:none;
    border-radius:30px;
    font-size:16px;
    cursor:pointer;
    transition:0.3s;
}

button:hover{
    background:#29b6f6;
    transform:scale(1.05);
}

.message{
    margin-top:20px;
    color:#90caf9;
    font-size:16px;
}
</style>
</head>

<body>

<div class="container">

<div class="robot">🤖</div>
<h1>FutureBot</h1>
<p>مرحبًا بكِ في تجربة وظائف المستقبل 💙<br>
نقدّر وقتكِ، ورأيكِ يساهم في تطوير مشاريع تقنية أكثر احترافية.</p>

<form onsubmit="submitForm(event)">

<input type="text" placeholder="اكتبي اسمكِ الكامل" required>

<select required>
<option value="">كيف تقيّمين وضوح الشرح؟</option>
<option>ممتاز جدًا</option>
<option>جيد جدًا</option>
<option>جيد</option>
<option>يحتاج إلى تطوير</option>
</select>

<select required>
<option value="">هل ساعدكِ المشروع في فهم وظائف المستقبل؟</option>
<option>نعم بشكل كبير</option>
<option>إلى حد ما</option>
<option>قليلًا</option>
<option>لم يساعدني</option>
</select>

<textarea rows="3" placeholder="ما الأخطاء أو النقاط التي لم تعجبكِ في المشروع؟"></textarea>

<textarea rows="3" placeholder="اكتبي رسالة أو نصيحة لفريق المشروع"></textarea>

<button type="submit">إرسال التقييم 🚀</button>

</form>

<div class="message" id="responseMessage"></div>

</div>

<script>
function submitForm(event){
    event.preventDefault();
    document.getElementById("responseMessage").innerHTML =
    "✨ تم استلام تقييمكِ بنجاح ✨<br>شكرًا لمساهمتكِ في صناعة مستقبل رقمي أفضل 💙";
}
</script>

</body>
</html>
