# 🍊 Paulonia | Premium Food Delivery

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?style=for-the-badge&logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=for-the-badge&logo=tailwind-css)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-Animation-purple?style=for-the-badge&logo=framer)

**Современный, быстрый и невероятно красивый сервис доставки еды.**
*Махачкала & Каспийск*

[Посмотреть демо](http://localhost:3000) (локально) · [Сообщить о баге](https://github.com/yourusername/pavlonia/issues)

</div>

---

## ✨ О Проекте

**Paulonia** — это переосмысление того, как должен выглядеть современный food-tech. Мы ушли от скучных каталогов к **эмоциональному дизайну**, который вызывает аппетит с первого взгляда.

Проект создан с использованием передового стека технологий, обеспечивающего молниеносную производительность, SEO-оптимизацию и плавные анимации уровня 60 FPS.

### 🎨 Дизайн-философия
*   **Dark Mode Premium**: Глубокие темные оттенки (`Slate-900`) в сочетании с сочным оранжевым акцентом (`Orange-500`).
*   **Glassmorphism**: Эффект матового стекла для создания глубины и легкости интерфейса.
*   **Micro-interactions**: Отзывчивые кнопки, 3D-эффекты при наведении и плавные переходы.

---

## 🚀 Ключевые Возможности

- **🛍️ Умная Корзина**: Состояние сохраняется без перезагрузки страницы (React Context API).
- **📱 Mobile-First**: Идеальная адаптация под любые устройства.
- **⚡ Производительность**: Next.js App Router + Server Components для мгновенной загрузки.
- **🔍 Навигация**: Sticky-header и "умное" меню категорий, которое следует за скроллом.
- **💎 UI Компоненты**: Кастомная библиотека компонентов (Buttons, Cards, Inputs) на базе Tailwind.
- **🎭 Анимации**: Сложные сценарные анимации с использованием `Framer Motion`.

---

## 🛠️ Технологический Стек

| Категория | Технологии |
|-----------|------------|
| **Core** | [Next.js 16 (App Router)](https://nextjs.org/), [React 19](https://react.dev/) |
| **Язык** | [TypeScript](https://www.typescriptlang.org/) (Strict Mode) |
| **Стилизация** | [Tailwind CSS v3](https://tailwindcss.com/), [CLSX](https://github.com/lukeed/clsx) |
| **Анимации** | [Framer Motion](https://www.framer.com/motion/) |
| **Иконки** | [Lucide React](https://lucide.dev/) |
| **Линтинг** | ESLint, Prettier |

---

## 🏁 Запуск Проекта

### Предварительные требования
*   Node.js 18+
*   npm или yarn

### Установка

1. **Клонируйте репозиторий:**
   ```bash
   git clone https://github.com/yourusername/pavlonia.git
   cd pavlonia
   ```

2. **Установите зависимости:**
   ```bash
   npm install
   ```

3. **Запустите сервер разработки:**
   ```bash
   npm run dev
   ```

4. **Откройте в браузере:**
   Перейдите по адресу [http://localhost:3000](http://localhost:3000).

---

## 📂 Структура Проекта

```
pavlonia/
├── app/                  # Next.js App Router (страницы, лейауты)
│   ├── globals.css       # Глобальные стили и Tailwind директивы
│   ├── layout.tsx        # Корневой макет
│   └── page.tsx          # Главная страница
├── components/           # React компоненты
│   ├── features/         # Крупные функциональные блоки (Hero, Menu, Cart)
│   ├── layout/           # Каркас страницы (Header, Footer)
│   └── ui/               # Базовые UI элементы (Button, Input)
├── context/              # React Context (Global State Management)
├── lib/                  # Утилиты и моковые данные
└── public/               # Статические файлы (картинки, иконки)
```

---

## 🤝 Контакты

Разработано с ❤️ и вниманием к деталям.

**Sodirhon** — *Fullstack Developer*

---

<div align="center">
  <sub>Built with Next.js & Tailwind CSS. © 2026 Paulonia Project.</sub>
</div>
