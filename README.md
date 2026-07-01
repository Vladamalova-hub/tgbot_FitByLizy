# tgbot_FitByLizy
"""
Telegram бот для продажи доступа в закрытый канал
С обязательным сбором ФИО и email, отправкой чека в ЮKassa
Деплой: Render.com
"""

import asyncio
import logging
import json
import os
import csv
from io import StringIO
from datetime import datetime, timedelta
from typing import Dict, List

from aiogram import Bot, Dispatcher, types
from aiogram.filters import Command
from aiogram.types import InlineKeyboardMarkup, InlineKeyboardButton
from aiogram import F
from aiohttp import web

# ЮKassa
from yookassa import Configuration, Payment, Receipt

# ================= НАСТРОЙКИ =================
BOT_TOKEN = os.getenv("BOT_TOKEN")
CHANNEL_ID = os.getenv("CHANNEL_ID")
ADMIN_IDS = [int(x.strip()) for x in os.getenv("ADMIN_IDS", "").split(",") if x.strip()]

YU_KASSA_SHOP_ID = os.getenv("YU_KASSA_SHOP_ID")
YU_KASSA_SECRET_KEY = os.getenv("YU_KASSA_SECRET_KEY")

OFFER_URL = os.getenv("OFFER_URL", "https://example.com/oferta")
PRIVACY_URL = os.getenv("PRIVACY_URL", "https://example.com/privacy")
CONSENT_URL = os.getenv("CONSENT_URL", "https://example.com/consent")

# ================= ТАРИФЫ =================
TARIFFS = {
    "1": {"months": 1, "price": 2190, "name": "1 месяц", "desc": "🔹 1 месяц — 2 190 ₽"},
    "2": {"months": 2, "price": 3790, "name": "2 месяца", "desc": "🔸 2 месяца — 3 790 ₽"},
    "3": {"months": 3, "price": 5490, "name": "3 месяца", "desc": "🔹 3 месяца — 5 490 ₽"}
}

# ================= ЛОГИРОВАНИЕ =================
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s"
)
logger = logging.getLogger(__name__)

if YU_KASSA_SHOP_ID and YU_KASSA_SECRET_KEY:
    Configuration.account_id = YU_KASSA_SHOP_ID
    Configuration.secret_key = YU_KASSA_SECRET_KEY

# ================= БАЗА ДАННЫХ =================
class Database:
    def __init__(self, filename="users.json"):
        self.filename = filename
    
    async def get_users(self) -> List[Dict]:
        try:
            with open(self.filename, "r", encoding="utf-8") as f:
                return json.load(f)
        except (FileNotFoundError, json.JSONDecodeError):
            return []
    
    async def save_users(self, users):
        with open(self.filename, "w", encoding="utf-8") as f:
            json.dump(users, f, ensure_ascii=False, indent=2)
    
    async def add_user(self, user: Dict):
        users = await self.get_users()
        users.append(user)
        await self.save_users(users)
        logger.info(f"Пользователь {user['user_id']} добавлен")
    
    async def update_user(self, user_id: int, **kwargs):
        users = await self.get_users()
        for u in users:
            if u["user_id"] == user_id:
                u.update(kwargs)
        await self.save_users(users)
    
    async def get_active_users(self) -> List[Dict]:
        users = await self.get_users()
        today = datetime.now().date()
        active = []
        for u in users:
            if u.get("status") == "active":
                try:
                    end = datetime.strptime(u["access_end"], "%Y-%m-%d").date()
                    if end >= today:
                        active.append(u)
                except:
                    pass
        return active
    
    async def get_expired_users(self) -> List[Dict]:
        users = await self.get_users()
        today = datetime.now().date()
        expired = []
        for u in users:
            if u.get("status") == "active":
                try:
                    end = datetime.strptime(u["access_end"], "%Y-%m-%d").date()
                    if end < today:
                        expired.append(u)
                except:
                    pass
        return expired
    
    async def get_users_to_notify(self, days_before: int = 3) -> List[Dict]:
        users = await self.get_users()
        today = datetime.now().date()
        to_notify = []
        for u in users:
            if u.get("status") != "active":
                continue
            try:
                end = datetime.strptime(u["access_end"], "%Y-%m-%d").date()
                days_left = (end - today).days
                if days_left == days_before and u.get("last_notification") != str(today):
                    to_notify.append(u)
            except:
                pass
        return to_notify

db = Database()

