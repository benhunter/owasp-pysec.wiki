
### List of files with possible unchecked return values in I/O functions

#### Python Version: 2.6.9 

##### Source file: './Modules/mmapmodule.c'

```
lseek(fileno, 0, SEEK_SET);
```

##### Source file: './Modules/ossaudiodev.c'

```
ioctl(fd, SNDCTL_DSP_cmd, &arg)
```

##### Source file: './Modules/posixmodule.c'

```
closedir(dirp);
closedir(dirp);
closedir(dirp);
ioctl(slave_fd, I_PUSH, "ptem"); /* push ptem */
ioctl(slave_fd, I_PUSH, "ldterm"); /* push ldterm */
ioctl(slave_fd, I_PUSH, "ttcompat"); /* push ttcompat */
dup2(oldfd, tgtfd);
fcntl(stdio[i].handle, F_SETFD, stdio[i].flags | FD_CLOEXEC);
fcntl(p_fd[0].wr, F_SETFD, i | FD_CLOEXEC);
fcntl(p_fd[1].rd, F_SETFD, i | FD_CLOEXEC);
fcntl(p_fd[2].rd, F_SETFD, i | FD_CLOEXEC);
dup2(stdio[i].handle, i);
fcntl(i, F_SETFD, stdio[i].flags);
fcntl(fd, F_SETFL, flags | O_APPEND);
fcntl(fd, F_SETFL, flags);
```

##### Source file: './Modules/signalmodule.c'

```
write(wakeup_fd, "\0", 1);
```

##### Source file: './Modules/socketmodule.c'

```
ioctl(s->sock_fd, FIONBIO, (caddr_t)&block, sizeof(block));
ioctl(s->sock_fd, FIONBIO, (unsigned int *)&block);
fcntl(s->sock_fd, F_SETFL, delay_flag);
```

##### Source file: './Modules/zipimport.c'

```
fseek(fp, -22, SEEK_END);
fseek(fp, header_offset, 0);  /* Start of file header */
fseek(fp, header_offset + 10, 0);
fseek(fp, header_offset + 42, 0);
fseek(fp, file_offset, 0);
fseek(fp, file_offset + 26, 0);
```

##### Source file: './Parser/intrcheck.c'

```
write(2, message, strlen(message));
```

##### Source file: './Python/dup2.c'

```
dup2(int fd1, int fd2)
```

##### Source file: './Python/import.c'

```
fseek(fp, 4L, 0);
```

