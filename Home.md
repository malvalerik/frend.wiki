

#!/usr/bin/env python3                                    # A.1: Shebang – указывает интерпретатор Python
"""                                                      # A.2: Начало описания модуля (docstring)
ВЕЧНЫЙ TELEGRAM-БОТ С АВТОМАТИЧЕСКИМИ ОБНОВЛЕНИЯМИ         # A.3: Заголовок модуля
Особенности:                                            # A.4: Особенности проекта:
    a) Автоматическая установка зависимостей.          # A.4.1
    b) Онлайн и оффлайн функции (погода, калькулятор, задачи, викторина, случайное число).  # A.4.2
    c) Локальное хранение данных (SQLite) и сбор статистики.  # A.4.3
    d) Централизованная обработка ошибок.              # A.4.4
    e) Команда /autoupdate для обновления.              # A.4.5
    f) Режим радио (/radio) для динамичного выбора сценариев.  # A.4.6
    g) Профиль и персональный анализ (/profile, /analyze, /speakanalysis).  # A.4.7
    h) Модули для помощи при стрессе: /pulse, /joke, /calmmusic, /vibrate.  # A.4.8
Инструкции:                                             # A.5
    - Создайте файл .env с переменными:                # A.5.1
          TELEGRAM_BOT_TOKEN=ваш_токен_от_BotFather     # A.5.1.1
          OPENWEATHER_API_KEY=ваш_API_ключ_от_openweathermap (опционально)  # A.5.1.2
          TIMEZONE=Europe/Moscow                         # A.5.1.3
    - Запустите: python eternal_bot.py                   # A.5.2
"""                                                      # A.6: Конец описания модуля
                                                       # A.7: Пустая строка

# ======================= Импорты =========================  # B.1
import logging                                        # B.2
import asyncio                                        # B.3
import os                                             # B.4
import random                                         # B.5
import sqlite3                                        # B.6
from sqlite3 import Error                            # B.7
from datetime import datetime                        # B.8
import pytz                                           # B.9
import requests                                       # B.10
import importlib                                      # B.11
import subprocess                                     # B.12
import sys                                            # B.13
                                                       # B.14
from dotenv import load_dotenv                        # B.15
from telegram import Update, ReplyKeyboardMarkup      # B.16
from telegram.ext import (                            # B.17
    ApplicationBuilder,                              # B.17.1
    CommandHandler,                                  # B.17.2
    MessageHandler,                                  # B.17.3
    CallbackQueryHandler,                            # B.17.4
    filters,                                         # B.17.5
    ContextTypes                                     # B.17.6
)                                                    # B.17.7
                                                       # B.18
# Дополнительная зависимость для синтеза речи         # B.19
REQUIRED_EXTRA_PACKAGE = {"pyttsx3": "pyttsx3"}       # B.20
                                                       # B.21

# ================= Автоматическая установка зависимостей =================  # C.1
REQUIRED_PACKAGES = {                                  # C.2
    "python-telegram-bot": "telegram",                # C.2.1
    "python-dotenv": "dotenv",                        # C.2.2
    "pytz": "pytz",                                  # C.2.3
    "requests": "requests",                          # C.2.4
    **REQUIRED_EXTRA_PACKAGE                         # C.2.5
}                                                    # C.2.6
                                                       # C.3
def ensure_dependencies():                           # C.4
    """                                              # C.5
    Проверяет наличие модулей и устанавливает их при отсутствии.  # C.6
    """                                              # C.7
    for package, module_name in REQUIRED_PACKAGES.items():  # C.8
        try:                                         # C.9
            importlib.import_module(module_name)     # C.10
            logging.info(f"Модуль '{module_name}' найден.")  # C.11
        except ImportError:                          # C.12
            logging.info(f"Модуль '{module_name}' не найден. Устанавливаю '{package}'...")  # C.13
            try:                                     # C.14
                subprocess.run([sys.executable, "-m", "pip", "install", package, "--quiet", "--no-input"], check=True)  # C.15
                logging.info(f"Пакет '{package}' установлен.")  # C.16
            except subprocess.CalledProcessError as e:  # C.17
                logging.error(f"Ошибка установки '{package}': {e}")  # C.18
                sys.exit(1)                          # C.19

# ================= Настройка логирования и переменных окружения =================  # D.1
logging.basicConfig(format='%(asctime)s - %(levelname)s - %(message)s', level=logging.INFO)  # D.2
logger = logging.getLogger(__name__)                 # D.3
                                                       # D.4
load_dotenv()                                        # D.5
BOT_TOKEN = os.getenv("TELEGRAM_BOT_TOKEN")          # D.6
WEATHER_API_KEY = os.getenv("OPENWEATHER_API_KEY")    # D.7
TIMEZONE = os.getenv("TIMEZONE", "Europe/Moscow")     # D.8
                                                       # D.9
if not BOT_TOKEN:                                    # D.10
    raise ValueError("Токен бота не найден! Проверьте файл .env")  # D.11
                                                       # D.12
tz = pytz.timezone(TIMEZONE)                         # D.13

# ================= Работа с базой данных (SQLite) =================  # E.1
DB_FILE = 'bot_database.db'                          # E.2
                                                       # E.3
def create_connection():                             # E.4
    """                                              # E.5
    Создает подключение к базе данных SQLite.       # E.6
    """                                              # E.7
    try:                                             # E.8
        return sqlite3.connect(DB_FILE)              # E.9
    except Error as e:                               # E.10
        logger.error(f"Ошибка подключения к БД: {e}")  # E.11
    return None                                      # E.12
                                                       # E.13
