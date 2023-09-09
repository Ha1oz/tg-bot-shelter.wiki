# _And now we will introduce you to a brief description of what the application is based on._


_In this telegram repository the bot is written using the *pengrad* library created in github._

_In the configuration class, a telegram bot was created and configured, as well as a list of message chain handlers,_

_as well as a list of callback chain handlers._

_Interfaces have been created for callback chain handlers, with each handler implementing the check() and handle() methods._

_So, the handler for for callbacks related to volunteering checks whether the callbacks meet the necessary conditions of volunteering._

_Such a handler returns an EditMessageText with the updated message text or null._

_The MessageChainHandler interface has been created. He checks whether the update corresponds to the necessary tricks._

_It has a check() method that processes the update and returns a SendMessage object with a response message or null._ 

_It is extended by the StartMessageHandler class. It has a check() method - checks whether the message corresponds to the start command,_

_processes the returned message and returns a message with a shelter selection keyboard: for cats or dogs, respectively._

_The TelegramBotUpdatesListener listener class processes the received telegram bot updates, passing them_ 

_to the appropriate message chain and callback_

_handlers and returns a number that determines which Telegram API updates were successfully processed._ 




_to be continued..._







  