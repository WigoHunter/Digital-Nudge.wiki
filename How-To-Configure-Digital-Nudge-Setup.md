Welcome to the Digital-Nudge wiki!

This page documents the way you would change the configuration for this application. We implemented this system with the intention to make multiple parts of the service configure-able, including the time to send out emails, the content of emails, and the event options for suggestions along with the timing, keyword, and duration of each of the events.

This documentation will show the process of introducing a new event type to the suggestion configuration.

## Step1
Find the [nudges-config.json](https://github.com/WigoHunter/Digital-Nudge/blob/master/nudge-config.json) file in the repository.

## Step2
Edit the values in `eventPreferences` and append a JSON event as such:
```
{
  "writeABlogPost": {
    "duration": 120,               // duration of each of these events
    "timeRange": ["09:00-17:00"],  // the time range of such events
    "keyword": "Blogging"          // the keyword will be used to generate email titles
  }
}
```

## Step3
Save the file, and simply upload this new config to the service admin page at [nudges.ml](https://nudges.ml)

![](https://i.ibb.co/cNGdWf7/screely-1574893638181.png)

## Step4
Completed! Go back to the preference setting page. You will see the new event up and running there in real-time with no delay!

![](https://i.ibb.co/n39Thjj/screely-1574893887073.png)