Got you — same chill vibe, less bullet spam:

---

## 🖐️ Running the ShadowLite Hand (with TouchLab sensors)

### Step 1: Do the official setup first

Before anything, go through the official guide:
[https://shadow-robot-company-dexterous-hand-lite.readthedocs-hosted.com/en/latest/](https://shadow-robot-company-dexterous-hand-lite.readthedocs-hosted.com/en/latest/)

Not gonna lie, it’s a bit long, but you actually need it. If this step isn’t done properly, nothing else is gonna work and you’ll just be debugging ghosts.

---

### Step 2: Launch the hand

Once everything is set up, open the Shadow Robot launcher, click **“Dexterous Hand”**, and then launch **“Shadow Right Hand.”**

If things are working, four terminal windows should pop up along with RViz. RViz might take a while to load, so don’t assume it’s broken straight away.

---

### Stuff we learned the hard way (please read 😭)

First — the Ethernet cables. This one is evil. We have four hands in the lab, and each one has to be connected to the *correct* Ethernet adapter. If you mix them up, the robot just won’t work. No clear error, no helpful message, just vibes and confusion. We lost about four hours to this, so double check before you start panicking.

Second — RViz is slow. Like… really slow sometimes. That’s normal. The better way to check if everything is working is to look at the terminals. If you see **`dexterous_hand`** show up in one of them, that’s your sign that things are actually running fine. RViz will catch up eventually.

---
