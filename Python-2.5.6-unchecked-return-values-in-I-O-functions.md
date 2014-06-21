
### List of files with possible unchecked return values in I/O functions

#### Python Version: 2.5.6 

##### Source file: './Modules/ossaudiodev.c'

```
ioctl(fd, SNDCTL_DSP_cmd, &arg)
```

##### Source file: './Python/dup2.c'

```
dup2(int fd1, int fd2)
```
