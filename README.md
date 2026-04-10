# MyCourses
<!DOCTYPE html>
<html dir="rtl" lang="ar">
<head>
<meta charset="UTF-8"> <!-- تحديد ترميز الصفحة -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0"> <!-- لجعل الصفحة متجاوبة مع الأجهزة المختلفة -->
    <title>تواصل معنا</title> <!-- عنوان الصفحة في المتصفح -->

    <!-- استدعاء خط "Cairo","Rakkas" من Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Cairo&display=swap" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css?family=Rakkas&display=swap" rel="stylesheet">

    <style>   

        body {
            font-family: 'Cairo', sans-serif; /* استخدام خط "Cairo" */
            background-color: #f4f1ea; /* لون خلفية الصفحة */
            margin: 0;
            padding: 0;
            text-align: center; /* توسيط المحتوى */
            text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.1); /* إضافة ظل خفيف للنص */
            color: #333; /* لون النص العام */ 
        }
        /* تنسيق شريط التنقل الرئيسي */
nav {
    display: flex; /* استخدام Flexbox لترتيب العناصر بشكل أفقي */
    width: 88%; /* عرض 88% لواجهة الصفحة */
    justify-content: space-between; /* توزيع المسافة بين الشعار وعناصر التنقل */
    align-items: center; /* محاذاة العناصر عموديًا في المنتصف */
    margin: 0 auto; /* توسيط عنصر التنقل أفقيًا */
    padding: 0 5rem; /* هوامش داخلية أفقية */
    background-color: #fff; /* لون خلفية أبيض */
    height:125px;/* ارتفاع الواجهة*/
}
h1{
    font-size:50px;}

/* تنسيق حاوية الشعار داخل عنصر التنقل */
nav .logo {
    display: flex; /* استخدام Flex لترتيب محتويات الشعار */
    font-size: 2rem; /* حجم خط كبير لجعل الشعار بارزًا */
    align-items: center; /* محاذاة النص عموديًا */
}
           
/* تنسيق نص الشعار */
nav .logo h1 {
    font-family: 'Rakkas'; /* خط مخصص لتمييز الشعار */
}

/* تنسيق حاوية عناصر التنقل */
nav .nav-items {
    display: flex; /* عرض العناصر بشكل أفقي */
    list-style-type: none; /* إزالة النقط من قائمة العناصر */
    
}

/* تنسيق كل عنصر فردي داخل قائمة التنقل */
nav .nav-items .nav-item {
    padding: 8px 8px; /* مسافة أفقية بين كل عنصر وآخر */
}

/* تنسيق الروابط داخل عناصر التنقل */
nav .nav-link {
    text-decoration: none; /* إزالة الخط السفلي من الرابط */
    color: #86775f; /* لون أساسي للرابط */
    font-size: 16px; /* حجم خط قياسي */
}
nav .nav-link2 {
    text-decoration: none; /* إزالة الخط السفلي من الرابط */
     color: #fff; /* لون أساسي للرابط */
    font-size: 16px; /* حجم خط قياسي */
}

/* تأثير التمرير (hover) على روابط التنقل */
nav .nav-link:hover {
    color: #4f4638; /* تغيير اللون عند التمرير لزيادة التفاعل */
}
       
 button{
                background-color: #685c4a;
                height:40px;
                width:150px;
                color:#fff;
                border-radius:10px;
                border:none;
                box-shadow:none;
                transition: background-color 0.3s ease, color 0.3s ease;
            }
            button:hover{
               opacity:0.8;
            }
           .div1 {
            max-width: 700px; /* أقصى عرض للمربع */
            margin: 50px auto 30px auto; /* توسيطه في الصفحة */
            background-color: #fff; /* خلفية بيضاء للصندوق */
            padding: 30px;
            border-bottom: 15px solid transparent; /* حافة سفلية شفافة (ربما للتزيين) */
            box-shadow: 0 4px 10px rgba(0,0,0,0.1); /* ظل للصندوق */
            text-align: center; /* توسيط النص داخل الصندوق */
            height:600px;
                 }
                 .contact{
                    max-width: 480;
                    margin:0 auto;

                 }
                 .group{
                    margin-bottom: 15px;

                 }
                 label {
                    display:block;
                    margin-bottom: 5px;
                 }
                 input, textarea{
                    
                    padding: 8px;
                 }
            
        

        
        
        </style> 
        </head>
        <body>
  <nav>
        <div class="logo">
            <h1>متحف الحضارات</h1>
        </div>
        <ul class="nav-items">
        <li class="nav-item">
            <a href="https://98seif.github.io/-/" class="nav-link">الصفحة الرئيسية</a>
        </li>
            <li class="nav-item">
            <a href="https://fatima-labana.github.io/fatima1/contact-us.html" class="nav-link">تواصل معنا</a>
        </li>
            <li class="nav-item">
            <a href="file:///home/omar/Downloads/login.html" class="nav-link">تسجيل الدخول</a>
        </li>
            <li class="nav-item"><button>
            <a href="https://moadeluss.github.io/tiikket/" class="nav-link2">اشتر التذاكر الآن</a>
            </button></li>
            
            </ul>
    </nav>

    
            <div class="div1">
                <div class="contact">
                 <h2>تواصل معنا</h2>
                    <form action="/submit-form" method="post">
                        <div class="group">
                            <label for="الاسم">الاسم:</label>
                            <input type="text" id="name" name="الاسم" placeholder="اسمك">
                        </div>
                        <div class="group">
                            <label for="الرقم">الرقم:</label>
                            <input type="tel" id="name" name="الرقم" placeholder="رقمك" style="direction: rtl; text-align: right;">
                        </div>

                        <div class="group">
                            <label for="البريد الالكتروني">البريد الالكتروني:</label>
                            <input type="email" id="name" name="البريد الالكتروني" placeholder="بريدك الالكتروني">
                        </div>
                        <div class="group">
                            <label for="الموضوع">الموضوع:</label>
                            <input type="text" id="name" name="الموضوع" placeholder="موضوعك">
                        <div class="group">
                            <label for="الرسالة">الرسالة:</label>
                            <textarea id="message" name="الرسالة" rows="5" placeholder="اكتب رسالتك هنا"></textarea>
                        </div>
                       
                    </form>
                
                </div>
            </div>
        </body>
</html>
