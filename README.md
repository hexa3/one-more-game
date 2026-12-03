# One More Game

a short browser horror game. u hide by closing ur eyes, and so does the screen. the credits roll halfway through

**[▶ Play it in your browser](https://hexa3.github.io/one-more-game/)** · [writeup](https://sheheryar.xyz/one-more-game/) · [all my projects](https://sheheryar.xyz/projects)

<img src="docs/title-screen.png" width="800" alt="Title screen: Harrow Lane Children's Hospital, 2:47 A.M., the words one more game in red handwriting, and a Call the Elevator button">

*Harrow Lane Childrens Hospital, 2:47 a.m.*

## What is it?

a hospital floor that isnt on the elevator buttons. a doll that wants one more game.

theres only one way to hide: close ur eyes. when u do, the screen closes with them. if u cant see her, she cant see u. (thats the rule anyway.)

<img src="screenshot.png" width="800" alt="The player stepping out of the elevator onto Floor 4, flashlight aimed down the dark ward">

*stepping out onto floor 4. the flashlight follows ur mouse*

## Controls

- **WASD / arrow keys**: walk
- **mouse**: aim the flashlight
- **hold space**: close ur eyes
- **touch**: on-screen stick and a hold-to-close-eyes button

headphones help a lot. the footsteps (and the giggling) are panned left and right, so u can hear which side its coming from.

## How it works

one `index.html`, no build step and no dependencies (the fonts come from [Google Fonts](https://fonts.google.com/)). all the audio is synthesized live with [Web Audio](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API): footsteps, the doll, the ambience, all of it.

## Running it

open `index.html` in a browser, or:

```sh
python3 -m http.server   # then open http://localhost:8000
```

## Contact

if u finished it (or couldnt) [email me](mailto:hello@sheheryar.xyz) :)

---

[home](https://sheheryar.xyz) · [all projects](https://sheheryar.xyz/projects) · [repository](https://github.com/hexa3/one-more-game)
