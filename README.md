<!doctype html>
<html lang="ar" dir="rtl">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width,initial-scale=1" />
    <title>حلّك الذكي لمشكلتك – جرّبه اليوم</title>
    <script src="https://cdn.tailwindcss.com"></script>
  </head>
  <body class="bg-gray-50 text-gray-900">
    <header class="max-w-5xl mx-auto p-6 flex items-center justify-between">
      <a class="text-xl font-bold">اسم البراند</a>
      <nav class="hidden md:flex gap-6">
        <a href="#features" class="hover:text-indigo-600">المميّزات</a>
        <a href="#pricing" class="hover:text-indigo-600">الأسعار</a>
        <a href="#contact" class="hover:text-indigo-600">تواصل</a>
      </nav>
      <a href="#cta" class="px-4 py-2 rounded-2xl shadow bg-indigo-600 text-white">ابدأ الآن</a>
    </header>

    <section class="max-w-5xl mx-auto px-6 py-16 grid md:grid-cols-2 gap-10 items-center">
      <div>
        <h1 class="text-3xl md:text-5xl font-extrabold leading-tight">
          حلّ عملي لـ <span class="text-indigo-600">مشكلتك</span> في دقائق
        </h1>
        <p class="mt-4 text-lg text-gray-700">
          قدّم قيمة حقيقية: وفّر وقت، نقص مصاريف، ولا حسّن الجودة. نص قصير واضح يشرح الفايدة.
        </p>
        <div id="cta" class="mt-6 flex gap-3">
          <a href="#pricing" class="px-5 py-3 rounded-2xl bg-indigo-600 text-white shadow">جرّب مجانًا</a>
          <a href="#features" class="px-5 py-3 rounded-2xl border border-gray-300">شوف التفاصيل</a>
        </div>
        <p class="mt-3 text-xs text-gray-500">لا تحتاج بطاقة بنكية للخطة المجانية</p>
      </div>
      <div class="bg-white rounded-2xl shadow p-6">
        <img alt="لقطة أداة/منتج" src="https://via.placeholder.com/960x540" class="rounded-xl w-full" />
      </div>
    </section>

    <section id="features" class="bg-white">
      <div class="max-w-5xl mx-auto px-6 py-16 grid md:grid-cols-3 gap-8">
        <div class="p-6 rounded-2xl border">
          <h3 class="font-semibold text-lg">سريع</h3>
          <p class="text-gray-600 mt-2">ينجز المهمة في أقل وقت ممكن.</p>
        </div>
        <div class="p-6 rounded-2xl border">
          <h3 class="font-semibold text-lg">سهل</h3>
          <p class="text-gray-600 mt-2">واجهة بسيطة وتفسير واضح.</p>
        </div>
        <div class="p-6 rounded-2xl border">
          <h3 class="font-semibold text-lg">مضمون</h3>
          <p class="text-gray-600 mt-2">سياسة استرجاع/تجربة مجانية.</p>
        </div>
      </div>
    </section>

    <section id="pricing" class="max-w-5xl mx-auto px-6 py-16">
      <h2 class="text-2xl font-bold">خطط الأسعار</h2>
      <div class="grid md:grid-cols-3 gap-6 mt-6">
        <div class="p-6 rounded-2xl border bg-white">
          <h3 class="font-semibold">مجاني</h3>
          <p class="text-3xl font-extrabold mt-2">0 د</p>
          <ul class="mt-4 text-sm text-gray-700 list-disc pr-5">
            <li>ميزات أساسية</li><li>عدد محدود من الاستخدامات</li>
          </ul>
          <a href="#" class="mt-6 inline-block px-4 py-2 rounded-2xl bg-gray-200">ابدأ</a>
        </div>
        <div class="p-6 rounded-2xl border bg-indigo-50">
          <h3 class="font-semibold">احترافي</h3>
          <p class="text-3xl font-extrabold mt-2">29 د/ش</p>
          <ul class="mt-4 text-sm text-gray-700 list-disc pr-5">
            <li>كلّ الميزات</li><li>دعم سريع</li>
          </ul>
          <a href="#" class="mt-6 inline-block px-4 py-2 rounded-2xl bg-indigo-600 text-white">اشترك</a>
        </div>
        <div class="p-6 rounded-2xl border bg-white">
          <h3 class="font-semibold">مؤسّسات</h3>
          <p class="text-3xl font-extrabold mt-2">تواصل</p>
          <ul class="mt-4 text-sm text-gray-700 list-disc pr-5">
            <li>حسابات فرق</li><li>خصائص إضافية</li>
          </ul>
          <a href="#contact" class="mt-6 inline-block px-4 py-2 rounded-2xl bg-gray-200">اطلب عرض</a>
        </div>
      </div>
    </section>

    <section class="max-w-5xl mx-auto px-6 py-10 text-sm text-gray-600">
      <h4 class="font-semibold">إفصاح وشفافية</h4>
      <p class="mt-2">
        قد يحتوي هذا الموقع على روابط إحالة/إعلانات. ممكن نتحصّل على عمولة دون أي تكلفة إضافية عليك.
        نحن ملتزمون بتقديم مراجعات صادقة ومحتوى يضيف قيمة فعلية.
      </p>
    </section>

    <footer id="contact" class="bg-gray-100">
      <div class="max-w-5xl mx-auto px-6 py-10 grid md:grid-cols-2 gap-6">
        <form class="bg-white p-6 rounded-2xl shadow">
          <h3 class="font-semibold mb-4">تواصل معنا</h3>
          <input class="w-full border rounded-xl p-3 mb-3" placeholder="اسمك" />
          <input class="w-full border rounded-xl p-3 mb-3" placeholder="بريدك" />
          <textarea class="w-full border rounded-xl p-3 mb-3" rows="4" placeholder="رسالتك"></textarea>
          <button class="px-4 py-2 rounded-2xl bg-indigo-600 text-white">إرسال</button>
        </form>
        <div class="text-sm text-gray-600">
          <p>© <span id="y"></span> اسم البراند. كل الحقوق محفوظة.</p>
        </div>
      </div>
      <script>document.getElementById('y').textContent = new Date().getFullYear()</script>
    </footer>
  </body>
</html>
