# sane1k.github.io
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
  <title>Пятнашки TMA</title>
  <!-- Подключаем официальный скрипт Telegram Mini Apps -->
  <script src="https://telegram.org"></script>
  <style>
    body {
      margin: 0;
      padding: 20px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      box-sizing: border-box;
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      /* Используем цвета текущей темы пользователя Telegram */
      background-color: var(--tg-theme-bg-color, #ffffff);
      color: var(--tg-theme-text-color, #000000);
      user-select: none;
    }

    h2 {
      margin-top: 0;
      margin-bottom: 10px;
    }

    .stats {
      margin-bottom: 20px;
      font-size: 18px;
      color: var(--tg-theme-hint-color, #888888);
    }

    .board {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
      width: 100%;
      max-width: 320px;
      aspect-ratio: 1 / 1;
      background-color: var(--tg-theme-secondary-bg-color, #f0f0f0);
      padding: 8px;
      border-radius: 16px;
      box-sizing: border-box;
    }

    .tile {
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 24px;
      font-weight: bold;
      border-radius: 10px;
      background-color: var(--tg-theme-button-color, #3390ec);
      color: var(--tg-theme-button-text-color, #ffffff);
      cursor: pointer;
      transition: transform 0.1s;
    }

    .tile:active {
      transform: scale(0.95);
    }

    .tile.empty {
      background-color: transparent;
      cursor: default;
    }

    .tile.empty:active {
      transform: none;
    }

    button.reset-btn {
      margin-top: 24px;
      padding: 12px 24px;
      font-size: 16px;
      font-weight: 600;
      border: none;
      border-radius: 10px;
      background-color: var(--tg-theme-button-color, #3390ec);
      color: var(--tg-theme-button-text-color, #ffffff);
      cursor: pointer;
    }
  </style>
</head>
<body>

  <h2>Пятнашки</h2>
  <div class="stats">Ходов: <span id="moves">0</span></div>
  <div class="board" id="board"></div>
  <button class="reset-btn" onclick="initGame()">Начать заново</button>

  <script>
    // Инициализация Telegram WebApp
    const tg = window.Telegram.WebApp;
    tg.ready(); // Сообщаем Telegram, что приложение готово
    tg.expand(); // Раскрываем на весь экран

    const boardElement = document.getElementById('board');
    const movesElement = document.getElementById('moves');
    let tiles = [];
    let moves = 0;

    // Запуск новой игры
    function initGame() {
      moves = 0;
      movesElement.textContent = moves;
      // Создаем решенное поле [1, 2, ..., 15, 0] (0 — пустая клетка)
      tiles =;
      
      // Перемешиваем случайными легальными ходами (гарантия решаемости)
      for (let i = 0; i < 200; i++) {
        const emptyIdx = tiles.indexOf(0);
        const neighbors = getNeighbors(emptyIdx);
        const randomNeighbor = neighbors[Math.floor(Math.random() * neighbors.length)];
        [tiles[emptyIdx], tiles[randomNeighbor]] = [tiles[randomNeighbor], tiles[emptyIdx]];
      }
      render();
    }

    // Поиск соседних индексов для пустой клетки
    function getNeighbors(idx) {
      const neighbors = [];
      const row = Math.floor(idx / 4);
      const col = idx % 4;
      if (row > 0) neighbors.push(idx - 4); // верх
      if (row < 3) neighbors.push(idx + 4); // низ
      if (col > 0) neighbors.push(idx - 1); // лево
      if (col < 3) neighbors.push(idx + 1); // право
      return neighbors;
    }

    // Отрисовка игрового поля
    function render() {
      boardElement.innerHTML = '';
      tiles.forEach((num, idx) => {
        const tile = document.createElement('div');
        tile.className = num === 0 ? 'tile empty' : 'tile';
        tile.textContent = num === 0 ? '' : num;
        if (num !== 0) {
          tile.onclick = () => moveTile(idx);
        }
        boardElement.appendChild(tile);
      });
    }

    // Логика хода
    function moveTile(idx) {
      const emptyIdx = tiles.indexOf(0);
      if (getNeighbors(emptyIdx).includes(idx)) {
        [tiles[emptyIdx], tiles[idx]] = [tiles[idx], tiles[emptyIdx]];
        moves++;
        movesElement.textContent = moves;
        
        // Легкая вибрация при ходе
        if (tg.HapticFeedback) {
          tg.HapticFeedback.impactOccurred('light');
        }
        
        render();
        checkWin();
      }
    }

    // Проверка победы
    function checkWin() {
      for (let i = 0; i < 15; i++) {
        if (tiles[i] !== i + 1) return;
      }
      
      if (tg.HapticFeedback) {
        tg.HapticFeedback.notificationOccurred('success');
      }
      setTimeout(() => {
        tg.showAlert(`Победа! Вы собрали головоломку за ${moves} ходов.`);
      }, 100);
    }

    initGame();
  </script>
</body>
</html>
