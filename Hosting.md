If you want your Python code to run 24/7, you'll either need to use a hosting service or host locally. This page lists some different hosting services. If you know a hosting option that isn't listed here, open an issue to ask for it to be added.

# Free services

## Wispbyte

**[Link: wispbyte.com](https://wispbyte.com)**

We have [a video](https://youtu.be/HxuJuS9BthQ) which covers how to host a scratchattach script on wispbyte.

## Back4app

**[Link: back4app.com](https://back4app.com)**

A platform offering Container as a service (CaaS). This allows you to use any coding language.
- On free plan, you get 600 free deploy hours per month. This means your app will run for 25 days per month.
- Ease of setup: 6/10

**How to use:**

To get started, fork this template on GitHub: https://github.com/templates-back4app/containers-python-flask-sample/blob/main/app.py

Edit your Python code so that the lines executing your backend server (like `client.run()` or `events.start()`) are inside a `def run():` function.

Then, add a `backend_code.py` file and paste your Python code to it. Go to the `app.py` file and add this code to line 2:

```py
from threading import Thread
import backend_code
Thread(target=backend_code.run).start()
```

After you did that, go to back4app, create a new app and select "Container". Back4app will ask you to log in with GitHub. Select the repository fork you created before.
If everything was done correctly, your code should be executed as soon as the container has started.

> [!WARNING]
> Your app will only stay awake if you ping it using a pinger like uptimerobot.com.

# Paid services

## Replit

**[Link: replit.com](https://replit.com)**

Offers different tiers for hosting Python code. Very easy to set up. However, replit's pricing has skyrocketed over the last few years and is now pretty expensive. 

## IONOS VPS

**[Link: ionos.com/servers/vps](https://www.ionos.com/servers/vps)**

Offers cheap VPS (Virtual private servers) for hosting any kind of code. The lowest tier offered is enough for hosting scratchattach backends. However, a VPS is way harder to set up than other hosting options.

*Not sponsored. The `Easy of use` rating takes factors like the time required to set up into account, but isn't purely objective.*

# More

###### These services might be able to be used to host scratchattach but are currently not documented:

<https://skycastle.us/>
<https://railway.com/>
<https://fly.io/>

###### Or you could self-host - this could involve resusing an <u>old</u> phone, for example - one app which is very useful for this is [Termux](https://github.com/termux/termux-app/), though this requires some configuration. If you know how to use linux, Termux will be familiar to you. You could also try installing an operating system like [PostMarketOS](https://postmarketos.org/), but be careful because this could cause to you bricking your phone.