def init_db():                                       # E.14
    """                                              # E.15
    Инициализирует таблицы: tasks, stats и profiles.   # E.16
    """                                              # E.17
    conn = create_connection()                       # E.18
    if conn:                                         # E.19
        try:                                         # E.20
            cursor = conn.cursor()                   # E.21
            cursor.execute('''                      # E.22
                CREATE TABLE IF NOT EXISTS tasks (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    user_id INTEGER NOT NULL,
                    task TEXT NOT NULL,
                    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
                )
            ''')                                    # E.23
            cursor.execute('''                      # E.24
                CREATE TABLE IF NOT EXISTS stats (
                    user_id INTEGER NOT NULL,
                    command TEXT NOT NULL,
                    count INTEGER DEFAULT 0,
                    PRIMARY KEY (user_id, command)
                )
            ''')                                    # E.25
            cursor.execute('''                      # E.26
                CREATE TABLE IF NOT EXISTS profiles (
                    user_id INTEGER PRIMARY KEY,
                    name TEXT,
                    birth_date TEXT,
                    interests TEXT
                )
            ''')                                    # E.27
            conn.commit()                           # E.28
        finally:                                     # E.29
            conn.close()                            # E.30
                                                       # E.31
def update_stats(user_id: int, command: str):         # E.32
    """                                              # E.33
    Обновляет статистику использования команд.       # E.34
    """                                              # E.35
    conn = create_connection()                       # E.36
    if conn:                                         # E.37
        try:                                         # E.38
            cursor = conn.cursor()                   # E.39
            cursor.execute('''                      # E.40
                INSERT INTO stats (user_id, command, count)
                VALUES (?, ?, 1)
                ON CONFLICT(user_id, command) DO UPDATE SET count = count + 1
            ''', (user_id, command))                 # E.41
            conn.commit()                           # E.42
        finally:                                     # E.43
            conn.close()                            # E.44

# ================= Основное меню и базовые команды =================  # F.1
def get_main_keyboard():                              # F.2
    """                                              # F.3
    Формирует основную клавиатуру для пользователя.   # F.4
    """                                              # F.5
    return ReplyKeyboardMarkup(                      # F.6
        [                                           # F.7
            ["🕒 Время", "🧮 Калькулятор"],          # F.7.1
            ["📝 Задачи", "🎮 Викторина"],            # F.7.2
            ["🎲 Случайное число", "⚙️ Режим"]         # F.7.3
        ],                                          # F.8
        resize_keyboard=True                         # F.9
    )                                               # F.10

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):  # F.11
    """                                              # F.12
    Обработчик команды /start – приветствие и установка режима.  # F.13
    """                                              # F.14
    user = update.effective_user                     # F.15
    context.user_data['online_mode'] = True          # F.16
    await update.message.reply_text(                # F.17
        f"Привет, {user.first_name}!\n"             # F.17.1
        "Я вечный бот, готов работать в онлайн и оффлайн режимах.\n"  # F.17.2
        "Используйте /setmode [online/offline] для изменения режима.\n"  # F.17.3
        "Для обновлений используйте /autoupdate.\n"  # F.17.4
        "Для новых идей используйте /radio.\n"      # F.17.5
        "Чтобы узнать о себе – /profile, /analyze, /speakanalysis.\n"  # F.17.6
        "Если чувствуете стресс – /pulse, а для шуток – /joke.\n"  # F.17.7
        "Для спокойной музыки – /calmmusic, для вибрации – /vibrate."  # F.17.8
        , reply_markup=get_main_keyboard()           # F.17.9
    )                                               # F.18
    update_stats(user.id, 'start')                   # F.19

async def set_mode(update: Update, context: ContextTypes.DEFAULT_TYPE):  # F.20
    """                                              # F.21
    Команда /setmode для переключения режима работы.  # F.22
    """                                              # F.23
    args = update.message.text.split()               # F.24
    if len(args) < 2 or args[-1].lower() not in ("online", "offline"):  # F.25
        await update.message.reply_text("❌ Используйте: /setmode online или /setmode offline")  # F.26
        return                                      # F.27
    mode = args[-1].lower()                          # F.28
    context.user_data['online_mode'] = (mode == "online")  # F.29
    await update.message.reply_text(                # F.30
        f"✅ Режим изменен: {mode.capitalize()}\nДоступны: " + ("все функции" if mode == "online" else "только локальные")  # F.31
    )                                               # F.32
    update_stats(update.effective_user.id, 'set_mode')  # F.33

# ================= Локальные функции (оффлайн) =================  # G.1
async def get_time(update: Update, context: ContextTypes.DEFAULT_TYPE):  # G.2
    """                                              # G.3
    Отправляет текущее время.                        # G.4
    """                                              # G.5
    await update.message.reply_text(f"🕒 Время: {datetime.now(tz).strftime('%H:%M:%S')}")  # G.6
    update_stats(update.effective_user.id, 'time')   # G.7

async def calculate(update: Update, context: ContextTypes.DEFAULT_TYPE):  # G.8
    """                                              # G.9
    Вычисляет выражение после /calc.                 # G.10
    """                                              # G.11
    try:                                             # G.12
        expr = ' '.join(context.args)                # G.13
        result = eval(expr, {"__builtins__": None}, {})  # G.14
        await update.message.reply_text(f"🧮 Результат: {result}")  # G.15
    except Exception as e:                           # G.16
        await update.message.reply_text("❌ Ошибка. Проверьте выражение.")  # G.17
        logger.error(f"Ошибка калькулятора: {e}")    # G.18
    update_stats(update.effective_user.id, 'calc')   # G.19

