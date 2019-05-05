# What is SmtpTelegramRelay?

SmtpTelegramRelay is an SMTP server retranslating all recieved e-mails to the specified telegram bot subscriber. Works as a windows service or a standalone application. Written entirely in C# it takes full advantage of the .NET TPL.

# How can it be used?

`SmtpTelegramRelay.exe` without parameters runs it as standalone application.  
`SmtpTelegramRelay.exe install` installs it as service.  
`SmtpTelegramRelay.exe uninstall` uninstalls service.  