import os
import telebot

# Railway will provide this variable later
TOKEN = os.environ.get('BOT_TOKEN')
bot = telebot.TeleBot(TOKEN)

@bot.message_handler(content_types=['document', 'video', 'audio', 'photo'])
def handle_files(message):
    # This bot simply confirms it received the file and gives the unique File ID
    file_id = ""
    if message.document: file_id = message.document.file_id
    elif message.video: file_id = message.video.file_id
    
    bot.reply_to(message, f"✅ File Saved!\n\n**File ID:** `{file_id}`\n\nYou can use this ID to resend the file anytime.")

bot.infinity_polling()
