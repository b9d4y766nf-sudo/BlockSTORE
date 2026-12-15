# BlockSTORE
Telegram Stars Assistant Bot
import os
import asyncio
from aiogram import Bot, Dispatcher
from aiogram.filters import CommandStart
from aiogram.types import Message, InlineKeyboardMarkup, InlineKeyboardButton

TOKEN = os.getenv("BOT_TOKEN")

bot = Bot(token=TOKEN)
dp = Dispatcher()


def main_menu():
    return InlineKeyboardMarkup(inline_keyboard=[
        [InlineKeyboardButton(
            text="⭐ Купить Stars",
            callback_data="buy"
        )],
        [InlineKeyboardButton(
            text="👤 Профиль",
            callback_data="profile"
        )],
        [InlineKeyboardButton(
            text="💬 Поддержка",
            callback_data="support"
        )]
    ])


@dp.message(CommandStart())
async def start(message: Message):
    await message.answer(
        "💜 BLOCK STORE\n\n"
        "Добро пожаловать!\n"
        "Помогаем разобраться с покупкой Telegram Stars.",
        reply_markup=main_menu()
    )


@dp.callback_query()
async def buttons(callback):
    if callback.data == "buy":
        text = (
            "⭐ ПОКУПКА TELEGRAM STARS\n\n"
            "Открой Telegram → Настройки → Мои звёзды → "
            "Купить звёзды.\n\n"
            "Следуй инструкциям официального интерфейса Telegram."
        )
    elif callback.data == "profile":
        text = (
            f"👤 ТВОЙ ПРОФИЛЬ\n\n"
            f"ID: {callback.from_user.id}"
        )
    elif callback.data == "support":
        text = "💬 По вопросам работы бота обратись к администратору."
    else:
        text = "Неизвестная команда."

    await callback.message.answer(text)
    await callback.answer()


async def main():
    if not TOKEN:
        raise RuntimeError("Не задан BOT_TOKEN")

    print("BLOCK STORE запущен!")
    await dp.start_polling(bot)


if __name__ == "__main__":
    asyncio.run(main())
