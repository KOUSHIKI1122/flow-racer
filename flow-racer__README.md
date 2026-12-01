![Flow Racer](banner.svg)

# Flow Racer

Steer a neon ship through glowing gates by tilting your phone, then rate how absorbed you felt and how beautiful it looked.

[Try it live](https://koushiki1122.github.io/flow-racer/)

## How to use

- Each run lasts 45 seconds. Choose a pace (Calm, Normal, Intense) and colours (Dusk, Lagoon, Ember).
- **Keyboard:** arrow keys steer, space boosts.
- **Phone:** scan the QR code, tap **Enable tilt**, hold the phone upright and tap **Centre**. Tilt to steer and hold the button to boost.
- After each run, rate how absorbed you felt and how beautiful it looked, then save.

## Data you can download

Every rating is saved to a CSV on your own device with these columns:

```
time,pace,palette,control,gates_passed,hits,absorbed,beauty
```

`control` is `phone` or `keyboard`.

## Privacy

Ratings stay in your browser. Phone pairing uses the public PeerJS service to connect the two devices, so the tilt signal travels over that connection. Nothing is uploaded to a server of mine.

## Built with

Canvas 2D, PeerJS (phone pairing), qrcode-generator. A single `index.html`, no build step. To run it locally, open the file in a browser, or serve the folder with `python3 -m http.server` (the camera and sensors need `localhost` or HTTPS).

## Note

This is a learning tool and a demonstration, not a validated research instrument.

By [Koushiki Roy](https://github.com/KOUSHIKI1122)