# ================= КЛАВИАТУРЫ =================
def get_main_menu_keyboard():
    kb = InlineKeyboardMarkup(inline_keyboard=[
        [InlineKeyboardButton(text="📖 О курсе", callback_data="about")],
        [InlineKeyboardButton(text="💰 Тарифы", callback_data="tariffs")],
        [InlineKeyboardButton(text="📜 Документы", callback_data="docs")],
        [InlineKeyboardButton(text="⭐️ Оставить отзыв", callback_data="leave_review")],
        [InlineKeyboardButton(text="📞 Написать эксперту", callback_data="contact")]
    ])
    return kb

def get_back_to_menu_keyboard():
    kb = InlineKeyboardMarkup(inline_keyboard=[
        [InlineKeyboardButton(text="🔙 Вернуться в меню", callback_data="back_to_menu")]
    ])
    return kb

def get_tariff_keyboard():
    kb = []
    for key, t in TARIFFS.items():
        kb.append([InlineKeyboardButton(text=t["desc"], callback_data=f"tariff_{key}")])
    kb.append([InlineKeyboardButton(text="🔙 Вернуться в меню", callback_data="back_to_menu")])
    return InlineKeyboardMarkup(inline_keyboard=kb)

def get_docs_keyboard():
    kb = [
        [InlineKeyboardButton(text="📄 Публичная оферта", url=OFFER_URL)],
        [InlineKeyboardButton(text="🔒 Политика конфиденциальности", url=PRIVACY_URL)],
        [InlineKeyboardButton(text="✅ Согласие на обработку ПДн", url=CONSENT_URL)],
        [InlineKeyboardButton(text="🔙 Вернуться в меню", callback_data="back_to_menu")]
    ]
    return InlineKeyboardMarkup(inline_keyboard=kb)

# ================= ВСПОМОГАТЕЛЬНЫЕ ФУНКЦИИ =================
def is_valid_email(email: str) -> bool:
    return "@" in email and "." in email and len(email) > 5

def is_valid_name(name: str) -> bool:
    return len(name.strip()) >= 2

# ================= ИНИЦИАЛИЗАЦИЯ БОТА =================
bot = Bot(token=BOT_TOKEN)
dp = Dispatcher()

# Временное хранилище
temp_user_data = {}

# ================= ОТПРАВКА ЧЕКА =================
async def send_receipt(payment_id: str, email: str, full_name: str, amount: str, description: str):
    """Отправляет чек в ЮKassa после успешной оплаты"""
    try:
        receipt = Receipt.create({
            "customer": {
                "email": email,
                "full_name": full_name
            },
            "type": "payment",
            "payment_id": payment_id,
            "send": True,
            "items": [
                {
                    "description": description,
                    "quantity": "1.00",
                    "amount": {
                        "value": amount,
                        "currency": "RUB"
                    },
                    "vat_code": 1,
                    "payment_mode": "full_payment",
                    "payment_subject": "service"
                }
            ],
            "tax_system_code": 1
        })
        logger.info(f"Чек для {email} успешно отправлен")
        return True
    except Exception as e:
        logger.error(f"Ошибка при отправке чека: {e}")
        return False

# ================= ОБРАБОТЧИКИ КОМАНД =================

@dp.message(Command("start"))
async def cmd_start(message: types.Message):
    text = (
        "🫶🏻 Свобода движения начинается здесь.\n\n"
        "Вы устали от:\n"
        "🚩 скованности в шее и спине к вечеру\n"
        "🚩 хруста и щелчков в суставах\n"
        "🚩 нехватки дыхания при обычной ходьбе\n"
        "🚩 «ватного» пресса и боли в пояснице\n\n"
        "👋🏻 Я — Лиза, эксперт по движению.\n"
        "В закрытом Telegram-канале разбираю суставы, дыхание и кор по полочкам. "
        "Без магии, только механика тела.\n\n"
        "Перед доступом — пара минут на документы:\n"
        f"📜 [Публичная оферта]({OFFER_URL})\n"
        f"🔒 [Политика конфиденциальности]({PRIVACY_URL})\n"
        f"✅ [Согласие на обработку ПДн]({CONSENT_URL})\n\n"
        "Нажимая кнопку «Продолжить», вы подтверждаете согласие с условиями."
    )
    
    keyboard = InlineKeyboardMarkup(inline_keyboard=[
        [InlineKeyboardButton(text="✅ Продолжить", callback_data="continue_to_value")]
    ])
    
    await message.answer(text, parse_mode="Markdown", reply_markup=keyboard)


