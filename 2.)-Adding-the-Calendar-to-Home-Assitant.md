Once the calendar had been added to your Google account, a simple restart of Home Assistant and the calendar will appear in your calendar tab.

![](https://github.com/afwelch/haespncalendar/blob/main/Picture3.png?raw=true)

The calendar message itself will look like this: 

```
message: 🏈Georgia Bulldogs @ Michigan Wolverines
all_day: false
start_time: '2021-12-31 19:30:00'
end_time: '2021-12-31 22:30:00'
location: Watch on ESPN (Ch 206)
description: "Watch the Georgia Bulldogs take on the Michigan Wolverines in the Cfp Semifinal At The Capital One Orange Bowl LIVE on WatchESPN! http://espn.go.com/watchespn/index?gameId=401331234&sport=college-football\r\n\r\n
Follow along online for live updates at: http://espn.go.com/college-football/game?gameId=401331234\r\n\r\nBuy Tickets with Vivid Seats! https://www.vividseats.com/ncaaf/orange-bowl-tickets/orange-bowl-12-31-3596838.html?wsUser=717?gcid=CHAFF--GEOUS-_-CMPCALEXPORT-_-PARTESPN\r\n\r\nGear up at the ESPN Fan Shop powered by Ebay: https://calrep.ly/ncaafebay\n\nShare - https://rokt.it/3jz35ot\n\nYou may manage your calendar subscription by following - https://espncfb.roktcalendar.com/preferences/8180b9df-bf39-4153-8ccd-ce219c238bd5\n\nPowered by Rokt Calendar"
offset_reached: false
friendly_name: 'NCAAF: Big Ten Conference - Michigan Wolverines'
```
```
message: Southern Utah Thunderbirds @ Michigan Wolverines
all_day: false
start_time: 2021-12-18 19:00:00
end_time: 2021-12-18 22:00:00
location: Watch on BTN
description: Follow along online for live updates at: http://espn.go.com/ncb/gamecast?gameId=401372136

Buy Tickets with Vivid Seats! https://www.vividseats.com/ncaab/michigan-wolverines-tickets/wolverines-12-18-3704547.html?wsUser=717?gcid=CHAFF--GEOUS-_-CMPCALEXPORT-_-PARTESPN

Gear up at the ESPN Fan Shop powered by Ebay: https://calrep.ly/ncaafebay

Share - https://rokt.it/30BbZdu

You may manage your calendar subscription by following - https://espncbb.roktcalendar.com/preferences/b3bb6410-000f-4db1-8cf0-5ca7edad0525

Powered by Rokt Calendar
offset_reached: false
friendly_name: NCAAM: Big Ten Conference - Michigan Wolverines
````
From the information available, we can use that to create several sensors.

For example, I have a sensor that determines if its a home or away game. 

```
      - name: "MichiganBasketBallLocation"
        state: >
              {% set msg = state_attr("calendar.ncaam_big_ten_conference_michigan_wolverines", "message") %}
              {% set team1 = "Michigan Wolverines" %}
              {% if msg.index(team1) == 0 %}
                  Away
              {% else %}
                  Home
              {% endif %}
``` 


I have a  card set up  looking  like this.

![](https://github.com/afwelch/haespncalendar/blob/main/Picture1.png?raw=true) 

In the Template Sensors file, you will find the code used. 