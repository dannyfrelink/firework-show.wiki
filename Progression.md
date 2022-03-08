## Week 1:

The first week was mostly about getting to know more about CSS. We got to experiment with multiple styling methods to widen our knowledge about the stuff you can do with CSS. I am greatly unexperienced when it comes to CSS, so I could use all the knowledge I could get. The second day of this week was about the final assignment. After a brief explanation, we had to choose between a couple options. Personally, I chose to work on the firework show. I think there is a lot for me to learn in this assignment and I can get used to different aspects in CSS. After some brainstorming, I decided I wanted to make a firework show that sprays firework out of the Eiffel tower.

## Week 2:

In this week, the project really began for me, since I could start coding. As I said, I am still quite the beginner when it comes down to CSS. Therefore I started with my firework animation. I searched for some examples of others on Codepen to gain some knowledge about how to start. I found someone who used `box-shadow` to create some form of explosion. I decided to try this out and eventually got it working as well. I created an animation which triggers the explosion, fades the explosion out and returns it to the start. By returning the animation, I was able to create an infinite loop for my firework.

```css
/* Fireworks */
body>div:last-of-type {
    position: absolute;
    left: calc(50% - var(--measurementFirework) / 2);
    top: calc(50% - var(--measurementFirework) / 2);
    width: var(--measurementFirework);
    height: var(--measurementFirework);
    border-radius: var(--measurementFirework);
    background-color: red;
    z-index: -1;
}

body input[type="checkbox"]:checked ~ div:last-of-type {
    transform: translate(250px, -50px);
    transition: 0.7s;
    transition-timing-function: ease-out;
    animation-name: bang;
    animation-delay: 0.6s;
    animation-duration: 3s;
    animation-fill-mode: forwards;
    animation-iteration-count: infinite;
}

@keyframes bang {
    30% {
        box-shadow: -120px -18.66667px blue, 48px -16.66667px #00ff84, 190px 16.33333px #002bff, -113px 108.66667px #ff009d, -109px 87.66667px #ffb300, -50px -113.66667px #ff006e, 26px -31.66667px #ff4000, 180px -151.66667px #ff00d0, -12px -138.66667px #00f6ff, 20px 188.66667px #99ff00, -69px -27.66667px #ff0400, -111px -139.66667px #6200ff, 155px -37.66667px #00ddff, -152px -180.66667px #00ffd0, -50px -37.66667px #00ffdd, -95px -175.66667px #a6ff00, -88px 10.33333px #0d00ff, 112px -109.66667px #005eff, 69px -215.66667px #ff00a6, 168px 100.66667px #ff004c, -44px 24.33333px #ff6600, 97px 125.66667px #ff0066, -11px -102.66667px #00ffa2, 36px -126.66667px #b700ff, 140px -196.66667px #9000ff, 125px 175.66667px #00bbff, 118px -181.66667px #ff002f, 144px -111.66667px #ffae00, 36px -78.66667px #f600ff, -63px -196.66667px #c800ff, -18px -27.66667px #d4ff00, -134px -177.66667px #ea00ff, -36px -212.66667px #ff00d4, 9px 106.66667px #00fff2, 91px -78.66667px #000dff, -22px -191.66667px #9dff00, 139px -192.66667px #a6ff00, 56px 2.66667px #0099ff, -156px -76.66667px #ea00ff, -163px -33.66667px #00fffb, -138px -146.66667px #00ff73, 62px 163.66667px #0088ff, 44px -170.66667px #0062ff, 24px -142.66667px #b300ff, 141px -8.66667px #9000ff, 11px 85.66667px #ff6600, 181px 128.66667px #1e00ff, 90px -123.66667px #c800ff, 189px 70.33333px #00ffc8, -44px -163.66667px #00ff33, 100px -6.66667px #ff008c;
    }
    78% {
        transform: translate(250px, -50px);
        box-shadow: -120px -18.66667px blue, 48px -16.66667px #00ff84, 190px 16.33333px #002bff, -113px 108.66667px #ff009d, -109px 87.66667px #ffb300, -50px -113.66667px #ff006e, 26px -31.66667px #ff4000, 180px -151.66667px #ff00d0, -12px -138.66667px #00f6ff, 20px 188.66667px #99ff00, -69px -27.66667px #ff0400, -111px -139.66667px #6200ff, 155px -37.66667px #00ddff, -152px -180.66667px #00ffd0, -50px -37.66667px #00ffdd, -95px -175.66667px #a6ff00, -88px 10.33333px #0d00ff, 112px -109.66667px #005eff, 69px -215.66667px #ff00a6, 168px 100.66667px #ff004c, -44px 24.33333px #ff6600, 97px 125.66667px #ff0066, -11px -102.66667px #00ffa2, 36px -126.66667px #b700ff, 140px -196.66667px #9000ff, 125px 175.66667px #00bbff, 118px -181.66667px #ff002f, 144px -111.66667px #ffae00, 36px -78.66667px #f600ff, -63px -196.66667px #c800ff, -18px -27.66667px #d4ff00, -134px -177.66667px #ea00ff, -36px -212.66667px #ff00d4, 9px 106.66667px #00fff2, 91px -78.66667px #000dff, -22px -191.66667px #9dff00, 139px -192.66667px #a6ff00, 56px 2.66667px #0099ff, -156px -76.66667px #ea00ff, -163px -33.66667px #00fffb, -138px -146.66667px #00ff73, 62px 163.66667px #0088ff, 44px -170.66667px #0062ff, 24px -142.66667px #b300ff, 141px -8.66667px #9000ff, 11px 85.66667px #ff6600, 181px 128.66667px #1e00ff, 90px -123.66667px #c800ff, 189px 70.33333px #00ffc8, -44px -163.66667px #00ff33, 100px -6.66667px #ff008c;
        opacity: 0;
    }
    79% {
        transform: translate(0px, 0px);
        box-shadow: none;
        opacity: 0;
    }
    80% {
        opacity: 1;
    }
}
```