@dp.message(Command("stats"))
async def cmd_stats(message: types.Message):
    if message.from_user.id not in ADMIN_IDS:
        await message.answer(f"❌ У вас нет прав. Ваш ID: {message.from_user.id}")
        return
    
    users = await db.get_users()
    active = await db.get_active_users()
    expired = await db.get_expired_users()
    
    await message.answer(
        f"📊 *Статистика*\n\n"
        f"📦 Всего: {len(users)}\n"
        f"✅ Активных: {len(active)}\n"
        f"❌ Истекло: {len(expired)}",
        parse_mode="Markdown"
    )


@dp.message(Command("users"))
async def cmd_users(message: types.Message):
    if message.from_user.id not in ADMIN_IDS:
        await message.answer("❌ У вас нет прав")
        return
    
    users = await db.get_users()
    if not users:
        await message.answer("📭 Пока нет пользователей")
        return
    
    text = "📋 *Последние 10 пользователей:*\n\n"
    for u in users[-10:]:
        status_emoji = "✅" if u.get("status") == "active" else "❌"
        text += f"{status_emoji} {u.get('full_name', '—')} — {u.get('tariff_months', '?')} мес — до {u.get('access_end', '—')}\n"
    
    await message.answer(text, parse_mode="Markdown")


@dp.message(Command("export"))
async def cmd_export(message: types.Message):
    if message.from_user.id not in ADMIN_IDS:
        await message.answer("❌ У вас нет прав")
        return
    
    users = await db.get_users()
    if not users:
        await message.answer("📭 База данных пуста")
        return
    
    output = StringIO()
    writer = csv.writer(output)
    writer.writerow(["user_id", "username", "full_name", "email", "tariff_months", "amount", "payment_date", "access_end", "status"])
    
    for u in users:
        writer.writerow([
            u.get("user_id", ""),
            u.get("username", ""),
            u.get("full_name", ""),
            u.get("email", ""),
            u.get("tariff_months", ""),
            u.get("amount", ""),
            u.get("payment_date", ""),
            u.get("access_end", ""),
            u.get("status", "")
        ])
    
    filename = f"users_export_{datetime.now().strftime('%Y%m%d_%H%M%S')}.csv"
    await message.answer_document(
        types.BufferedInputFile(output.getvalue().encode("utf-8"), filename=filename),
        caption=f"📊 Экспорт данных\n👥 Всего: {len(users)}"
    )


@dp.message(Command("cleanup_by_date"))
async def cmd_cleanup_by_date(message: types.Message):
    if message.from_user.id not in ADMIN_IDS:
        await message.answer("❌ У вас нет прав")
        return
    
    parts = message.text.split()
    if len(parts) < 2:
        await message.answer("📝 Формат: `/cleanup_by_date ГГГГ-ММ-ДД`", parse_mode="Markdown")
        return
    
    try:
        date_limit = datetime.strptime(parts[1], "%Y-%m-%d").date()
    except:
        await message.answer("❌ Неверный формат даты. Используйте: ГГГГ-ММ-ДД")
        return
    
    users = await db.get_users()
    removed = 0
    for user in users:
        if user.get("status") != "active":
            continue
        try:
            end_date = datetime.strptime(user["access_end"], "%Y-%m-%d").date()
            if end_date <= date_limit:
                await bot.ban_chat_member(CHANNEL_ID, int(user["user_id"]))
                await bot.unban_chat_member(CHANNEL_ID, int(user["user_id"]))
                await db.update_user(int(user["user_id"]), status="expired")
                removed += 1
        except:
            pass
    
    await message.answer(f"✅ Удалено {removed} пользователей с доступом до {date_limit}")


@dp.message(Command("add_user"))
async def cmd_add_user(message: types.Message):
    """Добавить пользователя с сегодняшней даты: /add_user user_id месяцев email ФИО"""
    if message.from_user.id not in ADMIN_IDS:
        await message.answer("❌ У вас нет прав")
        return
    
    parts = message.text.split()
    if len(parts) < 5:
        await message.answer(
            "📝 **Формат команды:**\n"
            "`/add_user user_id месяцев email ФИО`\n\n"
            "Пример: `/add_user 123456789 1 anna@mail.ru Иванова Анна`",
            parse_mode="Markdown"
        )
        return
    
    try:
        user_id = int(parts[1])
        months = int(parts[2])
        email = parts[3]
        full_name = " ".join(parts[4:])
    except:
        await message.answer("❌ Ошибка в данных")
        return
    
    # Дата окончания = сегодня + месяцы
    access_end = datetime.now() + timedelta(days=months * 30)
    access_end_str = access_end.strftime("%Y-%m-%d")
    
    user_data = {
        "user_id": user_id,
        "username": "",
        "full_name": full_name,
        "email": email,
        "tariff_months": months,
        "amount": 0,
        "payment_date": datetime.now().strftime("%Y-%m-%d"),
        "access_end": access_end_str,
        "status": "active",
        "last_notification": "",
        "channel_joined": "no",
        "payment_id": f"manual_{datetime.now().timestamp()}"
    }
    await db.add_user(user_data)
    await message.answer(f"✅ Пользователь {full_name} добавлен. Доступ до {access_end_str}")


