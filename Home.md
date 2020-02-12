# HolidayMan/bot_trainer_django
### It's an instrument for creating dialogs between telegram bot and user using instead of usual phandlers json markup

Dialogs .json files are all kept in bot/dialogs/

All the dialogs can be presented as "tasks". So the first key in dialog's json will be "task", which takes a dict value. 
`{ "task": {
    // some json }
}`

***

## Actions:
**send_message:**

    message_text: (string) required
    buttons: (array of strings)

**receive_message:**

    text_to_equal: (string) required

**send_photo:**

    path: (string) required
    text: (string)
    buttons: (array of strings)