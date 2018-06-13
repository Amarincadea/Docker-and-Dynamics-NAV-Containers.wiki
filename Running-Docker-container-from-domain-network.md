# Running Docker container from domain network
### Consider there is microsoft/bcsandbox image and running in the container. which is accessible from specified URL.
`docker run -h IN01N289 -m 3G -e ACCEPT_EULA=Y -p 8080:8080 -p 443:443 -p 7045-7049:7045-7049 microsoft/bcsandbox`
Where 
* -h IN01N289 is the host machine name.
* -m 3G is for allocating 3GB of memory to run container
* -e ACCEPT_EULA=Y is for accepting the licence agreement.
