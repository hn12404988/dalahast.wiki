## dalahast on Docker


### Image

I built a image based on CentOS 7, and installed what dalahast need to have. You can find `Dockerfile` in this repository as well.
```
docker pull hn12404988/dalahast
```

### Manual
* Container constructed from this image doesn't initiate dalahast server yet, so you have to `/bin/bash` into the container.
```
docker run -itd --name=server_1 hn12404988/dalahast
```
* dalahast folder locate at `/home/dalahast`
* After the server_1 start to run, you need go to another wiki page [Initiate dalahast](https://github.com/hn12404988/dalahast/wiki/Initiate-dalahast), and follow **Step by Step** section.