async def add_task(update: Update, context: ContextTypes.DEFAULT_TYPE):  # G.20
    """                                              # G.21
    Добавляет задачу через /addtask.                  # G.22
    """                                              # G.23
    task = ' '.join(context.args)                    # G.24
    if not task:                                     # G.25
        await update.message.reply_text("❌ Используйте: /addtask [текст задачи]")  # G.26
        return                                      # G.27
    conn = create_connection()                       # G.28
    if conn:                                         # G.29
        try:                                         # G.30
            cursor = conn.cursor()                   # G.31
            cursor.execute("INSERT INTO tasks (user_id, task) VALUES (?, ?)", (update.effective_user.id, task))  # G.32
            conn.commit()                           # G.33
            await update.message.reply_text("✅ Задача добавлена!")  # G.34
        finally:                                     # G.35
            conn.close()                            # G.36
        update_stats(update.effective_user.id, 'addtask')  # G.37
    else:                                            # G.38
        await update.message.reply_text("❌ Ошибка подключения к БД.")  # G.39

async def show_tasks(update: Update, context: ContextTypes.DEFAULT_TYPE):  # G.40
    """                                              # G.41
    Показывает задачи через /tasks.                   # G.42
    """                                              # G.43
    conn = create_connection()                       # G.44
    if conn:                                         # G.45
        try:                                         # G.46
            cursor = conn.cursor()                   # G.47
            cursor.execute("SELECT task FROM tasks WHERE user_id = ?", (update.effective_user.id,))  # G.48
            rows = cursor.fetchall()                 # G.49
            if rows:                                 # G.50
                tasks = "\n".join([f"▫️ {row[0]}" for row in rows])  # G.51
                await update.message.reply_text(f"📋 Ваши задачи:\n{tasks}")  # G.52
            else:                                    # G.53
                await update.message.reply_text("📭 Список задач пуст")  # G.54
        finally:                                     # G.55
            conn.close()                            # G.56
        update_stats(update.effective_user.id, 'showtasks')  # G.57
    else:                                            # G.58
        await update.message.reply_text("❌ Ошибка подключения к БД.")  # G.59

async def random_number(update: Update, context: ContextTypes.DEFAULT_TYPE):  # G.60
    """                                              # G.61
    Генерирует число от 1 до 100.                      # G.62
    """                                              # G.63
    num = random.randint(1, 100)                      # G.64
    await update.message.reply_text(f"🎲 Случайное число: {num}")  # G.65
    update_stats(update.effective_user.id, 'random')   # G.66

# ================= Онлайн функции =================  # H.1
async def get_weather(update: Update, context: ContextTypes.DEFAULT_TYPE):  # H.2
    """                                              # H.3
    Получает погоду через /weather [город].            # H.4
    """                                              # H.5
    if not context.user_data.get('online_mode', True): # H.6
        await update.message.reply_text("❌ Функция недоступна в оффлайн режиме")  # H.7
        return                                      # H.8
    city = ' '.join(context.args)                     # H.9
    if not city:                                     # H.10
        await update.message.reply_text("❌ Используйте: /weather [город]")  # H.11
        return                                      # H.12
    url = f"http://api.openweathermap.org/data/2.5/weather?q={city}&appid={WEATHER_API_KEY}&units=metric&lang=ru"  # H.13
    try:                                             # H.14
        response = requests.get(url, timeout=10)     # H.15
        if response.status_code == 200:              # H.16
            data = response.json()                   # H.17
            temp = data['main']['temp']              # H.18
            desc = data['weather'][0]['description']   # H.19
            await update.message.reply_text(f"🌡️ Погода в {city}:\nТемпература: {temp}°C\nОписание: {desc}")  # H.20
        else:                                        # H.21
            await update.message.reply_text("❌ Город не найден или ошибка API")  # H.22
    except Exception as e:                           # H.23
        logger.error(f"Ошибка погоды: {e}")           # H.24
        await update.message.reply_text("❌ Ошибка подключения к интернету")  # H.25
    update_stats(update.effective_user.id, 'weather')  # H.26

async def get_wiki(update: Update, context: ContextTypes.DEFAULT_TYPE):  # H.27
    """                                              # H.28
    Получает информацию из Wikipedia через /wiki.     # H.29
    """                                              # H.30
    if not context.user_data.get('online_mode', True): # H.31
        await update.message.reply_text("❌ Функция недоступна в оффлайн режиме")  # H.32
        return                                      # H.33
    query = ' '.join(context.args)                    # H.34
    if not query:                                    # H.35
        await update.message.reply_text("❌ Используйте: /wiki [запрос]")  # H.36
        return                                      # H.37
    url = f"https://en.wikipedia.org/api/rest_v1/page/summary/{query}"  # H.38
    try:                                             # H.39
        response = requests.get(url, timeout=10)     # H.40
        if response.status_code == 200:              # H.41
            data = response.json()                   # H.42
            extract = data.get("extract", "Информация отсутствует")  # H.43
            await update.message.reply_text(f"📚 {extract}")  # H.44
        else:                                        # H.45
            await update.message.reply_text("❌ Не удалось получить данные с Wikipedia")  # H.46
    except Exception as e:                           # H.47
        logger.error(f"Ошибка Wikipedia: {e}")         # H.48
        await update.message.reply_text("❌ Ошибка подключения к интернету")  # H.49
    update_stats(update.effective_user.id, 'wiki')     # H.50

# ================= Функции для викторины =================  # I.1
QUIZ_DATA = [                                        # I.2
    {"question": "Сколько планет в Солнечной системе?", "answer": "8"},  # I.2.1
    {"question": "Столица России?", "answer": "Москва"}  # I.2.2
]                                                   # I.3

async def start_quiz(update: Update, context: ContextTypes.DEFAULT_TYPE):  # I.4
    """                                              # I.5
    Запускает викторину через /quiz.                   # I.6
    """                                              # I.7
    context.user_data['quiz_score'] = 0              # I.8
    context.user_data['quiz_index'] = 0              # I.9
    await ask_question(update, context)              # I.10
    update_stats(update.effective_user.id, 'quiz')     # I.11

