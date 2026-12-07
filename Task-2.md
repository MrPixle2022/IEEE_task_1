# Task-2

to create a cloud use the good-old `mkdir`:

![mkdir](./imgs/mkdir.png)

to enter it use `cd <dist>`:

![cd](./imgs/cd.png)

and to create a newfile use `touch <file-name>.<extension>`:

![touch](./imgs/touch.png)

we can open that file in any text editor (ONLY VIM), and we would writ the following:

```bash
#!/user/bin/env bash

echo "Welcome to IEEE Cloud Circle!, $(date)"
```

now we make the file executable using `chmod +x`:

![chmod](./imgs/chmod.png)

and run it:

![output](./imgs/output.png)