@dp.message(Command("add_user_date"))
async def cmd_add_user_date(message: types.Message):
    """Добавить пользователя с указанной даты: /add_user_date user_id месяцев ГГГГ-ММ-ДД email ФИО"""
    if message.from_user.id not in ADMIN_IDS:
        await message.answer("❌ У вас нет прав")
        return
    
    parts = message.text.split()
    if len(parts) < 6:
        await message.answer(
            "📝 **Формат команды:**\n"
            "`/add_user_date user_id месяцев ГГГГ-ММ-ДД email ФИО`\n\n"
            "Пример: `/add_user_date 123456789 1 2026-06-01 anna@mail.ru Иванова Анна`\n\n"
            "⚠️ Дата начала подписки в формате: ГГГГ-ММ-ДД",
            parse_mode="Markdown"
        )
        return
    
    try:
        user_id = int(parts[1])
        months = int(parts[2])
        start_date = datetime.strptime(parts[3], "%Y-%m-%d").date()
        email = parts[4]
        full_name = " ".join(parts[5:])
    except ValueError:
        await message.answer("❌ Ошибка в данных. Проверьте формат даты: ГГГГ-ММ-ДД")
        return
    
    # Дата окончания = указанная дата начала + месяцы
    access_end = start_date + timedelta(days=months * 30)
    access_end_str = access_end.strftime("%Y-%m-%d")
    start_date_str = start_date.strftime("%Y-%m-%d")
    
    user_data = {
        "user_id": user_id,
        "username": "",
        "full_name": full_name,
        "email": email,
        "tariff_months": months,
        "amount": 0,
        "payment_date": start_date_str,
        "access_end": access_end_str,
        "status": "active",
        "last_notification": "",
        "channel_joined": "no",
        "payment_id": f"manual_{datetime.now().timestamp()}"
    }
    await db.add_user(user_data)
    await message.answer(f"✅ Пользователь {full_name} добавлен. Период: {start_date_str} — {access_end_str}")


@dp.message(Command("extend"))
async def cmd_extend(message: types.Message):
    if message.from_user.id not in ADMIN_IDS:
        await message.answer("❌ У вас нет прав")
        return
    
    parts = message.text.split()
    if len(parts) < 3:
        await message.answer("📝 Формат: `/extend user_id месяцы`", parse_mode="Markdown")
        return
    
    try:
        user_id = int(parts[1])
        extra_months = int(parts[2])
    except:
        await message.answer("❌ Ошибка в данных")
        return
    
    users = await db.get_users()
    for u in users:
        if u["user_id"] == user_id:
            old_end = datetime.strptime(u["access_end"], "%Y-%m-%d").date()
            new_end = old_end + timedelta(days=extra_months * 30)
            await db.update_user(user_id, access_end=new_end.strftime("%Y-%m-%d"), status="active")
            await message.answer(f"✅ Подписка продлена до {new_end.strftime('%Y-%m-%d')}")
            return
    
    await message.answer(f"❌ Пользователь {user_id} не найден")


@dp.message(Command("help_admin"))
async def cmd_help_admin(message: types.Message):
    if message.from_user.id not in ADMIN_IDS:
        await message.answer("❌ У вас нет прав")
        return
    
    text = (
        "📚 *Команды администратора:*\n\n"
        "📊 `/stats` — статистика\n"
        "👥 `/users` — список пользователей\n"
        "📥 `/export` — выгрузить всех в CSV\n"
        "🗑 `/cleanup_by_date ГГГГ-ММ-ДД` — удалить истекших\n"
        "➕ `/add_user user_id месяцев email ФИО` — добавить с СЕГОДНЯШНЕЙ даты\n"
        "📅 `/add_user_date user_id месяцев ГГГГ-ММ-ДД email ФИО` — добавить с УКАЗАННОЙ даты\n"
        "⏰ `/extend user_id месяцы` — продлить подписку\n"
        "❓ `/help_admin` — эта справка"
    )
    await message.answer(text, parse_mode="Markdown")


