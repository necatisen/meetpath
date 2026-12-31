---
title: MeetPath – Email confirmed
---

<div id="confirmed" markdown="1">

## ✅ Your email is confirmed

Go back to the MeetPath app and sign in with your email and password.

---

## ✅ E-postanız onaylandı

MeetPath uygulamasına dönün ve e-posta adresiniz ile şifrenizle giriş yapın.

---

## ✅ Deine E-Mail ist bestätigt

Kehre zur MeetPath-App zurück und melde dich mit E-Mail und Passwort an.

---

## ✅ Votre e-mail est confirmé

Revenez dans l'application MeetPath et connectez-vous avec votre e-mail et votre mot de passe.

---

## ✅ Tu correo está confirmado

Vuelve a la app MeetPath e inicia sesión con tu correo y contraseña.

---

## ✅ Почта подтверждена

Вернитесь в приложение MeetPath и войдите, используя почту и пароль.

---

<div dir="rtl" markdown="1">

## ✅ تم تأكيد بريدك الإلكتروني

عد إلى تطبيق MeetPath وسجّل الدخول ببريدك الإلكتروني وكلمة المرور.

</div>

</div>

<div id="link-error" style="display:none" markdown="1">

## ⚠️ This link is invalid or has expired

If you already confirmed your email, just sign in in the app. Otherwise ask for a new email on the app’s sign-in screen ("Resend confirmation email").

---

## ⚠️ Bu bağlantı geçersiz veya süresi dolmuş

E-postanı zaten onayladıysan uygulamada giriş yapman yeterli. Onaylamadıysan uygulamanın giriş ekranından yeni bir onay e-postası iste ("Onay e-postasını tekrar gönder").

---

## ⚠️ Dieser Link ist ungültig oder abgelaufen

Wenn du deine E-Mail schon bestätigt hast, melde dich einfach in der App an. Sonst fordere auf dem Anmeldebildschirm der App eine neue Bestätigungs-E-Mail an.

---

## ⚠️ Ce lien est invalide ou a expiré

Si vous avez déjà confirmé votre e-mail, connectez-vous simplement dans l'application. Sinon, demandez un nouvel e-mail depuis l'écran de connexion de l'application.

---

## ⚠️ Este enlace no es válido o ha caducado

Si ya confirmaste tu correo, inicia sesión en la app. Si no, pide un nuevo correo de confirmación en la pantalla de inicio de sesión de la app.

---

## ⚠️ Ссылка недействительна или устарела

Если вы уже подтвердили почту, просто войдите в приложении. Иначе запросите новое письмо на экране входа в приложении.

---

<div dir="rtl" markdown="1">

## ⚠️ هذا الرابط غير صالح أو منتهي الصلاحية

إذا كنت قد أكدت بريدك بالفعل فسجّل الدخول في التطبيق. وإلا فاطلب رسالة تأكيد جديدة من شاشة تسجيل الدخول في التطبيق.

</div>

</div>

<div id="open-app" style="display:none;text-align:center;margin:1.5em 0">
<a id="open-app-btn" class="btn" href="#" style="font-size:1.1em">Open MeetPath</a>
</div>
<script>
(function () {
  var q = new URLSearchParams(location.search), h = new URLSearchParams(location.hash.slice(1));
  var get = function (k) { return q.get(k) || h.get(k); };
  if (get('error_description') || get('error')) {
    document.getElementById('confirmed').style.display = 'none';
    document.getElementById('link-error').style.display = 'block';
    return;
  }
  var code = get('code');
  if (!code || !/android/i.test(navigator.userAgent)) return;
  var labels = {"en":"Open MeetPath","tr":"MeetPath'i aç","de":"MeetPath öffnen","fr":"Ouvrir MeetPath","es":"Abrir MeetPath","ru":"Открыть MeetPath","ar":"افتح MeetPath"};
  var lang = (navigator.language || 'en').slice(0, 2);
  var url = 'intent://auth/callback?from=email&code=' + encodeURIComponent(code) +
    '#Intent;scheme=meetpath;package=com.necatisen.birthchat;end';
  var btn = document.getElementById('open-app-btn');
  btn.textContent = labels[lang] || labels.en;
  btn.href = url;
  document.getElementById('open-app').style.display = 'block';
  location.href = url;
})();
</script>

---

SupportMeetPath@gmail.com