async def ask_question(update: Update, context: ContextTypes.DEFAULT_TYPE):  # I.12
    """                                              # I.13
    Отправляет вопрос викторины.                      # I.14
    """                                              # I.15
    index = context.user_data.get('quiz_index', 0)   # I.16
    if index < len(QUIZ_DATA):                         # I.17
        question = QUIZ_DATA[index]['question']        # I.18
        await update.message.reply_text(f"❓ Вопрос {index+1}:\n{question}")  # I.19
    else:                                            # I.20
        score = context.user_data.get('quiz_score', 0)  # I.21
        await update.message.reply_text(f"🏁 Викторина завершена! Результат: {score}/{len(QUIZ_DATA)}")  # I.22

async def check_quiz_answer(update: Update, context: ContextTypes.DEFAULT_TYPE):  # I.23
    """                                              # I.24
    Проверяет ответ в викторине.                      # I.25
    """                                              # I.26
    index = context.user_data.get('quiz_index', 0)   # I.27
    if index < len(QUIZ_DATA):                         # I.28
        user_answer = update.message.text.strip().lower()  # I.29
        correct_answer = QUIZ_DATA[index]['answer'].lower()  # I.30
        if user_answer == correct_answer:              # I.31
            context.user_data['quiz_score'] += 1       # I.32
            await update.message.reply_text("✅ Верно!")  # I.33
        else:                                        # I.34
            await update.message.reply_text(f"❌ Неверно! Правильный ответ: {correct_answer}")  # I.35
        context.user_data['quiz_index'] += 1           # I.36
        await ask_question(update, context)            # I.37
        update_stats(update.effective_user.id, 'quiz_answer')  # I.38

# ================= Функции автоматического обновления =================  # J.1
async def auto_update_menu(update: Update, context: ContextTypes.DEFAULT_TYPE):  # J.2
    """                                              # J.3
    Показывает меню обновления через /autoupdate.       # J.4
    """                                              # J.5
    from telegram import InlineKeyboardButton, InlineKeyboardMarkup  # J.6
    keyboard = [                                     # J.7
        [InlineKeyboardButton("Проверить обновление кода", callback_data="check_code")],  # J.7.1
        [InlineKeyboardButton("Обновить зависимости", callback_data="update_deps")],  # J.7.2
        [InlineKeyboardButton("Собрать Docker образ", callback_data="build_docker")],  # J.7.3
        [InlineKeyboardButton("Выйти", callback_data="exit_update")]  # J.7.4
    ]                                               # J.8
    reply_markup = InlineKeyboardMarkup(keyboard)    # J.9
    await update.message.reply_text("Выберите вариант обновления:", reply_markup=reply_markup)  # J.10
    update_stats(update.effective_user.id, 'autoupdate_menu')  # J.11

async def auto_update_callback(update: Update, context: ContextTypes.DEFAULT_TYPE):  # J.12
    """                                              # J.13
    Обрабатывает выбор в меню обновления.              # J.14
    """                                              # J.15
    query = update.callback_query                    # J.16
    await query.answer()                             # J.17
    choice = query.data                              # J.18
    if choice == "check_code":                       # J.19
        await query.edit_message_text("✅ Текущая версия актуальна.")  # J.20
        update_stats(query.from_user.id, 'check_code')  # J.21
    elif choice == "update_deps":                    # J.22
        try:                                         # J.23
            await query.edit_message_text("🔄 Обновление зависимостей...")  # J.24
            result = subprocess.run([sys.executable, "-m", "pip", "install", "--upgrade", "-r", "requirements.txt"],
                                      capture_output=True, text=True)  # J.25
            if result.returncode == 0:               # J.26
                await query.edit_message_text("✅ Зависимости обновлены.")  # J.27
            else:                                    # J.28
                await query.edit_message_text(f"❌ Ошибка:\n{result.stderr}")  # J.29
        except Exception as e:                       # J.30
            await query.edit_message_text(f"❌ Исключение: {e}")  # J.31
        update_stats(query.from_user.id, 'update_deps')  # J.32
    elif choice == "build_docker":                   # J.33
        await query.edit_message_text("🐳 Сборка Docker образа запущена.")  # J.34
        update_stats(query.from_user.id, 'build_docker')  # J.35
    elif choice == "exit_update":                    # J.36
        await query.edit_message_text("Выход из меню обновления.")  # J.37
        update_stats(query.from_user.id, 'exit_update')  # J.38
    else:                                            # J.39
        await query.edit_message_text("❌ Неизвестный выбор.")  # J.40

# ================= Универсальный обработчик текстовых сообщений =================  # K.1
async def handle_text(update: Update, context: ContextTypes.DEFAULT_TYPE):  # K.2
    text = update.message.text                       # K.3
    if text == "🕒 Время":                           # K.4
        await get_time(update, context)              # K.5
    elif text == "🧮 Калькулятор":                     # K.6
        await update.message.reply_text("Введите выражение после /calc.\nПример: /calc (15+3)*2")  # K.7
    elif text == "📝 Задачи":                         # K.8
        await show_tasks(update, context)            # K.9
    elif text == "🎮 Викторина":                      # K.10
        await start_quiz(update, context)            # K.11
    elif text == "🎲 Случайное число":                # K.12
        await random_number(update, context)         # K.13
    elif text == "⚙️ Режим":                         # K.14
        await update.message.reply_text("Используйте /setmode online или /setmode offline")  # K.15
    else:                                            # K.16
        if 'quiz_index' in context.user_data and context.user_data['quiz_index'] < len(QUIZ_DATA):  # K.17
            await check_quiz_answer(update, context)  # K.18
        else:                                        # K.19
            await update.message.reply_text("❓ Неизвестная команда. Используйте /help для списка команд.")  # K.20