@dp.message(Command("check_now"))
async def cmd_check_now(message: types.Message):
    """Принудительная проверка подписок (только админ)"""
    if message.from_user.id not in ADMIN_IDS:
        await message.answer("❌ У вас нет прав")
        return
    
    await message.answer("🔄 Проверка подписок запущена...")
    await check_subscriptions_force()
    await message.answer("✅ Проверка завершена. Уведомления отправлены (если были).")

# ================= ОБРАБОТЧИКИ КНОПОК И ВВОДА =================

@dp.callback_query(F.data == "continue_to_value")
async def callback_continue(callback: types.CallbackQuery):
    text = (
        "🎯 Вот что ты получишь в закрытом канале:\n\n"
        "📹 **2 живые онлайн-тренировки в месяц**\n"
        "   — разбираем движение в реальном времени\n"
        "   — отвечаю на вопросы, поправляю технику\n\n"
        "📁 **Готовая библиотека тренировок 24/7:**\n"
        "   • мобильность суставов — убираем хруст и скованность\n"
        "   • дыхательные практики — глубина, спокойствие, энергия\n"
        "   • мышцы кора — убираем боль в пояснице\n"
        "   • полноценные тренировки — для тонуса без травм\n\n"
        "🧠 Ты перестанешь гадать, почему болит спина или шея.\n"
        "   Получишь систему, а не разовые упражнения.\n\n"
        "✨ **Результат через 3-4 недели:**\n"
        "   — свободная шея и плечи\n"
        "   — глубокое дыхание без усилий\n"
        "   — сильный кор без боли в пояснице\n"
        "   — уверенность в каждом движении\n\n"
        "🔐 Это закрытый канал. Без воды, без рекламы. Только практика.\n\n"
        "👇 **Выберите действие в меню ниже:**"
    )
    await callback.message.edit_text(text, parse_mode="Markdown", reply_markup=get_main_menu_keyboard())
    await callback.answer()


@dp.callback_query(F.data == "back_to_menu")
async def callback_back_to_menu(callback: types.CallbackQuery):
    text = "🔹 **Главное меню**\n\nВыберите интересующий раздел:"
    await callback.message.edit_text(text, parse_mode="Markdown", reply_markup=get_main_menu_keyboard())
    await callback.answer()


@dp.callback_query(F.data == "about")
async def callback_about(callback: types.CallbackQuery):
    text = (
        "📌 **Что вас ждёт в закрытом канале:**\n\n"
        "✅ 2 тренировки в месяц в прямом эфире\n"
        "✅ Библиотека готовых записей 24/7\n"
        "✅ Комплексы на мобильность суставов\n"
        "✅ Дыхательные практики\n"
        "✅ Тренировки на мышцы кора\n"
        "✅ Общие тренировки для тонуса\n"
        "✅ Закрытый чат участников\n\n"
        "Все материалы остаются в канале — можно заниматься в удобном темпе."
    )
    await callback.message.answer(text, parse_mode="Markdown", reply_markup=get_back_to_menu_keyboard())
    await callback.answer()


@dp.callback_query(F.data == "tariffs")
async def callback_tariffs(callback: types.CallbackQuery):
    text = (
        "💰 **Стоимость доступа в закрытый канал:**\n\n"
        "🔹 1 месяц — 2 190 ₽\n"
        "🔸 2 месяца — 3 790 ₽\n"
        "🔹 3 месяца — 5 490 ₽\n\n"
        "⚠️ **ВАЖНО:** В следующем месяце цены вырастут.\n"
        "Эта цена — для первых участников. Такой стоимости больше не будет.\n\n"
        "Содержимое доступа одинаковое. Чем дольше, тем выгоднее.\n\n"
        "👇 **Выберите тариф:**"
    )
    await callback.message.edit_text(text, parse_mode="Markdown", reply_markup=get_tariff_keyboard())
    await callback.answer()


@dp.callback_query(F.data == "docs")
async def callback_docs(callback: types.CallbackQuery):
    text = (
        "📜 **Все документы:**\n\n"
        f"🔹 [Публичная оферта]({OFFER_URL})\n"
        f"🔒 [Политика конфиденциальности]({PRIVACY_URL})\n"
        f"✅ [Согласие на обработку ПДн]({CONSENT_URL})"
    )
    await callback.message.answer(text, parse_mode="Markdown", reply_markup=get_docs_keyboard())
    await callback.answer()


