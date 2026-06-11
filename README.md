<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Поддержать проект | Донаты через ЮMoney</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,500;14..32,600;14..32,700;14..32,800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: linear-gradient(145deg, #f0f4fc 0%, #e8edf5 100%);
            color: #1a2c3e;
            line-height: 1.5;
            min-height: 100vh;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Hero */
        .hero {
            text-align: center;
            padding: 50px 0 30px;
        }

        .chip {
            background: #ffd97c;
            display: inline-block;
            padding: 6px 18px;
            border-radius: 50px;
            font-size: 0.8rem;
            font-weight: 700;
            color: #5a3a1a;
            margin-bottom: 20px;
        }

        h1 {
            font-size: clamp(2.3rem, 8vw, 3.6rem);
            font-weight: 800;
            letter-spacing: -0.02em;
            background: linear-gradient(135deg, #1a4972, #f5a623);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
            margin-bottom: 18px;
        }

        .sub {
            font-size: 1.15rem;
            color: #5a6e7c;
            max-width: 600px;
            margin: 0 auto;
        }

        /* главная карточка */
        .card {
            background: white;
            border-radius: 48px;
            box-shadow: 0 30px 45px -15px rgba(0, 0, 0, 0.12);
            padding: 2rem 2rem 2rem;
            margin: 30px 0 40px;
            border: 1px solid #e2ebf3;
        }

        .yoomoney-badge {
            background: #f5a62310;
            display: inline-block;
            padding: 8px 20px;
            border-radius: 40px;
            font-size: 0.85rem;
            font-weight: 600;
            color: #f5a623;
            border: 1px solid #f5a62330;
            margin-bottom: 20px;
        }

        .sums {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 14px;
            margin: 28px 0 20px;
        }

        .sum-btn {
            background: #f0f4f9;
            border: none;
            padding: 12px 26px;
            font-size: 1.35rem;
            font-weight: 700;
            border-radius: 60px;
            cursor: pointer;
            transition: 0.2s;
            font-family: inherit;
            color: #2c4e6e;
            min-width: 95px;
        }

        .sum-btn.active {
            background: #2c4e6e;
            color: white;
            box-shadow: 0 4px 12px rgba(44,78,110,0.2);
        }

        .custom-input {
            display: flex;
            align-items: center;
            gap: 8px;
            background: #f8fafd;
            border-radius: 80px;
            padding: 4px 8px 4px 22px;
            border: 1px solid #cfdfee;
            max-width: 280px;
            margin: 10px auto;
        }

        .custom-input span {
            font-weight: 700;
            font-size: 1.3rem;
            color: #f5a623;
        }

        .custom-input input {
            border: none;
            background: transparent;
            font-size: 1.2rem;
            padding: 12px 0;
            width: 120px;
            font-weight: 600;
            outline: none;
            font-family: inherit;
        }

        .donate-button {
            background: #f5a623;
            border: none;
            width: 100%;
            padding: 18px;
            font-size: 1.2rem;
            font-weight: 700;
            border-radius: 60px;
            color: white;
            cursor: pointer;
            transition: 0.2s;
            margin-top: 16px;
            font-family: inherit;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            box-shadow: 0 8px 20px rgba(245,166,35,0.35);
        }

        .donate-button:hover {
            background: #d48f1f;
            transform: scale(0.98);
        }

        .icons-methods {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin-top: 25px;
            color: #8ba0b0;
            font-size: 1.7rem;
        }

        /* сообщения благодарности */
        .messages-block {
            background: #ffffffcc;
            backdrop-filter: blur(4px);
            border-radius: 40px;
            padding: 28px 24px;
            margin: 30px 0;
            border: 1px solid #dbe7f0;
        }

        .flex-title {
            display: flex;
            justify-content: space-between;
            align-items: baseline;
            flex-wrap: wrap;
            margin-bottom: 20px;
        }

        .flex-title h3 {
            font-size: 1.7rem;
            display: flex;
            gap: 8px;
            color: #1a4972;
        }

        .donation-list {
            max-height: 340px;
            overflow-y: auto;
            padding-right: 6px;
        }

        .donation-item {
            background: white;
            border-radius: 50px;
            padding: 12px 18px;
            margin-bottom: 12px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border: 1px solid #e0ecf5;
            transition: 0.1s;
        }

        .donor {
            font-weight: 700;
            display: flex;
            align-items: center;
            gap: 8px;
            color: #1f4662;
        }

        .msg-text {
            font-size: 0.85rem;
            color: #7a8e9c;
            max-width: 240px;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .donation-sum {
            font-weight: 800;
            background: #fff0e0;
            padding: 5px 15px;
            border-radius: 40px;
            color: #f5a623;
        }

        /* анкета */
        .info-form {
            background: #f9fcff;
            border-radius: 36px;
            padding: 24px;
            margin: 20px 0;
            border: 1px solid #d9e6f2;
        }

        .row-fields {
            display: flex;
            flex-wrap: wrap;
            gap: 16px;
            margin-bottom: 20px;
        }

        .field {
            flex: 1;
        }

        .field label {
            display: block;
            font-size: 0.8rem;
            font-weight: 600;
            margin-bottom: 6px;
            color: #6c8eaa;
        }

        input, textarea {
            width: 100%;
            padding: 14px 20px;
            border-radius: 50px;
            border: 1px solid #cbdde9;
            background: white;
            font-family: inherit;
            font-size: 0.95rem;
            transition: 0.2s;
        }

        textarea {
            border-radius: 28px;
            resize: vertical;
        }

        input:focus, textarea:focus {
            outline: none;
            border-color: #f5a623;
            box-shadow: 0 0 0 3px rgba(245,166,35,0.1);
        }

        .goal {
            background: #f6faff;
            border-radius: 32px;
            padding: 20px;
            margin: 25px 0;
            border: 1px solid #dce9f2;
        }

        .progress-bg {
            background: #e0eaf2;
            border-radius: 30px;
            height: 14px;
            margin: 12px 0;
            overflow: hidden;
        }

        .progress-fill {
            background: #f5a623;
            width: 0%;
            height: 100%;
            border-radius: 30px;
            transition: 0.3s;
        }

        .footer {
            text-align: center;
            padding: 40px 0 30px;
            border-top: 1px solid #d4e2ed;
            margin-top: 30px;
            color: #8ba3b5;
        }

        .toast-msg {
            position: fixed;
            bottom: 25px;
            left: 50%;
            transform: translateX(-50%);
            background: #1a2c3ee6;
            color: white;
            padding: 10px 24px;
            border-radius: 60px;
            font-size: 0.9rem;
            backdrop-filter: blur(8px);
            z-index: 1000;
            opacity: 0;
            transition: 0.2s;
            pointer-events: none;
            font-weight: 500;
        }

        @media (max-width: 650px) {
            .donation-item {
                flex-direction: column;
                align-items: flex-start;
                gap: 8px;
                border-radius: 32px;
            }
            .msg-text {
                white-space: normal;
            }
            .sum-btn {
                padding: 8px 20px;
                font-size: 1.15rem;
            }
        }
    </style>
</head>
<body>

<div class="container">
    <div class="hero">
        <div class="chip"><i class="fas fa-ruble-sign"></i>  Приём донатов через ЮMoney</div>
        <h1>Поддержите проект<br>с заботой о будущем</h1>
        <p class="sub">Все средства пойдут на развитие сервера, новые идеи и творчество. Спасибо, что вы с нами на сервере ❤️</p>
    </div>

    <div class="card">
        <div style="text-align:center;">
            <div class="yoomoney-badge"><i class="fab fa-yandex"></i>  ЮMoney — быстрые переводы</div>
            <i class="fas fa-hand-holding-usd" style="font-size: 2.5rem; color: #f5a623;"></i>
            <h3 style="margin-top: 8px;">Выберите сумму</h3>
        </div>
        <div class="sums" id="sumButtons">
            <button data-amount="100" class="sum-btn">10 ₽</button>
            <button data-amount="300" class="sum-btn">50 ₽</button>
            <button data-amount="500" class="sum-btn">100 ₽</button>
            <button data-amount="1000" class="sum-btn">1000 ₽</button>
            <button data-amount="2000" class="sum-btn">2000 ₽</button>
        </div>
        <div class="custom-input">
            <span>₽</span>
            <input type="number" id="customSum" placeholder="своя сумма" min="3" step="10">
        </div>

        <div class="info-form">
            <div class="row-fields">
                <div class="field">
                    <label><i class="fas fa-user"></i> Ваше имя (как подписать)</label>
                    <input type="text" id="donorName" placeholder="Имя или никнейм" value="Ваш ник">
                </div>
            </div>
            <div class="field">
                <label><i class="fas fa-comment-dots"></i> Сообщение поддержки</label>
                <textarea id="donorMsg" rows="2" placeholder="Напишите что-то хорошое:)..."></textarea>
            </div>
        </div>

        <button class="donate-button" id="mainDonateAction"><i class="fab fa-yandex"></i> Перевести через ЮMoney</button>
        <div class="icons-methods">
            <i class="fab fa-cc-visa"></i>
            <i class="fab fa-cc-mastercard"></i>
            <i class="fab fa-apple-pay"></i>
            <i class="fas fa-mobile-alt"></i>
        </div>
        <p style="font-size:0.7rem; text-align:center; margin-top:16px;">🔒 Защищённый платёж через ЮMoney. Деньги поступают cразу на кошелек сервера.</p>
    </div>

    <div class="goal">
        <div style="display:flex; justify-content:space-between;">
            <span><i class="fas fa-chart-line"></i> <strong>Цель сбора:</strong> хостинг</span>
            <span><strong id="totalCollected">0 ₽</strong> из <strong>400 ₽</strong></span>
        </div>
        <div class="progress-bg"><div class="progress-fill" id="goalFill"></div></div>
        <p style="font-size:0.8rem;">💛 Каждый рубль приближает нас к цели.</p>
    </div>

    <div class="messages-block">
        <div class="flex-title">
            <h3><i class="fas fa-heart" style="color:#f5a623;"></i> Благодарности</h3>
            <span style="font-size:0.8rem;">последние донаты</span>
        </div>
        <div id="donationsFeed" class="donation-list">
            <div class="donation-item" style="opacity:0.6;">✨ Здесь появятся ваши донаты и добрые слова</div>
        </div>
    </div>
</div>

<div class="footer">
    <p>© 2026 Проект · Все донаты поступают на кошелёк ЮMoney и идут на развитие · Спасибо за веру в нас</p>
</div>
<div id="toastMsg" class="toast-msg"></div>

<script>
    // ============================================================
    // НАСТРОЙКА: ВСТАВЬТЕ НОМЕР ВАШЕГО КОШЕЛЬКА ЮMONEY
    // ============================================================
    const YOOMONEY_WALLET = "4100119461538793";  // ← ЗАМЕНИТЕ на свой номер кошелька ЮMoney
    
    // ВАЖНО: номер кошелька выглядит как 41001... (12-14 цифр)
    // Как найти: войдите в ЮMoney → Настройки → Номер кошелька
    // ============================================================
    
    // Хранилище донатов в браузере (для отображения ленты)
    const STORAGE_DONATES = "yoomoney_donations_list";
    const STORAGE_TOTAL = "yoomoney_total_sum";
    let donationsArray = [];
    let totalDonated = 0;
    const TARGET_GOAL = 150000;

    // DOM элементы
    const feedContainer = document.getElementById('donationsFeed');
    const totalSpan = document.getElementById('totalCollected');
    const progressFillDiv = document.getElementById('goalFill');
    const sumBtns = document.querySelectorAll('.sum-btn');
    const customSumInput = document.getElementById('customSum');
    const donorNameInput = document.getElementById('donorName');
    const donorMsgInput = document.getElementById('donorMsg');
    const donateActionBtn = document.getElementById('mainDonateAction');
    const toastMsgDiv = document.getElementById('toastMsg');

    let selectedAmount = 300;

    function showMessage(text, duration = 2600) {
        toastMsgDiv.innerText = text;
        toastMsgDiv.style.opacity = '1';
        setTimeout(() => { toastMsgDiv.style.opacity = '0'; }, duration);
    }

    // Обновление прогресс-бара и общей суммы
    function updateProgress() {
        totalSpan.innerText = totalDonated.toLocaleString() + " ₽";
        let percent = (totalDonated / TARGET_GOAL) * 100;
        if (percent > 100) percent = 100;
        progressFillDiv.style.width = `${percent}%`;
        localStorage.setItem(STORAGE_TOTAL, totalDonated.toString());
    }

    // Сохранить донаты в localStorage (лента)
    function saveDonations() {
        localStorage.setItem(STORAGE_DONATES, JSON.stringify(donationsArray.slice(0, 60)));
        updateProgress();
        renderDonationFeed();
    }

    // Добавляем донат в ленту (локально, для красоты)
    function addLocalDonation(name, amount, message) {
        const newDonation = {
            id: Date.now() + Math.random(),
            name: name.trim() === "" ? "Аноним" : name.trim(),
            amount: amount,
            message: message.trim() || "❤️ Спасибо за поддержку!",
            date: Date.now()
        };
        donationsArray.unshift(newDonation);
        if (donationsArray.length > 50) donationsArray.pop();
        totalDonated += amount;
        saveDonations();
        showMessage(`✨ Спасибо за ${amount.toLocaleString()} ₽! Ваше имя появится в ленте`, 3000);
    }

    // Рендер ленты
    function renderDonationFeed() {
        if (!feedContainer) return;
        if (donationsArray.length === 0) {
            feedContainer.innerHTML = `<div class="donation-item" style="opacity:0.6;">💛 Пока ни одного доната. Будьте первым, кто поддержит!</div>`;
            return;
        }
        const recent = [...donationsArray].reverse().slice(0, 25);
        const html = recent.map(d => {
            let displayName = d.name.length > 20 ? d.name.slice(0,18)+'..' : d.name;
            return `
                <div class="donation-item">
                    <div style="display:flex; flex-direction:column; gap:3px;">
                        <div class="donor">👤 ${escapeHtml(displayName)}</div>
                        <div class="msg-text">“${escapeHtml(d.message.slice(0, 65))}${d.message.length > 65 ? '…' : ''}”</div>
                    </div>
                    <div class="donation-sum">+ ${d.amount.toLocaleString()} ₽</div>
                </div>
            `;
        }).join('');
        feedContainer.innerHTML = html;
    }

    function escapeHtml(str) {
        if (!str) return '';
        return str.replace(/[&<>]/g, function(m) {
            if (m === '&') return '&amp;';
            if (m === '<') return '&lt;';
            if (m === '>') return '&gt;';
            return m;
        });
    }

    // ЗАПУСК РЕАЛЬНОГО ПЛАТЕЖА через ЮMoney
    function processYooMoneyDonation(amountRub) {
        // Проверка валидности кошелька
        if (!YOOMONEY_WALLET || YOOMONEY_WALLET === "410011234567890" || YOOMONEY_WALLET.length < 10) {
            showMessage("❌ Ошибка: не указан номер кошелька ЮMoney. Пожалуйста, настройте сайт (укажите кошелёк в коде)", 5000);
            console.error("ЮMoney кошелёк не задан. Отредактируйте переменную YOOMONEY_WALLET в script.");
            return false;
        }
        
        if (!amountRub || amountRub < 30) {
            showMessage("Минимальная сумма доната — 3 ₽", 2000);
            return false;
        }
        if (amountRub > 150000) {
            showMessage("Сумма не может превышать 15 000 ₽", 2000);
            return false;
        }
        
        // Получаем имя и сообщение от пользователя
        const donorName = donorNameInput.value.trim() || "Подписчик";
        const donorMessage = donorMsgInput.value.trim() || "Спасибо за ваш труд!";
        
        // Сохраняем донат в ленту (локально)
        addLocalDonation(donorName, amountRub, donorMessage);
        
        // Формируем ссылку на оплату ЮMoney (быстрая форма)
        // Документация: https://yoomoney.ru/docs/payment-buttons/using-api/quickpay
        const description = `Донат проекту от ${donorName}`;
        const target = `Поддержка проекта (${donorName})`;
        
        let paymentUrl = `https://yoomoney.ru/quickpay/confirm.xml`;
        paymentUrl += `?receiver=${encodeURIComponent(YOOMONEY_WALLET)}`;
        paymentUrl += `&quickpay-form=shop`;
        paymentUrl += `&targets=${encodeURIComponent(target)}`;
        paymentUrl += `&paymentType=AC`;
        paymentUrl += `&sum=${amountRub}`;
        paymentUrl += `&label=donation_${Date.now()}`;
        paymentUrl += `&successURL=${encodeURIComponent(window.location.href)}`;
        
        // Открываем окно оплаты в новой вкладке
        showMessage(`🔄 Перенаправление на оплату ${amountRub.toLocaleString()} ₽ через ЮMoney...`, 2000);
        
        setTimeout(() => {
            window.open(paymentUrl, '_blank');
        }, 600);
        
        return true;
    }

    // ========== Обработка выбора суммы ==========
    function highlightActive(activeAmount) {
        sumBtns.forEach(btn => {
            const val = parseInt(btn.getAttribute('data-amount'));
            if (val === activeAmount) btn.classList.add('active');
            else btn.classList.remove('active');
        });
    }

    sumBtns.forEach(btn => {
        btn.addEventListener('click', () => {
            const amt = parseInt(btn.getAttribute('data-amount'));
            if (!isNaN(amt)) {
                selectedAmount = amt;
                customSumInput.value = '';
                highlightActive(selectedAmount);
            }
        });
    });

    customSumInput.addEventListener('input', (e) => {
        let val = parseInt(e.target.value);
        if (!isNaN(val) && val > 0) {
            selectedAmount = val;
            sumBtns.forEach(btn => btn.classList.remove('active'));
        }
    });

    // Кнопка доната
    donateActionBtn.addEventListener('click', () => {
        let finalAmount = selectedAmount;
        const customVal = parseInt(customSumInput.value);
        if (customSumInput.value && !isNaN(customVal) && customVal > 0) {
            finalAmount = customVal;
        }
        if (!finalAmount || finalAmount < 30) {
            showMessage('Пожалуйста, укажите сумму от 5 ₽', 3500);
            return;
        }
        if (finalAmount > 150000) {
            showMessage('Максимальная сумма доната — 150 000 ₽', 2000);
            return;
        }
        
        processYooMoneyDonation(finalAmount);
    });

    // Загрузка данных из localStorage
    function loadDonations() {
        const stored = localStorage.getItem(STORAGE_DONATES);
        if (stored) {
            try {
                donationsArray = JSON.parse(stored);
            } catch(e) { donationsArray = []; }
        } else {
          
        // Пересчитываем общую сумму для точности
        totalDonated = donationsArray.reduce((sum, d) => sum + (d.amount || 0), 0);
        updateProgress();
        renderDonationFeed();
    }

    // Доп. проверка: показываем предупреждение если кошелёк не изменён
    function checkWalletSettings() {
        if (YOOMONEY_WALLET === "410011234567890" || YOOMONEY_WALLET.length < 10) {
            console.warn("ВНИМАНИЕ: Номер кошелька ЮMoney не изменён! Донаты не будут работать.");
            // Показываем админу предупреждение в консоли, но не блокируем интерфейс
            setTimeout(() => {
                showMessage("⚠️ Владелец: укажите свой номер кошелька ЮMoney в коде (переменная YOOMONEY_WALLET)", 5000);
            }, 1000);
        }
    }

    // Инициализация
    loadDonations();
    highlightActive(300);
    selectedAmount = 300;
    checkWalletSettings();
</script>
</body>
</html>
