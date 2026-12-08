# SmartCommit
Hi, I made this project because I got bored doing git commits with unstructured lazy messages so I thought that I might as well automate it. This tool uses ollama's small local models to create git messages and then commits them using subprocess.
This tool works on nearly any hardware, you just need a cpu, preferably a gpu but that's not needed and something around 8gb ram min (The tool itself only takes like 4gb though) and about 10gb of storage for this (downloading ollama models). After building the main project I just added the front which is just textwrapping and trying to make it clean.

## Development

1. Install the package 
```sh
pip (or pip3 on mac) install git-smart-commit-hridhay 
```

2. Run the tool on your command line or terminal
```sh
git-smart-commit
```

3. You're Done yayyyy!

4. Extra: If you want to edit my code
```sh
git clone https://github.com/hridhaycoder/SmartCommit
```

### Instructions

1. Type git-smart-commit in your code editor if you have changes to your git repo

2. Wait around 5-10 seconds

3. You get a message in a box, y to commit with that message, e to edit the mssage, q to exit, r to regenerate the message and m to change models

#### Notes

If you have any problems please reach out and email me so I can try to fix it, if you want you can also clone my code so that also works.

2hridhay@gmail.com