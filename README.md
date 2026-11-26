import telebot

# Вставь сюда токен от @BotFather
TOKEN = "ТВОЙ_ТОКЕН_ЗДЕСЬ"

bot = telebot.TeleBot(TOKEN)

@bot.message_handler(commands=["start"])
def send_welcome(message):
    bot.reply_to(message, "Привет, шеф! Я тут, готов к работе!")

@bot.message_handler(func=lambda message: True)
def echo_all(message):
    bot.reply_to(message, f"Понял, шеф: {message.text}")

print("Бот запущен...")
bot.polling(none_stop=True)
