# What is SmtpTelegramRelay?

SmtpTelegramRelay is an SMTP server that relays all received emails to the specified telegram bot subscriber. Works as a windows service or standalone application. Completely written in C#.

# How can it be used?

Specify your telegram bot token and chatID in `SmtpTelegramRelay.exe.config`
```xml
  <telegramSettings token="SPECIFY THERE TELEGRAM BOT TOKEN" chatId="SPECIFY THERE TELEGRAM CHATID" />`
  <smtpSettings port="25" />
```
  
`SmtpTelegramRelay.exe` without parameters runs it as standalone application.  
`SmtpTelegramRelay.exe install` installs it as service.  
`SmtpTelegramRelay.exe uninstall` uninstalls service.  
  
To send test e-mail through relay use SMTP server address localhost, port 25, no authentifiacation or basic authentification with fake user name and password.
