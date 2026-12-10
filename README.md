# Salo Icons — демо анимированных иконок

Десктопная демо-страница библиотеки иконок и стикеров: каждая иконка показана как SVG (увеличенно и в реальном размере), клик по карточке проигрывает её Lottie-анимацию.

- `index.html` — страница (фильтры по статусу, масштаб 2/3/4×, «Проиграть все»)
- `assets/svg/` — SVG всех иконок
- `assets/lottie/` — Lottie (JSON) анимированных иконок
- `assets/icons.js` — список иконок и статусы
- `assets/lottie_light.min.js` — плеер [lottie-web](https://github.com/airbnb/lottie-web) 5.13 (MIT)

Локально: `python3 -m http.server` в корне и открыть http://localhost:8000 (через file:// Lottie не загрузится).
