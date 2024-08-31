If you want your Python code to run 24/7, you'll either need to use a hosting service or host locally. This page lists different hosting options.

# Free services

## ScratcHost

**[Link: panel.justablock.online](panel.justablock.online)**

A hosting service built specifically for hosting scratchattach backends. Operated by [justablock](https://scratch.mit.edu/users/justablock/) and [Ryan_shamu_YT](https://scratch.mit.edu/users/Ryan_shamu_YT/).
- 100% free
- Ease of setup: 10/10

**How to use:**

To host on this service, go to the store, click "Create server", select "Coding languages" as server nest and "Python" as server egg. On the created server, go to "Files", add a new file called "app.py" and paste your Python code there. When you start the server, the "app.py" file will be executed.

**Warning:**

The platform is still under construction, therefore it isn't very reliable at the moment.

## Back4app

**[Link: back4app.com](back4app.com)**

A platform offering Container as a service (CaaS). This allows you to use any coding language.
- On free plan, you get 600 free deploy hours per month. This means your app will run for 26 days per month.
- Ease of setup: 5/10

**How to use:**

You'll need to add a Flask app and a Dockerfile to your app. Also, you'll need to put your code in a GitHub repository because Back4app uses that as source. To get started, fork this template from GitHub: https://github.com/templates-back4app/containers-python-flask-sample/blob/main/app.py

Edit your Python code so that the lines executing your backend server (like `client.run()` or `events.start()`) are inside a `def run():` function. Then, add a `backend_code.py` file with your Python code. Go to the `app.py` file and add this code to line 2:

```py
from threading import Thread
import backend_code
Thread(target=backend_code.run).start()
```

After you did that, go to back4app, create a new app and select "Container". Back4app will ask you to log in with GitHub. Select the repository fork you created before.
If everything was done correctly, your code should be executed as soon as the container has started.

**Warning:**

If your app doesn't receive network traffic, it will fall asleep after 30 minutes. Therefore you need to ping your app using a pinger like uptimerobot.com.

