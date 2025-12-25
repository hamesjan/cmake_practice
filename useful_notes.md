These notes are for navigating things around the terminal.

This pulls a fresh ubuntu image and makes a container named my-container-name

```
docker run -it --name my-container-name ubuntu bash 
```

downloads whatever is in URL to current directory 

```
curl -LO [URL]
```


Adds cmake_practice bin file to path, adds it into bashrc.

```
echo 'export PATH="$HOME/cmake_practice/cmake-4.2.1-linux-x86_64/bin:$PATH"' >> ~/.bashrc
```

shows storage

```
df -h
```

# For a standard .tar file:
tar -xvf filename.tar

# For a .tar.gz or .tgz file (gzip compressed):
tar -xzvf filename.tar.gz

# For a .tar.bz2 or .tbz2 file (bzip2 compressed):
tar -xjvf filename.tar.bz2

# To extract to a specific directory (e.g., /tmp/myfolder):
tar -xvf filename.tar -C /tmp/myfolder