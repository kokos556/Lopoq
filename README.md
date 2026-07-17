# Импорт библиотек
from aiogram import Bot, Dispatcher, Router
from aiogram.filters import Command
from aiogram.types import Message
import asyncio
import os

# Получение бот токена
BOT_TOKEN = os.getenv("BOT_TOKEN") or os.getenv("TELEGRAM_BOT_TOKEN")
if not BOT_TOKEN:
    raise SystemExit("Ошибка")

bot = Bot(token=BOT_TOKEN)
dp = Dispatcher()
router = Router()
dp.include_router(router)

# Настройка команд и ответ бота
@router.message(Command("hi"))
async def cmd_start(message: Message):
    await message.reply("иди нахуй")

# запуск бота
async def main():
    await dp.start_polling(bot)

if name == "__main__":
    asyncio.run(main())