The second day I decided I had to start working on my Eiffel tower. In the lesson of the day before, I learned there is a way to split your `div` into multiple parts and style them individually. Therefore, I wanted to create my whole Eiffel tower in one single `div`. It was a rocky start and required some getting used to, but eventually I got the tower exactly how I wanted it. I used a lot of `radial-gradient`'s to cut out the individual shapes of the tower. At last I added a `::before` to create the top of my tower.

```css
/* Eiffel Tower */
body>div:first-of-type {
    position: relative;
    margin: var(--heightTowerTop) auto 0;
    height: 72vmin;
    width: 32vmin;
    background-image:
    radial-gradient(ellipse at 10% -200%, transparent 78%,  black 78%),
    radial-gradient(ellipse at 90% -200%, transparent 78%,  black 78%),
    radial-gradient(ellipse at -150% -800%, transparent 85%, black 80% 92%, transparent 92% 100%),
    radial-gradient(ellipse at 250% -800%, transparent 85%, black 80% 92%, transparent 92% 100%),
    linear-gradient(90deg, transparent 0% 6.5%, black 6.5% 93.5%, transparent 93.5% 100%),
    radial-gradient(circle at bottom, transparent 45%, black 45% 90%, transparent 90%);
    background-size:50% 60%, 50% 60%, 50% 23%, 50% 23%, 100% 6%, 100% 13%;
    background-position:top left, top right, 0% 77.5%, 100% 77.5%, 0% 86.5%, bottom;
    background-repeat: no-repeat;
}

body>div:first-of-type::before {
    content: '';
    position: absolute;
    left: calc(50% - var(--widthTowerTop) / 2);
    bottom: 99.8%;
    height: var(--heightTowerTop);
    width: var(--widthTowerTop);
    background-color: black;
    clip-path: polygon(0% 100%, 45% 0%, 55% 0%, 100% 100%, 0% 100%);
}
```

