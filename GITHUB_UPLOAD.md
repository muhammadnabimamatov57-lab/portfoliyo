# GitHub'ga Yuklash Ko'rsatmasi

## 1-qadam: Git'ni o'rnatish

Agar Git o'rnatilmagan bo'lsa:
- [Git'ni yuklab oling](https://git-scm.com/downloads)
- O'rnatishdan keyin terminalni qayta ishga tushiring

## 2-qadam: GitHub'da yangi repository yaratish

1. [GitHub.com](https://github.com) ga kiring
2. O'ng yuqori burchakdagi **"+"** tugmasini bosing
3. **"New repository"** ni tanlang
4. Repository nomini kiriting (masalan: `portfoliyo`)
5. **"Public"** yoki **"Private"** ni tanlang
6. **"Initialize this repository with a README"** ni **BELGILAMANG** (chunki bizda allaqachon fayllar bor)
7. **"Create repository"** tugmasini bosing

## 3-qadam: Terminal orqali yuklash

### Windows PowerShell yoki Command Prompt'da:

```bash
# 1. Loyiha papkasiga kiring
cd C:\Users\Lenovo\Desktop\portfoliyo

# 2. Git repository'ni boshlang
git init

# 3. Barcha fayllarni qo'shing
git add .

# 4. Birinchi commit qiling
git commit -m "Initial commit: Portfolio website"

# 5. GitHub repository'ni remote qiling
# (YOUR_USERNAME va YOUR_REPO_NAME ni o'zgartiring)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# 6. Asosiy branch nomini 'main' qiling
git branch -M main

# 7. GitHub'ga yuklang
git push -u origin main
```

### Masalan:
Agar GitHub username'ingiz `muhammadnabi` va repository nomi `portfoliyo` bo'lsa:

```bash
git remote add origin https://github.com/muhammadnabi/portfoliyo.git
```

## 4-qadam: GitHub Desktop orqali (Oson usul)

Agar terminal ishlatishni xohlamasangiz:

1. [GitHub Desktop'ni yuklab oling](https://desktop.github.com/)
2. O'rnating va GitHub akkauntingizga kiring
3. **"File" → "Add Local Repository"** ni tanlang
4. `C:\Users\Lenovo\Desktop\portfoliyo` papkasini tanlang
5. **"Publish repository"** tugmasini bosing
6. Repository nomini kiriting va **"Publish"** ni bosing

## 5-qadam: Keyingi o'zgarishlarni yuklash

Har safar kod o'zgarganda:

```bash
# 1. O'zgarishlarni ko'ring
git status

# 2. O'zgarishlarni qo'shing
git add .

# 3. Commit qiling
git commit -m "O'zgarishlar tavsifi"

# 4. GitHub'ga yuklang
git push
```

## Foydali Git buyruqlari

```bash
# Repository holatini ko'rish
git status

# O'zgarishlar tarixini ko'rish
git log

# Remote repository'ni ko'rish
git remote -v

# Oxirgi commit'ni bekor qilish (faqat lokal)
git reset --soft HEAD~1
```

## Muammo hal qilish

### Agar "remote origin already exists" xatosi bo'lsa:
```bash
git remote remove origin
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
```

### Agar "authentication failed" xatosi bo'lsa:
- GitHub'da Personal Access Token yarating
- Token'ni parol o'rniga ishlating

### Token yaratish:
1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. "Generate new token" ni bosing
3. "repo" ni belgilang
4. Token'ni nusxalab oling va saqlang

## GitHub Pages'da ko'rsatish (Ixtiyoriy)

Loyihani bepul hosting qilish:

1. GitHub repository'ga kiring
2. **Settings** → **Pages** ga o'ting
3. Source'da **"main"** branch'ni tanlang
4. **"Save"** ni bosing
5. Bir necha daqiqadan keyin saytingiz `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME` manzilida ochiladi

---

**Eslatma:** Birinchi marta yuklashda GitHub username va parol so'ralishi mumkin.

