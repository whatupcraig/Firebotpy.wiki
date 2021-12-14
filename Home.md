# Welcome to the Firebotpy wiki!
## Create a connection
Firebot must be running in order to connect to the API. Firebot must also be running locally. To create a connection you need to assigned a variable and use the Firebot class.
Example
```
from firebotpy import firebot
api = firebot.Firebot(f"C:/Users/user/AppData/Roaming/",
                      "http://localhost:7472/")
```
The first positional argument is the main directory where Firebot is installed. This is used to access the JSON files where data such as currency ID's, timer ID's, role ID's and counter ID's are stored. 

The second positional argument is the base api url. 

### Test the connection/Check status
To test the connection use the get_status() function.
```
status = api.get_status()
```
It will return the connection status of Firebot

### Send a chat message from the bot account
```
api.bot_chat("Your message here")
```
This will send a message in your chat from your bot account

### Send a chat message from the streamer account
```
api.streamer_chat("Your message here")
```
This will send a message in your chat from your streamer account

### Send a whisper message from your chatbot
```
api.whisper_chatbot(username, chatmessage)
```
username = The username you want to send a message to <br>
chatmessage= The message you want to send

### Send a whisper message from the streamer account
```
api.whisper_chatstreamer(username, chatmessage)
```
username = The username you want to send a message to <br>
chatmessage= The message you want to send

### Enable all connections
```
api.enable_allconnections()
```
Will enable all connections in firebot

### Disable all connections
```
api.disable_allconnections()
```
Will disable all connections in firebot

### Define a Custom Variable
```
api.customvariable(varname, vardata, duration)
```
varname = The custom varaiable name that you want to create or change <br>
vardata = The data <br>
duration = Set the duration for the variable to remain active in Firebot. Default is 0 which never expires. <br>

## Manage Currency

### Add Currency to a User
```
api.add_currency(currency, amount, username)
```
currency = The currency name. Must be exactly how it is spelled in Firebot, to include caps <br>
amount = The amount that you want to add to that currency <br>
username = The username you want to add it to <br>

### Subtract Currency from a User
```
api.subtract_currency(currency, amount, username)
```
currency = The currency name. Must be exactly how it is spelled in Firebot, to include caps <br>
amount = The amount that you want to add to that currency <br>
username = The username you want to add it to <br>

### Set Currency for a User
```
api.set_currency(currency, amount, username)
```
currency = The currency name. Must be exactly how it is spelled in Firebot, to include caps <br>
amount = The amount that you want to add to that currency <br>
username = The username you want to add it to <br>

### Trigger a Celebration
```
api.celebration(celebrationtype, celebrationtime)
```
celebrationtype = This is either Fireworks or Confetti <br>
celebrationtime = The length that you want the celebration to play <br>

### Send Chat Feed Alert
```
api.chat_feed_alert("Your Message Here")
```
Sends a message to your chat feed alert

### Set Counter Value
```
api.set_counter(countername, value)
```
countername = The counter that you want to set the value of. Must be spelled exactly how it is in Firebot, to include caps
value = The value you want to set the counter to

### Increment A Counter Value
```
api.increment_counter(countername, value)
```
countername = The counter that you want to set the value of. Must be spelled exactly how it is in Firebot, to include caps
value = The value you want to incremebt the counter by