# 🚀 Portfolio & Blog — Astro.js + AWS S3

Modern, hızlı ve deploy edilmeye hazır portfolio + blog sitesi.  
**Astro.js** ile oluşturulmuş, **GitHub Actions** ile **AWS S3**'e otomatik deploy edilir.

---

## 📋 İçindekiler

- [Özellikler](#özellikler)
- [Yerel Geliştirme](#yerel-geliştirme)
- [Kişiselleştirme](#kişiselleştirme)
- [AWS Kurulumu](#aws-kurulumu)
- [GitHub Secrets](#github-secrets)
- [Blog Yazısı Ekleme](#blog-yazısı-ekleme)
- [Özel Domain](#özel-domain)

---

## ✨ Özellikler

- ⚡ **Astro.js 4** — ultra-fast static site generation
- 🎨 **Tailwind CSS** — dark terminal teması, custom design tokens
- 📝 **MDX Blog** — markdown + component desteği, syntax highlighting
- 🔍 **SEO** — sitemap, robots.txt, Open Graph, canonical URLs
- 🚀 **GitHub Actions** — otomatik build & deploy pipeline
- 📦 **AWS S3 + CloudFront** — global CDN ile ultra-hızlı servis
- 💾 **Cache stratejisi** — HTML no-cache, assets immutable
- 📱 **Responsive** — mobile-first tasarım
- ♿ **Accessible** — semantic HTML, ARIA labels

---

## 🖥️ Yerel Geliştirme

### Gereksinimler

- Node.js >= 18
- npm >= 9

### Kurulum

```bash
# Repoyu klonlayın
git clone https://github.com/yourusername/portfolio.git
cd portfolio

# Bağımlılıkları yükleyin
npm install

# Geliştirme sunucusunu başlatın
npm run dev
# → http://localhost:4321

# Production build test
npm run build
npm run preview
```

---

## ✏️ Kişiselleştirme

### 1. Kişisel bilgilerinizi güncelleyin

**`src/components/Hero.astro`**
```astro
<!-- İsminizi değiştirin -->
<span class="text-gradient-cyan">Your Name</span>
```

**`src/components/About.astro`**
- Biyografinizi yazın
- Email, LinkedIn, GitHub URL'lerini güncelleyin
- "Şu an üzerinde çalıştıklarım" listesini düzenleyin

**`src/components/Projects.astro`**
- `projects` dizisini kendi projelerinizle doldurun

**`astro.config.mjs`**
```js
site: 'https://yourdomain.com'  // Gerçek URL'inizi yazın
```

**`src/layouts/Layout.astro`**
```astro
title = 'Your Name — DevOps & Data Engineer'  // Başlığı güncelleyin
```

### 2. Contact formu

[Formspree.io](https://formspree.io) üzerinde ücretsiz hesap açın ve form ID'nizi `Contact.astro`'ya girin:

```html
action="https://formspree.io/f/YOUR_FORM_ID"
```

### 3. Resume

`public/resume.pdf` dosyasına CV'nizi ekleyin.

### 4. OG Image

`public/og-image.png` olarak bir Open Graph görseli ekleyin (1200x630 önerilen).

---

## ☁️ AWS Kurulumu

### Adım 1: S3 Bucket Oluşturun

```bash
# AWS CLI ile
aws s3 mb s3://your-portfolio-bucket --region eu-central-1

# Static hosting aktifleştirin
aws s3 website s3://your-portfolio-bucket \
  --index-document index.html \
  --error-document 404.html
```

### Adım 2: Bucket Policy (Public Read)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::your-portfolio-bucket/*"
    }
  ]
}
```

AWS Console → S3 → Bucket → Permissions → Bucket Policy'ye yapıştırın.

**Block Public Access'i devre dışı bırakın:**
- Permissions → Block public access → Uncheck all → Save

### Adım 3: IAM User Oluşturun (CI/CD için)

1. AWS Console → IAM → Users → Create user
2. Ad: `github-actions-portfolio`
3. **Programmatic access** seçin
4. Policy olarak şunu ekleyin:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:ListBucket",
        "s3:PutObjectAcl"
      ],
      "Resource": [
        "arn:aws:s3:::your-portfolio-bucket",
        "arn:aws:s3:::your-portfolio-bucket/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": "cloudfront:CreateInvalidation",
      "Resource": "arn:aws:cloudfront::YOUR_ACCOUNT:distribution/YOUR_DISTRIBUTION_ID"
    }
  ]
}
```

5. **Access Key ID** ve **Secret Access Key'i** kaydedin.

### Adım 4: CloudFront Distribution (Opsiyonel ama önerilen)

1. AWS Console → CloudFront → Create distribution
2. **Origin Domain**: S3 bucket endpoint'inizi seçin
3. **Origin access**: Public (S3 website hosting kullanıyorsak)
4. **Default root object**: `index.html`
5. **Custom Error Responses**:
   - 403 → `/index.html` → 200 (SPA routing için)
   - 404 → `/404.html` → 404
6. Distribution oluştuktan sonra **Distribution ID'yi** kaydedin.

---

## 🔐 GitHub Secrets

Repo → Settings → Secrets and variables → Actions → New repository secret:

| Secret Name | Açıklama | Örnek |
|-------------|----------|-------|
| `AWS_ACCESS_KEY_ID` | IAM user access key | `AKIA...` |
| `AWS_SECRET_ACCESS_KEY` | IAM user secret key | `wJalrXUt...` |
| `S3_BUCKET_NAME` | S3 bucket adı | `my-portfolio-bucket` |
| `CLOUDFRONT_DISTRIBUTION_ID` | CloudFront ID (opsiyonel) | `E1234567890` |
| `SITE_URL` | Sitenizin URL'si | `https://yourdomain.com` |

---

## 📝 Blog Yazısı Ekleme

`src/content/blog/` klasörüne yeni bir `.md` veya `.mdx` dosyası oluşturun:

```markdown
---
title: 'Kubernetes Security Best Practices'
description: 'Production K8s cluster''ları için güvenlik rehberi.'
pubDate: '2024-04-01'
tags: ['Kubernetes', 'Security', 'DevOps']
readingTime: 15
---

## Giriş

İçeriğinizi buraya yazın...

\`\`\`yaml
# Kod blokları destekleniyor
apiVersion: v1
kind: Pod
\`\`\`
```

Dosyayı kaydettiğinizde blog'a otomatik eklenir.

---

## 🌐 Özel Domain

### CloudFront ile custom domain:

1. **ACM** (AWS Certificate Manager) → Request certificate → yourdomain.com
2. DNS'te CNAME veya ALIAS kaydı ekleyin (Route53 kullanıyorsanız ALIAS daha iyi)
3. CloudFront → Alternate domain names → yourdomain.com ekleyin
4. CloudFront → Custom SSL certificate → ACM sertifikanızı seçin

### Sadece S3 ile (HTTPS yok):
- S3 website endpoint'i DNS'inize CNAME olarak ekleyin
- HTTPS için CloudFront şart

---

## 📁 Proje Yapısı

```
portfolio/
├── .github/
│   └── workflows/
│       └── deploy.yml        # CI/CD pipeline
├── public/
│   ├── favicon.svg
│   ├── robots.txt
│   └── resume.pdf            # CV'nizi ekleyin
├── src/
│   ├── components/
│   │   ├── Header.astro
│   │   ├── Hero.astro
│   │   ├── About.astro
│   │   ├── Skills.astro
│   │   ├── Projects.astro
│   │   ├── BlogPreview.astro
│   │   ├── Contact.astro
│   │   └── Footer.astro
│   ├── content/
│   │   ├── config.ts         # Collection şemaları
│   │   └── blog/             # Blog yazıları (.md / .mdx)
│   ├── layouts/
│   │   ├── Layout.astro      # Ana layout
│   │   └── BlogPost.astro    # Blog post layout
│   ├── pages/
│   │   ├── index.astro       # Ana sayfa
│   │   └── blog/
│   │       ├── index.astro   # Blog listesi
│   │       └── [slug].astro  # Dinamik blog sayfası
│   └── styles/
│       └── global.css        # Global stiller
├── astro.config.mjs
├── tailwind.config.mjs
└── package.json
```

---

## 🛠️ Komutlar

| Komut | Açıklama |
|-------|----------|
| `npm run dev` | Geliştirme sunucusu |
| `npm run build` | Production build |
| `npm run preview` | Build'i önizle |
| `npm run astro check` | TypeScript kontrol |

---

## 📄 Lisans

MIT © [Your Name](https://yourdomain.com)
