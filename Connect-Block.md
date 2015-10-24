![standardfirmata](https://github.com/MrYsLab/rb4s/blob/gh-pages/images/connectBlock.png)

Before executing a program, the connect block must be executed once and only once. This block establishes a Websocket connection between the rb4s server and the ScratchX extension web page.

You may need to place a short "wait" block after the connect block to allow the WebSocket to be established.

![standardfirmata](https://github.com/MrYsLab/rb4s/blob/gh-pages/images/connect2.png)