@dp.callback_query(F.data == "leave_review")
async def leave_review(callback: types.CallbackQuery):
    temp_user_data[callback.from_user.id] = {"step": "awaiting_review"}
    await callback.message.answer(
        "📝 *Пожалуйста, напишите ваш отзыв.*\n\n"
        "Расскажите, что вам понравилось, какие изменения вы заметили, или просто поделитесь впечатлениями.\n\n"
        "Вы можете прислать текстовое сообщение.",
        parse_mode="Markdown"
    )
    await callback.answer()


@dp.callback_query(F.data == "contact")
async def callback_contact(callback: types.CallbackQuery):
    text = (
        "📞 **Связаться с экспертом:**\n\n"
        "Напишите мне в личные сообщения:\n"
        "@lizka72\n\n"
        "Я отвечу в течение дня. Все вопросы по движению, суставам и тренировкам — приветствуются! 🤍"
    )
    await callback.message.answer(text, parse_mode="Markdown", reply_markup=get_back_to_menu_keyboard())
    await callback.answer()


@dp.callback_query(F.data.startswith("tariff_"))
async def callback_tariff_selected(callback: types.CallbackQuery):
    tariff_key = callback.data.split("_")[1]
    user_id = callback.from_user.id
    
    temp_user_data[user_id] = {"tariff_key": tariff_key, "step": "name"}
    
    await callback.message.answer(
        "📝 **Для оформления доступа укажите ваши Фамилию и Имя:**\n\n"
        "Пример: *Иванова Анна*",
        parse_mode="Markdown"
    )
    await callback.answer()


@dp.callback_query(F.data.startswith("check_"))
async def callback_check_payment(callback: types.CallbackQuery):
    parts = callback.data.split("_")
    tariff_key = parts[1]
    payment_id = parts[2]
    tariff = TARIFFS[tariff_key]
    user_id = callback.from_user.id
    
    try:
        payment = Payment.find_one(payment_id)
        if payment.status != "succeeded":
            await callback.answer("Оплата ещё не прошла", show_alert=True)
            return
        
        users = await db.get_users()
        for u in users:
            if u.get("payment_id") == payment_id:
                await callback.answer("Доступ уже выдан", show_alert=True)
                return
        
        metadata = payment.metadata
        full_name = metadata.get("full_name", callback.from_user.full_name)
        email = metadata.get("email", "")
        
    except Exception as e:
        logger.error(f"Ошибка проверки: {e}")
        await callback.answer("Ошибка проверки", show_alert=True)
        return
    
    await grant_access(user_id, tariff, payment_id, full_name, email)
    
    # Отправляем чек
    await send_receipt(
        payment_id=payment_id,
        email=email,
        full_name=full_name,
        amount=str(tariff["price"]),
        description=f"Доступ в закрытый канал — {tariff['name']}"
    )
    
    await callback.answer()