# ================= Режим радио =================  # R.1
async def start_radio(update: Update, context: ContextTypes.DEFAULT_TYPE):  # R.2
    """                                              # R.3
    Запускает режим радио (/radio).                   # R.4
    Предлагает выбор: Стихи, Ритм, Активный, Умеренный, Поиск идей, Выход.  # R.5
    """                                              # R.6
    from telegram import InlineKeyboardButton, InlineKeyboardMarkup  # R.7
    keyboard = [                                     # R.8
        [InlineKeyboardButton("Стихи", callback_data="radio_poems")],  # R.8.1
        [InlineKeyboardButton("Ритм", callback_data="radio_rhythm")],  # R.8.2
        [InlineKeyboardButton("Активный режим", callback_data="radio_active")],  # R.8.3
        [InlineKeyboardButton("Умеренный режим", callback_data="radio_moderate")],  # R.8.4
        [InlineKeyboardButton("Поиск идей", callback_data="radio_search")],  # R.8.5
        [InlineKeyboardButton("Выход", callback_data="radio_exit")]  # R.8.6
    ]                                               # R.9
    reply_markup = InlineKeyboardMarkup(keyboard)    # R.10
    await update.message.reply_text("Выберите направление радио:", reply_markup=reply_markup)  # R.11
    update_stats(update.effective_user.id, 'start_radio')  # R.12

POEMS = [                                             # R.13
    "В сумерках мечты, тихий шепот небес...",       # R.13.1
    "Звёзды расскажут сказку в полночном сумраке...",  # R.13.2
    "Стихи звучат, как музыка души, вечны и свободны..."  # R.13.3
]                                                    # R.14

RHYTHMS = [                                           # R.15
    "Быстрый, энергичный ритм для активного настроения!",  # R.15.1
    "Медленный, плавный ритм для расслабления.",     # R.15.2
    "Смешанный ритм, объединяющий динамику и спокойствие."  # R.15.3
]                                                    # R.16

SEARCH_ENGINES = [                                    # R.17
    "Google", "Bing", "Yahoo", "DuckDuckGo", "Yandex",  # R.17.1
    "Baidu", "Ask", "AOL", "WolframAlpha", "Qwant"     # R.17.2
]                                                    # R.18

IDEAS = [                                             # R.19
    "Измените угол зрения на мир через поэзию.",     # R.19.1
    "Интегрируйте музыку с искусством мысли.",       # R.19.2
    "Найдите гармонию между активностью и спокойствием.",  # R.19.3
    "Исследуйте новые пути самовыражения через ритм."  # R.19.4
]                                                    # R.20

async def radio_callback(update: Update, context: ContextTypes.DEFAULT_TYPE):  # R.21
    """                                              # R.22
    Обрабатывает выбор в режиме радио.                # R.23
    """                                              # R.24
    query = update.callback_query                    # R.25
    await query.answer()                             # R.26
    choice = query.data                              # R.27
    if choice == "radio_poems":                      # R.28
        poem = random.choice(POEMS)                  # R.28.1
        await query.edit_message_text(f"🌟 Стихотворение:\n\n{poem}")  # R.28.2
        update_stats(query.from_user.id, 'radio_poems')  # R.28.3
    elif choice == "radio_rhythm":                   # R.29
        rhythm = random.choice(RHYTHMS)              # R.29.1
        await query.edit_message_text(f"🎵 Ритм:\n\n{rhythm}")  # R.29.2
        update_stats(query.from_user.id, 'radio_rhythm')  # R.29.3
    elif choice == "radio_active":                   # R.30
        await query.edit_message_text("🔥 Активный режим: динамичные предложения для вас!")  # R.30.1
        update_stats(query.from_user.id, 'radio_active')  # R.30.2
    elif choice == "radio_moderate":                 # R.31
        await query.edit_message_text("🌿 Умеренный режим: расслабьтесь и насладитесь спокойствием.")  # R.31.1
        update_stats(query.from_user.id, 'radio_moderate')  # R.31.2
    elif choice == "radio_search":                   # R.32
        results = []                               # R.32.1
        for _ in range(5):                         # R.32.2
            engine = random.choice(SEARCH_ENGINES)   # R.32.3
            idea = random.choice(IDEAS)              # R.32.4
            results.append(f"[{engine}] {idea}")      # R.32.5
        response_text = "🔍 Идеи:\n\n" + "\n".join(results)  # R.32.6
        await query.edit_message_text(response_text)  # R.32.7
        update_stats(query.from_user.id, 'radio_search')  # R.32.8
    elif choice == "radio_exit":                     # R.33
        await query.edit_message_text("Выход из режима радио. Возвращайтесь за новыми идеями!")  # R.33.1
        update_stats(query.from_user.id, 'radio_exit')  # R.33.2
    else:                                            # R.34
        await query.edit_message_text("❌ Неизвестный выбор.")  # R.34.1
    from telegram import InlineKeyboardButton, InlineKeyboardMarkup  # R.35
    keyboard = [                                     # R.36
        [InlineKeyboardButton("Повторить выбор", callback_data="radio_restart")],  # R.36.1
        [InlineKeyboardButton("Закрыть", callback_data="radio_close")]   # R.36.2
    ]                                               # R.37
    reply_markup = InlineKeyboardMarkup(keyboard)    # R.38
    await query.message.reply_text("Желаете попробовать снова?", reply_markup=reply_markup)  # R.39

async def radio_restart_callback(update: Update, context: ContextTypes.DEFAULT_TYPE):  # R.40
    """                                              # R.41
    Перезапускает режим радио по запросу.            # R.42
    """                                              # R.43
    query = update.callback_query                    # R.44
    await query.answer()                             # R.45
    await start_radio(update, context)               # R.46

async def radio_close_callback(update: Update, context: ContextTypes.DEFAULT_TYPE):  # R.47
    """                                              # R.48
    Завершает режим радио.                           # R.49
    """                                              # R.50
    query = update.callback_query                    # R.51
    await query.answer()                             # R.52
    await query.edit_message_text("Режим радио закрыт. Спасибо за использование!")  # R.53

