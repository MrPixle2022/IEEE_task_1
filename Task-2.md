# Task-2

to create a cloud use the good-old `mkdir`:

![mkdir](./mkdir.png)

to enter it use `cd <dist>`:

![cd](./cd.png)

and to create a newfile use `touch <file-name>.<extension>`:

![touch](./touch.png)

we can open that file in any text editor (ONLY VIM), and we would writ the following:

```bash
#!/user/bin/env bash

echo "Welcome to IEEE Cloud Circle!, $(date)"
```

now we make the file executable using `chmod +x`:

![chmod](./chmod.png)

and run it:

![output](./output.png)
