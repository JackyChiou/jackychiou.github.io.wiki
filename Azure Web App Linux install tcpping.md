Azure Web App Linux install tcpping

1. To install tcptraceroute
    ```
    apt-get install tcptraceroute
    ```
2. Download tcpping from the web.

    ```
    cd /usr/bin
    wget http://www.vdberg.org/~richard/tcpping
    chmod 755 tcpping
    ```
3. Using tcpping

    ```
    tcpping www.cnn.com
    ```
![](images/20191119/1.png)

HTH. By Jacky 2019-11-18