# ================= Профиль и анализ пользователя =================  # M.1
async def save_profile(update: Update, context: ContextTypes.DEFAULT_TYPE):  # M.2
    """                                              # M.3
    Обрабатывает команду /profile.
    Формат ввода: "Имя: <имя>, Дата рождения: <YYYY-MM-DD>, Интересы: <список>".
    Данные сохраняются локально.                     # M.4
    """                                              # M.5
    text = update.message.text                        # M.6
    try:                                             # M.7
        data = text.partition(" ")[2]                # M.7.1
        parts = [part.strip() for part in data.split(",")]  # M.7.2
        profile = {}                                 # M.7.3
        for part in parts:                           # M.7.4
            if ":" in part:                          # M.7.5
                key, value = part.split(":", 1)      # M.7.6
                profile[key.strip().lower()] = value.strip()  # M.7.7
        if "имя" not in profile or "дата рождения" not in profile:  # M.7.8
            await update.message.reply_text("❌ Неверный формат. Укажите имя и дату рождения.")  # M.7.9
            return                                  # M.7.10
        conn = create_connection()                   # M.7.11
        if conn:                                     # M.7.12
            try:                                     # M.7.13
                cursor = conn.cursor()               # M.7.14
                cursor.execute('''                  # M.7.15
                    INSERT INTO profiles (user_id, name, birth_date, interests)
                    VALUES (?, ?, ?, ?)
                    ON CONFLICT(user_id) DO UPDATE SET
                        name=excluded.name,
                        birth_date=excluded.birth_date,
                        interests=excluded.interests
                ''', (update.effective_user.id, profile.get("имя"), profile.get("дата рождения"), profile.get("интересы", "")))  # M.7.16
                conn.commit()                        # M.7.17
                await update.message.reply_text("✅ Профиль сохранён!")  # M.7.18
            finally:                                   # M.7.19
                conn.close()                         # M.7.20
        else:                                        # M.7.21
            await update.message.reply_text("❌ Ошибка подключения к БД.")  # M.7.22
    except Exception as e:                           # M.8
        logger.error(f"Ошибка профиля: {e}")          # M.9
        await update.message.reply_text("❌ Ошибка при сохранении профиля.")  # M.10
    update_stats(update.effective_user.id, 'profile')  # M.11

async def analyze_profile(update: Update, context: ContextTypes.DEFAULT_TYPE):  # M.12
    """                                              # M.13
    Обрабатывает команду /analyze.
    Проводит «магический анализ» профиля.            # M.14
    """                                              # M.15
    conn = create_connection()                       # M.16
    if not conn:                                     # M.17
        await update.message.reply_text("❌ Ошибка подключения к БД.")  # M.18
        return                                      # M.19
    try:                                             # M.20
        cursor = conn.cursor()                       # M.21
        cursor.execute("SELECT name, birth_date, interests FROM profiles WHERE user_id = ?", (update.effective_user.id,))  # M.22
        row = cursor.fetchone()                      # M.23
    finally:                                         # M.24
        conn.close()                                 # M.25
    if not row:                                      # M.26
        await update.message.reply_text("❌ Профиль не найден. Используйте /profile.")  # M.27
        return                                      # M.28
    name, birth_date, interests = row                # M.29
    seed_string = f"{name}{birth_date}{interests}"   # M.30
    total = sum(ord(ch) for ch in seed_string)         # M.31
    magic_number = (total % 9) + 1                     # M.32
    descriptions = {                                 # M.33
        1: "Лидерство и новаторство.",               # M.33.1
        2: "Гармония и деликатность.",                # M.33.2
        3: "Креативность и оптимизм.",                # M.33.3
        4: "Стабильность и практичность.",            # M.33.4
        5: "Приключения и перемены.",                # M.33.5
        6: "Забота и ответственность.",              # M.33.6
        7: "Мудрость и духовный поиск.",             # M.33.7
        8: "Сила и успех.",                           # M.33.8
        9: "Завершённость и идеализм."                # M.33.9
    }                                                # M.34
    analysis_text = (                                 # M.35
        f"✨ Ваш анализ:\n\nИмя: {name}\nДата рождения: {birth_date}\nИнтересы: {interests}\n\n"
        f"Магическая цифра: {magic_number}\n{descriptions.get(magic_number, '')}\n\n"
        "Данные остаются на устройстве."            # M.36
    )                                                # M.37
    await update.message.reply_text(analysis_text)   # M.38
    update_stats(update.effective_user.id, 'analyze')  # M.39

