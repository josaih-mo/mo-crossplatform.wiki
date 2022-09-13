![Time to install!](https://molabs.notion.site/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Fdba14710-ab73-4af0-9337-48d70c510aed%2Fmo-testflight.png?table=block&id=8f0c5fa7-4e7c-4776-aacf-7b932d4105b7&spaceId=9772822f-3efd-44a3-a35a-9877123e6bf8&width=250&userId=&cache=v2)
# Installing MO to your PC
Why don't we have it prepared? Well I'm waiting for app review so just wait for now.
But meanwhile, make your OWN executable!
Download the source code and extract it.
Then using [pyinstaller](https://pyinstaller.org/en/stable/), execute this.
```
cd path\to\mo-crossplatform\
pyinstaller main.py
```
That's it right? We have our exe, nothing else to do?
Nope, it needs some of the png files.
Here's a list of each file you need to put in:
* background.png
* idle.png

Without it, MO CP would crash.
![listen](https://user-images.githubusercontent.com/65928867/190009430-69fc662e-df5b-45be-9cc0-b92dd168e400.png)
