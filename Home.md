# Help text

```
user@host$ bground --help
  bground {OPTIONS}

    This program changes the background of a Linux desktop.
    It takes a series of directories of images and a list of quotes, upon
    updating it places a random quote on a random image and sets the result as
    the background.

  OPTIONS:

      --license                         Show the license
      -h, --help                        Display this help text
      --version                         Show the program version
      -b, --bad-image                   Add the currently displayed image to the
                                        blacklist so that it will never be shown
                                        again
      -d, --bad-quote                   Add the currently displayed quote to the
                                        blacklist so that it will never be show
                                        again
      -u, --update                      Change the image and quote displayed
      -f[path], --add-images=[path]     Add a folder of images
      -e[path],
      --add-images-exception=[path]     Add a folder to the exception list
      -q[quote], --add-quote=[quote]    Add a quote to the database
      -r[path], --remove=[path]         Remove a folder from the database
```