### Progression week 2:
![Progression picture week 2](https://github.com/dannyfrelink/firework-show/blob/main/images/progression-wiki1.png)

## Week 3:

With the basics of last week, I was able to create a lot more this week. I started off by focusing on the aesthetics of my creation. Therefore, I started to work on the background of my Eiffel tower. I wanted to create a nice scenery and decided to start by making some trees. Same as the Eiffel tower, I created the whole background in one div. After some struggling, I finished my first tree. Sadly, creating the other ones, wasn't as simple as duplicating and moving them a little further. I had to make sure that every individual tree had it's own positioning. Eventually the trees were done and I continued to work on a path that goes underneath the tower with grass on either side of it.

![Progression picture 1 week 3](https://github.com/dannyfrelink/firework-show/blob/main/images/progression-wiki2.png)

Since not everyone prefers the darker version of a website, I thought it would be nice to create a light version as well. With `prefers-color-scheme`, I created an individual version for the light and dark mode. In these version I just switched around the primary and secondary colour around the create a lighter or darker effect.

![Progression picture 2 week 3](https://github.com/dannyfrelink/firework-show/blob/main/images/progression-wiki3.png)

Of course, I couldn't just end on creating a nice scenery for my website. I had to continue working on my firework show as well. Since the beginning, I wanted to create a show that fires in a random order. Random isn't a thing in CSS, so I had to create my own randomness with `animation-delay` and `animation-duration`. After a long time, I finally got what I wanted and had created a (sort of) random firework show.

![Progression picture 3 week 3](https://github.com/dannyfrelink/firework-show/blob/main/images/progression-wiki4.png)

### Code firework show:

```css
body input[type="checkbox"]:checked ~ div div {
    animation-name: 
        bang,
        transformBack;
    animation-iteration-count: infinite;
}

body input[type="checkbox"]:checked ~ div:nth-of-type(3) div:first-of-type {
    transform: translate(-397px, 286px);
    animation-duration: 3.6s;
    animation-delay: 
        4s,
        3s;
}
body input[type="checkbox"]:checked ~ div:nth-of-type(3) div:nth-of-type(2) {
    transform: translate(-422px, 12px);
    animation-duration: 2.3s;
    animation-delay: 
        1.2s,
        0.5s;
}
body input[type="checkbox"]:checked ~ div:nth-of-type(3) div:last-of-type {
    transform: translate(-285px, -211px);
    animation-duration: 4.1s;
    animation-delay: 
        4s,
        2.6s;
}

body input[type="checkbox"]:checked ~ div:nth-of-type(4) div:first-of-type {
    transform: translate(397px, 286px);
    animation-duration: 2.8s;
    animation-delay: 
        5s,
        4.1s;
} 
body input[type="checkbox"]:checked ~ div:nth-of-type(4) div:nth-of-type(2) {
    transform: translate(422px, 12px);
    animation-duration: 1.8s;
    animation-delay: 
        3.4s,
        2.8s;
}
body input[type="checkbox"]:checked ~ div:nth-of-type(4) div:last-of-type {
    transform: translate(285px, -211px);
    animation-duration: 4.6s;
    animation-delay: 
        5.7s,
        4.4s;
}

@keyframes bang {
    30% {
        box-shadow: var(--boxShadowFirework);
        background-color: white;
    }
    55% {
        box-shadow: var(--boxShadowFirework);
        background-color: white;
        opacity: 0;
    }
    56% {
        box-shadow: none;
    }
    100% {
        opacity: 0;
    }
}

@keyframes transformBack {
    0% {
        transform: translate(0px, 0px)  scale(0.2);
        opacity: 1;
    }
    40% {
        opacity: 1;
    }
}
```

## Week 4:

This week was all about the finishing touches on my project. I wanted to spice things up with the fireworks that I have. For now I just had normal fireworks. Since I'm doing it around the Eiffel tower, I thought it would be cool to have some French theme fireworks. I adjusted the `box-shadow` so it made the shape of a baguette in the air. Then I added the colours of the French flag as the colours of the baguette.

```css
    box-shadow: -120px 80px red, -105px 70px red, -90px 60px red, -75px 50px red, -60px 50px red, -45px 50px red, -30px 50px red, -15px 50px red, -45px 30px white, -30px 20px white, -15px 10px white, 15px 0px white, 30px 0px white, 45px 0px white, 60px 0px white, 30px -20px white, 45px -30px white, 60px -40px white, 75px -50px blue, 90px -50px blue, 105px -50px blue, 120px -50px blue, 135px -50px blue, 105px -70px blue, 120px -80px blue, 135px -90px blue, 150px -100px blue,  165px -110px blue, 182px -110px blue, 195px -102px blue, 203px -88px blue, 204px -72px blue, 200px -56px blue, 185px -46px blue, 170px -36px blue, 155px -26px blue, 140px -16px blue, 125px -6px blue, 110px 6px blue, 95px 16px white, 80px 26px white, 65px 36px white, 50px 46px white, 35px 56px white, 20px 66px white, 5px 76px white, -10px 86px white, -25px 96px red, -40px 106px red, -55px 116px red, -70px 126px red, -85px 136px red, -102px 136px red, -117px 126px red, -125px 112px red, -126px 96px red;
```

I then decided to add a button so you can switch between the baguette fireworks or the normal fireworks. I did that by replacing my old custom property for the `box-shadow` with the new ones. When that was done, I did some finishing touches to make everything work as it should and then I was finished.

### End result:

![Normal Fireworks](https://github.com/dannyfrelink/firework-show/blob/main/images/progression-wiki5.png)
![Baguette Fireworks](https://github.com/dannyfrelink/firework-show/blob/main/images/progression-wiki6.png)