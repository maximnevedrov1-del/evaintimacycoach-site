# EVA — План восстановления индексации
## Шаг 1. Исправить Sitemap в Google Search Console

### Что сделать прямо сейчас (5 минут)

1. **Зайти в Search Console** → evaintimacycoach.com → "Файлы Sitemap"
2. **Удалить старый sitemap:**
   - Найти `https://evaintimacycoach.com/sitemap.xml`
   - Нажать три точки → "Удалить файл sitemap"
   - Подтвердить
3. **Добавить заново:**
   - Нажать "Добавить новый файл sitemap"
   - Вставить: `https://evaintimacycoach.com/sitemap.xml`
   - Нажать "Отправить"
4. **Проверить статус** — должно показать "Успешно" и "Обнаружено URL: 37"

### Проверить robots.txt
- Открыть `https://evaintimacycoach.com/robots.txt`
- Должно быть: `Sitemap: https://evaintimacycoach.com/sitemap.xml`
- ✅ Уже есть, не трогать

---

## Шаг 2. Улучшить Schema.org разметку (Person)

### Что есть сейчас
Есть базовая разметка Person, но без:
- Фото (image)
- Образования (alumniOf)
- Дипломов/сертификатов (hasCredential)
- Отзывов (review)

### Что добавить в <head> главной страницы

ЗАМЕНИТЬ текущий блок Person на этот:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Person",
  "@id": "https://evaintimacycoach.com/#person",
  "name": "Ева",
  "givenName": "Ева",
  "jobTitle": "Практикующий психолог, сексолог, love coach",
  "description": "Практикующий психолог и сексолог. Помогаю построить гармоничные отношения с собой, партнёром и своей сексуальностью.",
  "url": "https://evaintimacycoach.com/",
  "image": {
    "@type": "ImageObject",
    "url": "https://evaintimacycoach.com/images/eva-photo.jpg",
    "width": 800,
    "height": 800
  },
  "sameAs": [
    "https://t.me/eva.love.coach",
    "https://instagram.com/eva.love.coach"
  ],
  "knowsAbout": [
    "Психология отношений",
    "Сексология",
    "Love Coaching",
    "Тревожность в отношениях",
    "Самооценка",
    "Интимная близость",
    "Семейная психология"
  ],
  "hasCredential": [
    {
      "@type": "EducationalOccupationalCredential",
      "credentialCategory": "Diploma",
      "name": "Диплом психолога",
      "recognizedBy": {
        "@type": "Organization",
        "name": "[Название университета/института]"
      }
    },
    {
      "@type": "EducationalOccupationalCredential",
      "credentialCategory": "Certificate",
      "name": "Сертификат сексолога",
      "recognizedBy": {
        "@type": "Organization",
        "name": "[Название школы/института]"
      }
    }
  ],
  "worksFor": {
    "@type": "Organization",
    "name": "Ева — Психолог и сексолог",
    "url": "https://evaintimacycoach.com/"
  },
  "address": {
    "@type": "PostalAddress",
    "addressCountry": "RU",
    "addressLocality": "Москва"
  }
}
</script>
```

**ВАЖНО:** Заполнить реальные данные вместо `[Название университета/института]`

---

## Шаг 3. Добавить Organization + LocalBusiness

Добавить ВТОРЫМ блоком (после Person):

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": ["Organization", "LocalBusiness"],
  "@id": "https://evaintimacycoach.com/#organization",
  "name": "Ева — Психолог и сексолог",
  "url": "https://evaintimacycoach.com/",
  "logo": {
    "@type": "ImageObject",
    "url": "https://evaintimacycoach.com/images/logo.png",
    "width": 512,
    "height": 512
  },
  "image": "https://evaintimacycoach.com/images/eva-photo.jpg",
  "description": "Онлайн-консультации психолога-сексолога. Помогаю в вопросах отношений, близости, тревожности и самооценки.",
  "founder": {
    "@id": "https://evaintimacycoach.com/#person"
  },
  "contactPoint": {
    "@type": "ContactPoint",
    "telephone": "+7-XXX-XXX-XX-XX",
    "contactType": "Запись на консультацию",
    "availableLanguage": "Russian"
  },
  "sameAs": [
    "https://t.me/eva.love.coach",
    "https://instagram.com/eva.love.coach"
  ],
  "priceRange": "$$$",
  "address": {
    "@type": "PostalAddress",
    "addressCountry": "RU",
    "addressLocality": "Москва"
  }
}
</script>
```

---

## Шаг 4. Улучшить разметку статей (BlogPosting)

