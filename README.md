# Live Quiz

A free live quiz game that runs entirely in the browser. The host shows questions on a big screen; players join with a game PIN and answer on their phones.

**Play:** https://palashpaul3543.github.io/quiz/

## Host a session

1. Open https://palashpaul3543.github.io/quiz/#host on the computer connected to the projector or shared screen.
2. Write your questions, or paste a list with **Import / export**.
3. Press **Start game**. The lobby shows the join address, a 6-digit PIN and a QR code.
4. When everyone is in, press **Start quiz** (or Space) and step through the questions.
5. At the end, download the results as a CSV file.

Your quiz is saved in the browser you wrote it in, so prepare it on the same computer and browser you will host from. Use **Import / export** to move a quiz to another computer as text (pictures are not included).

## Join as a player

Scan the QR code on the big screen, or open https://palashpaul3543.github.io/quiz/ and type the PIN and a nickname.

## How it works

The whole app is the single file `index.html`. There is no server to run: the host's browser keeps the scores, and messages travel between host and players through free public MQTT relay servers. If a venue's Wi-Fi blocks them, players can switch to mobile data.

To use your own relay, add `?relay=wss://your-broker.example:443/mqtt` to the address.

## Credits

Bundles [MQTT.js](https://github.com/mqttjs/MQTT.js) and [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator), both under the MIT license.
