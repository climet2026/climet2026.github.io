# CliMet 2026 Live Quiz

A free live quiz game that runs entirely in the browser. The host shows questions on a big screen; players join with a game PIN and answer on their phones or computers.

**Play:** https://climet2026.github.io/

The same game is also served at https://palashpaul3543.github.io/quiz/, and the short link https://is.gd/climet2026 forwards there. Players can join from any of these addresses, whichever one the host uses.

## Host a session

1. Open https://climet2026.github.io/#host on the computer connected to the projector or shared screen. This page lists your quizzes.
2. Press **+ New quiz** to write one, or **Edit** to change one. Type the questions, or paste a list with **Import / export**.
3. Press **Start** next to the quiz you want to run. The lobby shows the join address, a 6-digit PIN and a QR code.
4. When everyone is in, press **Start quiz** (or Space).
5. Each question closes when time runs out or when everyone has answered. The answer shows for five seconds, then the scoreboard appears by itself; press **Next question** to carry on.
6. At the end, download the results as a CSV file.

While a question is open the host's screen plays a ticking clock that speeds up and gets louder in the last ten seconds. Use **Sound on / Sound off** in the top bar to mute it. Each player's device ticks too, until that player has answered, and has its own speaker button to mute it.

You can keep as many quizzes as you like. They are saved in the browser you wrote them in, so prepare them on the same computer and browser you will host from. Use **Import / export** to move a quiz to another computer as text (pictures are not included).

Each quiz has two switches: **Faster answers score more** (a correct answer earns 1,000 points if instant, sliding to 500 at the buzzer) and **Show scoreboard automatically**.

## Join as a player

Scan the QR code on the big screen, or open https://climet2026.github.io/ and type the PIN and a nickname. A phone, tablet, laptop or PC all work.

Each player's screen shows the question and its answers, then the correct answer with how many players chose each one, then the scoreboard. Pictures attached to a question show on the host's screen only.

## How it works

The whole app is the single file `index.html`. There is no server to run: the host's browser keeps the scores, and messages travel between host and players through free public MQTT relay servers. If a venue's Wi-Fi blocks them, players can switch to mobile data.

To use your own relay, add `?relay=wss://your-broker.example:443/mqtt` to the address.

## Credits

The look follows the CliMet 2026 workshop website, and the page carries the IIT Kharagpur emblem and the CliMet 2026 wordmark from that site.

Bundles [MQTT.js](https://github.com/mqttjs/MQTT.js) and [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator), both under the MIT license.
