This is based on 
[https://www.baeldung.com/linux/ssh-private-key-git-command](https://www.baeldung.com/linux/ssh-private-key-git-command)

Change ~/.ssh/config

```
$ cat ~/.ssh/config
Host github-work
    HostName github.com
    IdentityFile ~/.ssh/id_rsa_work

Host github-personal
    HostName github.com
    IdentityFile ~/.ssh/id_rsa_personal
```

Then, github-personal and github-work will resolve to github.com

now when working on a work project:
```
$ git clone git@github-work:corporateA/webapp.git
```

when working on a personal project
```
$ git clone git@github-personal:bob/blog.git

```