Для КАЖДОЙ статьи блога добавить/обновить schema:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "[TITLE СТАТЬИ]",
  "description": "[META DESCRIPTION]",
  "url": "https://evaintimacycoach.com/blog/[URL-STATI].html",
  "datePublished": "2026-07-11",
  "dateModified": "2026-07-20",
  "author": {
    "@id": "https://evaintimacycoach.com/#person"
  },
  "publisher": {
    "@id": "https://evaintimacycoach.com/#organization"
  },
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://evaintimacycoach.com/blog/[URL-STATI].html"
  },
  "image": {
    "@type": "ImageObject",
    "url": "https://evaintimacycoach.com/images/blog/[IMAGE].jpg",
    "width": 1200,
    "height": 630
  },
  "wordCount": 1500,
  "articleSection": "Психология отношений",
  "inLanguage": "ru-RU"
}
</script>
```

---

## Шаг 5. Внутренняя перелинковка (Internal Links)

### Обязательные ссылки в конце КАЖДОЙ статьи:

```html
<div class="article-related">
  <h3>Читайте также</h3>
  <ul>
    <li><a href="/blog/[related-1].html">[Название связанной статьи]</a></li>
    <li><a href="/blog/[related-2].html">[Название связанной статьи]</a></li>
    <li><a href="/seksolog-online.html">Записаться на консультацию →</a></li>
  </ul>
</div>
```

### Карта связей (примеры):

| Статья | Ссылка 1 | Ссылка 2 |
|--------|----------|----------|
| trevozhnost-v-otnosheniyah | samootsenka-i-otnosheniya | strah-blizosti |
| samootsenka-i-otnosheniya | trevozhnost-v-otnosheniyah | emocionalnoe-vygoranie |
| vernut-blizost | emocionalnaya-blizost | otnosheniya-na-rasstoyanii |
| lichnye-granicy | toksichnye-otnosheniya | gazlayting |
| seksualnoe-zdorove | muzhskie-strahi-v-posteli | zhenskoe-libido |

### Меню навигации (хлебные крошки) для статей:

```html
<nav aria-label="breadcrumb">
  <ol itemscope itemtype="https://schema.org/BreadcrumbList">
    <li itemprop="itemListElement" itemscope itemtype="https://schema.org/ListItem">
      <a itemprop="item" href="/"><span itemprop="name">Главная</span></a>
      <meta itemprop="position" content="1" />
    </li>
    <li itemprop="itemListElement" itemscope itemtype="https://schema.org/ListItem">
      <a itemprop="item" href="/blog.html"><span itemprop="name">Блог</span></a>
      <meta itemprop="position" content="2" />
    </li>
    <li itemprop="itemListElement" itemscope itemtype="https://schema.org/ListItem">
      <span itemprop="name">[Название статьи]</span>
      <meta itemprop="item" content="https://evaintimacycoach.com/blog/[URL].html" />
      <meta itemprop="position" content="3" />
    </li>
  </ol>
</nav>
```

---

## Шаг 6. Запросить переиндексацию в GSC

### Приоритетные URL (запросить вручную):
1. `https://evaintimacycoach.com/` (главная)
2. `https://evaintimacycoach.com/seksolog-online.html` (услуга — конверсия)
3. `https://evaintimacycoach.com/dlya-par.html` (услуга)
4. `https://evaintimacycoach.com/diplomas.html` (E-E-A-T)
5. `https://evaintimacycoach.com/blog.html` (блог)
6. `https://evaintimacycoach.com/blog/trevozhnost-v-otnosheniyah.html` (топовая статья)
7. `https://evaintimacycoach.com/blog/samootsenka-i-otnosheniya.html`
8. `https://evaintimacycoach.com/blog/seksualnoe-zdorove.html`

**Как запросить:**
- GSC → "Проверка URL" → вставить URL → "Запросить индексирование"
- Между запросами пауза 1–2 минуты (лимит GSC)

---

## Шаг 7. E-E-A-T сигналы (экспертность)

### Страница diplomas.html — улучшить:
- Добавить год получения каждого диплома
- Добавить название учебного заведения
- Добавить фото дипломов (с размытыми личными данными, если нужно)
- Добавить текст: "Образование и повышение квалификации"

### Главная страница — добавить:
- Фото Евы (настоящее, профессиональное)
- Короткое видео-приветствие (30–60 сек)
- Реальные отзывы с именами (с согласия)
- Количество проведённых консультаций (если можно раскрыть)

---

## Шаг 8. Внешние сигналы (через 1–2 недели)

1. **Профиль в Яндекс.Справочнике / Google Business**
   - Если есть офлайн-адрес приёма — обязательно
   - Если только онлайн — Google Business тоже можно (выездной сервис)

2. **Социальные ссылки с сайта на профили**
   - Уже есть в футере — проверить, что они работают

3. **Гостевые посты / интервью**
   - Психологические порталы (e.g., psychologies.ru, mel.fm)
   - YouTube-каналы на тему отношений
   - Подкасты про психологию

---

## Таймлайн

| День | Действие |
|------|----------|
| **Сегодня** | Шаг 1 (Sitemap), Шаг 6 (запросить индексацию 8 URL) |
| **Завтра** | Шаг 2–4 (Schema разметка), Шаг 5 (перелинковка) |
| **Неделя 1** | Шаг 7 (E-E-AТ), Шаг 8 (профили) |
| **Неделя 2–3** | Мониторинг GSC, дозапрос индексации новых статей |
| **Неделя 4** | Анализ: сколько страниц вошло в индекс |

---

## Контрольные метрики

Отслеживать в GSC каждую неделю:
- "Проиндексировано" — цель: 30+ страниц
- "Обнаружено, не проиндексировано" — цель: < 20
- Средняя позиция по запросам
- Клики из Google

---

*Документ создан: 29.07.2026*