@dp.message()
async def handle_text_input(message: types.Message):
    """Обработка ввода ФИО, email и отзывов"""
    user_id = message.from_user.id
    
    # Обработка отзыва
    if user_id in temp_user_data and temp_user_data[user_id].get("step") == "awaiting_review":
        admin_id = ADMIN_IDS[0] if ADMIN_IDS else None
        if admin_id:
            await bot.send_message(
                admin_id,
                f"⭐️ *Новый отзыв!*\n\n"
                f"👤 От: {message.from_user.full_name}\n"
                f"🆔 ID: {user_id}\n"
                f"📝 Текст: {message.text}",
                parse_mode="Markdown"
            )
        del temp_user_data[user_id]
        await message.answer(
            "🙏 *Спасибо за ваш отзыв!*\n\n"
            "Для меня это очень ценно. Если захотите что-то добавить или у вас будут вопросы — я всегда на связи 🤍",
            parse_mode="Markdown"
        )
        return
    
    # Обработка оплаты (ФИО и email)
    if user_id not in temp_user_data:
        return
    
    step = temp_user_data[user_id].get("step")
    tariff_key = temp_user_data[user_id].get("tariff_key")
    tariff = TARIFFS.get(tariff_key)
    
    if step == "name":
        name = message.text.strip()
        if not is_valid_name(name):
            await message.answer("❌ Укажите настоящие Фамилию и Имя. Пример: *Иванова Анна*", parse_mode="Markdown")
            return
        
        temp_user_data[user_id]["full_name"] = name
        temp_user_data[user_id]["step"] = "email"
        
        await message.answer(
            "📧 **Укажите ваш email:**\n\n"
            "На него придёт чек об оплате.\n"
            "Пример: *anna@example.com*",
            parse_mode="Markdown"
        )
        return
    
    elif step == "email":
        email = message.text.strip().lower()
        if not is_valid_email(email):
            await message.answer("❌ Укажите корректный email. Пример: *anna@example.com*", parse_mode="Markdown")
            return
        
        full_name = temp_user_data[user_id].get("full_name")
        del temp_user_data[user_id]
        
        if not tariff:
            await message.answer("❌ Ошибка. Начните заново: /start")
            return
        
        if not YU_KASSA_SHOP_ID or not YU_KASSA_SECRET_KEY:
            await message.answer(
                "❌ Оплата временно недоступна. Напишите эксперту.",
                reply_markup=get_back_to_menu_keyboard()
            )
            return
        
        try:
            payment = Payment.create({
                "amount": {"value": str(tariff["price"]), "currency": "RUB"},
                "payment_method_data": {"type": "bank_card"},
                "confirmation": {"type": "redirect", "return_url": f"https://t.me/{(await bot.get_me()).username}"},
                "description": f"Доступ в закрытый канал — {tariff['name']}",
                "receipt": {
                    "customer": {
                        "email": email,
                        "full_name": full_name
                    },
                    "items": [{
                        "description": f"Доступ в закрытый канал — {tariff['name']}",
                        "quantity": "1.00",
                        "amount": {"value": str(tariff["price"]), "currency": "RUB"},
                        "vat_code": 1,
                        "payment_mode": "full_payment",
                        "payment_subject": "service"
                    }]
                },
                "metadata": {
                    "user_id": str(message.from_user.id),
                    "username": message.from_user.username or "",
                    "full_name": full_name,
                    "email": email,
                    "tariff": tariff_key
                },
                "capture": True
            })
            
            keyboard = InlineKeyboardMarkup(inline_keyboard=[
                [InlineKeyboardButton(text="✅ Проверить оплату", callback_data=f"check_{tariff_key}_{payment.id}")],
                [InlineKeyboardButton(text="🔙 Вернуться в меню", callback_data="back_to_menu")]
            ])
            
            await message.answer(
                f"✅ *{tariff['name']}* — {tariff['price']} ₽\n\n"
                f"👤 ФИО: {full_name}\n"
                f"📧 Email: {email}\n\n"
                f"🔗 [Ссылка на оплату]({payment.confirmation.confirmation_url})\n\n"
                "После оплаты нажмите «Проверить оплату»",
                parse_mode="Markdown",
                reply_markup=keyboard
            )
            
        except Exception as e:
            logger.error(f"Ошибка платежа: {e}")
            await message.answer("❌ Ошибка создания платежа. Попробуйте позже.")


async def grant_access(user_id: int, tariff: Dict, payment_id: str, full_name: str = "", email: str = ""):
    access_end = datetime.now() + timedelta(days=tariff["months"] * 30)
    access_end_str = access_end.strftime("%Y-%m-%d")
    
    try:
        user = await bot.get_chat(user_id)
        username = user.username or ""
        if not full_name:
            full_name = user.full_name
    except:
        username = ""
        if not full_name:
            full_name = f"user_{user_id}"
    
    user_data = {
        "user_id": user_id,
        "username": username,
        "full_name": full_name,
        "email": email,
        "tariff_months": tariff["months"],
        "amount": tariff["price"],
        "payment_date": datetime.now().strftime("%Y-%m-%d"),
        "access_end": access_end_str,
        "status": "active",
        "last_notification": "",
        "channel_joined": "no",
        "payment_id": payment_id
    }
    await db.add_user(user_data)
    
    try:
        invite_link = await bot.create_chat_invite_link(
            chat_id=CHANNEL_ID,
            member_limit=1,
            expire_date=datetime.now() + timedelta(days=7)
        )
        await db.update_user(user_id, channel_joined="yes")
        invite_url = invite_link.invite_link
    except Exception as e:
        logger.error(f"Ошибка ссылки: {e}")
        invite_url = "Ошибка. Напишите эксперту."
    
    await bot.send_message(
        user_id,
        f"✅ *Оплата подтверждена!*\n\n"
        f"📦 Тариф: {tariff['name']}\n"
        f"💰 {tariff['price']} ₽\n"
        f"📅 Доступ до: {access_end.strftime('%d.%m.%Y')}\n\n"
        f"🔗 [Ссылка-приглашение]({invite_url})\n\n"
        f"Добро пожаловать! ❤️",
        parse_mode="Markdown"
    )
    
    for admin_id in ADMIN_IDS:
        try:
            await bot.send_message(
                admin_id,
                f"🆕 *Новый участник*\n\n👤 {full_name}\n📧 {email}\n📦 {tariff['name']} — {tariff['price']} ₽\n📅 До {access_end_str}",
                parse_mode="Markdown"
            )
        except:
            pass


