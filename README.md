import telebot
bot = telebot.TeleBot('8205091792:AAGWvmZuLn75eDYY9LVO7jgyFcJRfQcAG9Y')

@bot.message_handler(content_types=["text"])
def repeat_all_messages(message):
    bot.send_message(message.chat.id, message.text)

if __name__ == '__main__':
     bot.infinity_polling()
