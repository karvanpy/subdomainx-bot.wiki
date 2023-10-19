# subdomainx-bot wiki!
> Notes: Every wiki page of each repository is about what I have learned by building this project, even just a simple thing.

## Telegram Bot
### Formatting message
We can make the bot use markdown and HTML tags for styling messages by using `telegram.constants.ParseMode.HTML` also `telegram.constants.ParseMode.Markdown` in update or context, for example:
```python
await update.message.reply_text("""
<strong> Welcome to the SubdomainX Bot!</strong>
                                    
<em>How to use</em>
Just send the URL you want to find subdomains for.""", parse_mode=telegram.constants.ParseMode.HTML)
```

### TYPING Action
Instead of nothing, we can add a typing action while the bot doing processing in the background.
```python
await context.bot.send_chat_action(chat_id=update.message.chat_id, action=telegram.constants.ChatAction.TYPING)
```