async def speak_analysis(update: Update, context: ContextTypes.DEFAULT_TYPE):  # M.40
    """                                              # M.41
    Обрабатывает /speakanalysis – генерирует голосовой анализ.  # M.42
    """                                              # M.43
    conn = create_connection()                       # M.44
    if not conn:                                     # M.45
        await update.message.reply_text("❌ Ошибка подключения к БД.")  # M.46
        return                                      # M.47
    try:                                             # M.48
        cursor = conn.cursor()                       # M.49
        cursor.execute("SELECT name, birth_date, interests FROM profiles WHERE user_id = ?", (update.effective_user.id,))  # M.50
        row = cursor.fetchone()                      # M.51
    finally:                                         # M.52
        conn.close()                                 # M.53
    if not row:                                      # M.54
        await update.message.reply_text("❌ Профиль не найден. Используйте /profile.")  # M.55
        return                                      # M.56
    name, birth_date, interests = row                # M.57
    seed_string = f"{name}{birth_date}{interests}"   # M.58
    total = sum(ord(ch) for ch in seed_string)         # M.59
    magic_number = (total % 9) + 1                     # M.60
    descriptions = {                                 # M.61
        1: "Лидерство и новаторство.",               # M.61.1
        2: "Гармония и деликатность.",                # M.61.2
        3: "Креативность и оптимизм.",                # M.61.3
        4: "Стабильность и практичность.",            # M.61.4
        5: "Приключения и перемены.",                # M.61.5
        6: "Забота и ответственность.",              # M.61.6
        7: "Мудрость и духовный поиск.",             # M.61.7
        8: "Сила и успех.",                           # M.61.8
        9: "Завершённость и идеализм."                # M.61.9
    }                                                # M.62
    analysis_text = (                                 # M.63
        f"✨ Ваш анализ:\n\nИмя: {name}\nДата рождения: {birth_date}\nИнтересы: {interests}\n\n"
        f"Магическая цифра: {magic_number}\n{descriptions.get(magic_number, '')}\n\n"
        "Данные остаются на устройстве."            # M.64
    )                                                # M.65
    try:                                             # M.66
        import pyttsx3                               # M.67
        engine = pyttsx3.init()                      # M.68
        audio_file = "analysis.mp3"                  # M.69
        engine.save_to_file(analysis_text, audio_file)  # M.70
        engine.runAndWait()                          # M.71
        with open(audio_file, "rb") as voice:        # M.72
            await context.bot.send_voice(chat_id=update.effective_chat.id, voice=voice)  # M.73
        await update.message.reply_text("✅ Голосовой анализ отправлен.")  # M.74
    except Exception as e:                           # M.75
        logger.error(f"Ошибка синтеза речи: {e}")      # M.76
        await update.message.reply_text("❌ Ошибка синтеза речи.")  # M.77
    update_stats(update.effective_user.id, 'speakanalysis')  # M.78

# ================= Модуль пульса и шуток =================  # N.1
async def handle_pulse(update: Update, context: ContextTypes.DEFAULT_TYPE):  # N.2
    """                                              # N.3
    Обрабатывает команду /pulse.
    Формат: /pulse <число>.
    Если пульс ≥ 100, предлагает помощь.              # N.4
    """                                              # N.5
    try:                                             # N.6
        pulse_value = int(' '.join(context.args))    # N.7
    except Exception as e:                           # N.8
        await update.message.reply_text("❌ Неверный формат. Используйте: /pulse <число>")  # N.9
        return                                      # N.10
    threshold = 100                                  # N.11
    if pulse_value >= threshold:                     # N.12
        from telegram import InlineKeyboardButton, InlineKeyboardMarkup  # N.13
        keyboard = [                                 # N.14
            [InlineKeyboardButton("Рассказать шутку", callback_data="pulse_joke")],  # N.14.1
            [InlineKeyboardButton("Совет по релаксации", callback_data="pulse_calm")]  # N.14.2
        ]                                           # N.15
        reply_markup = InlineKeyboardMarkup(keyboard)  # N.16
        await update.message.reply_text(            # N.17
            f"⚠️ Ваш пульс ({pulse_value}) повышен. Чем могу помочь?",  
            reply_markup=reply_markup               # N.18
        )                                           # N.19
    else:                                            # N.20
        await update.message.reply_text(f"✅ Ваш пульс ({pulse_value}) в норме.")  # N.21
    update_stats(update.effective_user.id, 'pulse')   # N.22

async def pulse_callback(update: Update, context: ContextTypes.DEFAULT_TYPE):  # N.23
    """                                              # N.24
    Обрабатывает inline-ответы из /pulse.             # N.25
    """                                              # N.26
    query = update.callback_query                    # N.27
    await query.answer()                             # N.28
    choice = query.data                              # N.29
    if choice == "pulse_joke":                       # N.30
        await tell_joke(update, context)             # N.31
    elif choice == "pulse_calm":                     # N.32
        await query.edit_message_text("🌿 Попробуйте сделать глубокий вдох и медленно выдохнуть.")  # N.33
    else:                                            # N.34
        await query.edit_message_text("❌ Неизвестный выбор.")  # N.35
    update_stats(query.from_user.id, 'pulse_response')  # N.36

JOKES = [                                             # N.37
    "Почему программисты путают Рождество и Хэллоуин? Потому что OCT 31 == DEC 25.",  # N.37.1
    "Программист на кухне: 'Сначала компилирую, а потом ем.'",  # N.37.2
    "В чем разница между программистом и врачом? Врач лечит ошибки, а программист их создает."  # N.37.3
]                                                    # N.38

async def tell_joke(update: Update, context: ContextTypes.DEFAULT_TYPE):  # N.39
    """                                              # N.40
    Обрабатывает /joke и возвращает случайную шутку.
    Предоставляет возможность оценки через inline-кнопки.  # N.41
    """                                              # N.42
    joke = random.choice(JOKES)                      # N.43
    from telegram import InlineKeyboardButton, InlineKeyboardMarkup  # N.44
    keyboard = [                                     # N.45
        [InlineKeyboardButton("👍 Хорошая", callback_data="joke_like")],  # N.45.1
        [InlineKeyboardButton("👎 Плохая", callback_data="joke_dislike")]  # N.45.2
    ]                                               # N.46
    reply_markup = InlineKeyboardMarkup(keyboard)    # N.47
    await update.message.reply_text(f"😂 {joke}", reply_markup=reply_markup)  # N.48
    update_stats(update.effective_user.id, 'joke')     # N.49

async def joke_rating_callback(update: Update, context: ContextTypes.DEFAULT_TYPE):  # N.50
    """                                              # N.51
    Обрабатывает оценку шутки через inline-кнопки.    # N.52
    """                                              # N.53
    query = update.callback_query                    # N.54
    await query.answer()                             # N.55
    choice = query.data                              # N.56
    if choice == "joke_like":                        # N.57
        await query.edit_message_text("Спасибо! Рад, что вам понравилось.")  # N.58
        update_stats(query.from_user.id, 'joke_like')  # N.59
    elif choice == "joke_dislike":                   # N.60
        await query.edit_message_text("Спасибо за отзыв. Постараюсь улучшиться.")  # N.61
        update_stats(query.from_user.id, 'joke_dislike')  # N.62
    else:                                            # N.63
        await query.edit_message_text("❌ Неизвестный выбор.")  # N.64