async def yookassa_webhook(request):
    try:
        body = await request.json()
        logger.info(f"Вебхук: {body}")
        
        if body.get('event') == 'payment.succeeded':
            payment_data = body.get('object', {})
            payment_id = payment_data.get('id')
            metadata = payment_data.get('metadata', {})
            
            user_id = int(metadata.get('user_id'))
            tariff_key = metadata.get('tariff')
            tariff = TARIFFS.get(tariff_key)
            full_name = metadata.get('full_name', "")
            email = metadata.get('email', "")
            
            if not user_id or not tariff:
                return web.Response(status=400, text="Bad Request")
            
            users = await db.get_users()
            for u in users:
                if u.get("payment_id") == payment_id:
                    return web.Response(status=200, text="OK")
            
            await grant_access(user_id, tariff, payment_id, full_name, email)
            
            # Отправляем чек
            await send_receipt(
                payment_id=payment_id,
                email=email,
                full_name=full_name,
                amount=str(tariff["price"]),
                description=f"Доступ в закрытый канал — {tariff['name']}"
            )
            
            return web.Response(status=200, text="OK")
        
        return web.Response(status=200, text="OK")
        
    except Exception as e:
        logger.error(f"Ошибка вебхука: {e}")
        return web.Response(status=500, text="Internal Server Error")


async def check_subscriptions_force():
    """Принудительная проверка подписок (без ожидания)"""
    try:
        # Напоминания за 3 дня
        for user in await db.get_users_to_notify(3):
            try:
                await bot.send_message(
                    int(user["user_id"]),
                    f"⏰ *Напоминание!* Подписка заканчивается {user['access_end']}. Продлить: /start",
                    parse_mode="Markdown"
                )
                await db.update_user(int(user["user_id"]), last_notification=datetime.now().strftime("%Y-%m-%d"))
            except:
                pass
        
        # Удаление истекших
        for user in await db.get_expired_users():
            try:
                await bot.ban_chat_member(CHANNEL_ID, int(user["user_id"]))
                await bot.unban_chat_member(CHANNEL_ID, int(user["user_id"]))
                await db.update_user(int(user["user_id"]), status="expired")
                
                await bot.send_message(
                    int(user["user_id"]),
                    f"🕐 *Ваш доступ к закрытому каналу завершён.*\n\n"
                    f"Но это не прощание. Мы будем очень рады, если вы решите присоединиться снова 🤍\n\n"
                    f"*📝 Оставить отзыв:*\n"
                    f"Если вам было полезно — напишите пару строк в личку @lizka72 или через кнопку «⭐️ Оставить отзыв» в боте. Мне будет очень приятно, а для других это станет ориентиром.\n\n"
                    f"*🔓 Возобновить доступ:*\n"
                    f"Чтобы продолжить занятия — просто нажмите /start и выберите удобный тариф.\n\n"
                    f"Спасибо, что были с нами. Ждём вас снова ❤️",
                    parse_mode="Markdown"
                )
            except Exception as e:
                logger.error(f"Ошибка удаления {user['user_id']}: {e}")
    except Exception as e:
        logger.error(f"Ошибка принудительной проверки: {e}")


async def check_subscriptions():
    while True:
        await check_subscriptions_force()
        await asyncio.sleep(86400)


# ================= ВЕБ-СЕРВЕР ДЛЯ RENDER =================
async def health_check(request):
    return web.Response(text="OK")

async def start_web_server():
    app = web.Application()
    app.router.add_get('/health', health_check)
    app.router.add_get('/', health_check)
    app.router.add_post('/yookassa-webhook', yookassa_webhook)
    runner = web.AppRunner(app)
    await runner.setup()
    port = int(os.environ.get('PORT', 10000))
    site = web.TCPSite(runner, '0.0.0.0', port=port)
    await site.start()
    logger.info("Веб-сервер запущен")


# ================= ЗАПУСК =================
async def main():
    await bot.delete_webhook(drop_pending_updates=True)
    
    asyncio.create_task(check_subscriptions())
    asyncio.create_task(start_web_server())
    
    bot_info = await bot.get_me()
    logger.info(f"Бот {bot_info.username} запущен")
    
    await dp.start_polling(bot)


if __name__ == "__main__":
    asyncio.run(main())
