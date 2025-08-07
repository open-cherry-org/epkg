# epkg - Simple package manager writed by noob
epkg - Thats a smallest possible package manager writed in python, thats working with github, and its mean:


working with github -> latest releases -> static using -> good stability of repository


## How to install?
```bash
$ git clone --depth=1 https://github.com/open-cherry-org/epkg
$ cd epkg
$ ./make.sh
```

## Structury
Epkg is cloning package into /tmp/<package> and building it by checking like `if user_input=="run.sh" then ./run.sh`, 


and have verifications to `run.sh`, `build.sh`, `ball`, `Makefile`, `make.sh`

### LICENSE
BSD-2-CLause license in /LICENSE