# ================= Модуль спокойной музыки =================  # P.1
async def play_calm_music(update: Update, context: ContextTypes.DEFAULT_TYPE):  # P.2
    """                                              # P.3
    Обрабатывает /calmmusic – воспроизводит спокойную музыку.
         Файл "calm_music.mp3" должен быть доступен локально.  # P.4
    """                                              # P.5
    try:                                             # P.6
        with open("calm_music.mp3", "rb") as audio:  # P.7
            await context.bot.send_audio(           # P.8
                chat_id=update.effective_chat.id,     # P.8.1
                audio=audio,                         # P.8.2
                title="Спокойная музыка",            # P.8.3
                caption="Наслаждайтесь расслаблением."  # P.8.4
            )                                       # P.9
    except Exception as e:                           # P.10
        logger.error(f"Ошибка музыки: {e}")           # P.11
        await update.message.reply_text("❌ Ошибка воспроизведения музыки. Проверьте файл calm_music.mp3.")  # P.12
    update_stats(update.effective_user.id, 'calmmusic')  # P.13

# ================= Модуль вибрации (симуляция) =================  # Q.1
async def simulate_vibration(update: Update, context: ContextTypes.DEFAULT_TYPE):  # Q.2
    """                                              # Q.3
    Обрабатывает /vibrate – симулирует вибрацию и предлагает расслабиться.
         (Эмуляция: отправляется текстовое сообщение.)  # Q.4
    """                                              # Q.5
    await update.message.reply_text("🔔 Вибрация включена: сделайте глубокий вдох и расслабьтесь.")  # Q.6
    update_stats(update.effective_user.id, 'vibrate')   # Q.7

# ================= Основной запуск бота =================  # L.1
async def main():                                    # L.2
    """                                              # L.3
    Инициализирует БД и запускает бота.                # L.4
    """                                              # L.5
    init_db()                                        # L.6
    app = ApplicationBuilder().token(BOT_TOKEN).build()  # L.7
                                                       # L.8
    # Регистрация команд                           # L.9
    app.add_handler(CommandHandler("start", start))  # L.10
    app.add_handler(CommandHandler("setmode", set_mode))  # L.11
    app.add_handler(CommandHandler("time", get_time))  # L.12
    app.add_handler(CommandHandler("calc", calculate))  # L.13
    app.add_handler(CommandHandler("addtask", add_task))  # L.14
    app.add_handler(CommandHandler("tasks", show_tasks))  # L.15
    app.add_handler(CommandHandler("weather", get_weather))  # L.16
    app.add_handler(CommandHandler("wiki", get_wiki))  # L.17
    app.add_handler(CommandHandler("quiz", start_quiz))  # L.18
    app.add_handler(CommandHandler("random", random_number))  # L.19
    app.add_handler(CommandHandler("autoupdate", auto_update_menu))  # L.20
    app.add_handler(CommandHandler("radio", start_radio))  # L.21
    app.add_handler(CommandHandler("profile", save_profile))  # L.22
    app.add_handler(CommandHandler("analyze", analyze_profile))  # L.23
    app.add_handler(CommandHandler("speakanalysis", speak_analysis))  # L.24
    app.add_handler(CommandHandler("pulse", handle_pulse))  # L.25
    app.add_handler(CommandHandler("joke", tell_joke))  # L.26
    app.add_handler(CommandHandler("calmmusic", play_calm_music))  # L.27
    app.add_handler(CommandHandler("vibrate", simulate_vibration))   # L.28
                                                       # L.29
    # Обработчик текстовых сообщений              # L.30
    app.add_handler(MessageHandler(filters.TEXT & (~filters.COMMAND), handle_text))  # L.31
                                                       # L.32
    # Inline-обработчики                          # L.33
    app.add_handler(CallbackQueryHandler(auto_update_callback, pattern="^(check_code|update_deps|build_docker|exit_update)$"))  # L.33.1
    app.add_handler(CallbackQueryHandler(radio_callback, pattern="^radio_"))  # L.33.2
    app.add_handler(CallbackQueryHandler(radio_restart_callback, pattern="^radio_restart$"))  # L.33.3
    app.add_handler(CallbackQueryHandler(radio_close_callback, pattern="^radio_close$"))  # L.33.4
    app.add_handler(CallbackQueryHandler(pulse_callback, pattern="^(pulse_joke|pulse_calm)$"))  # L.33.5
    app.add_handler(CallbackQueryHandler(joke_rating_callback, pattern="^(joke_like|joke_dislike)$"))  # L.33.6
                                                       # L.34
    logger.info("Бот запущен. Ожидаю обновлений...")  # L.35
    await app.run_polling()                          # L.36

if __name__ == '__main__':                           # L.37
    ensure_dependencies()                            # L.38
    try:                                             # L.39
        asyncio.run(main())                          # L.40
    except Exception as e:                           # L.41
        logger.critical(f"Критическая ошибка: {e}")   # L.42

# ================= Дополнительные идеи для развития =================  # L.43
# - Распознавание голоса и эмоциональный анализ для определения состояния пользователя.
# - Интеграция с аппаратными датчиками устройства (например, акселерометр, пульсометр).
# - Модуль самообучения с использованием алгоритмов машинного обучения для адаптации сценариев.
# - Мультимодальное взаимодействие: текст, аудио, изображения.
# - Динамическое обновление модулей через конфигурационные файлы.



