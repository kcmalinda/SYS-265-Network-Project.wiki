**Before continuing, make sure you can SSH into the Ubuntu Machine
Click the link attached for steps: [Connect The Ubuntu Machine (mgmt02](https://docs.google.com/document/d/1CPmQF5zyoC6lTuB6H6kB81iuWd6M9FMledmoYL0ou-o/edit?usp=sharing)


***

## Docker Setup:

* sudo apt update
* sudo apt install apt-transport-https ca-certificates curl software-properties-common
* curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
* sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
* apt-cache policy docker-ce
* sudo apt install docker-ce
* sudo systemctl status docker
* sudo usermod -aG docker ${Name}
* su - ${Name}
* groups
    **Output**
     * Name sudo docker
     * sudo usermod -aG docker username

* systemctl status docker
* docker version
* sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
* sudo chmod +x /usr/local/bin/docker-compose
* docker-compose --version

***


## Install the Apache Web Server:

* sudo apt update
* sudo apt install apache2
* sudo ufw app list
* sudo ufw allow 'Apache'
* sudo ufw status
* sudo systemctl stat
* hostname -I

<img width="582" alt="Screen Shot 2024-05-03 at 10 52 05 PM" src="https://github.com/kcmalinda/SYS-265-Network-Project/assets/70920308/41b8be4b-b24a-497c-a07b-f7f36608acfa">


***


## Installing IPFS

In the ubuntu machine:

Download the library:
* wget https://dist.ipfs.tech/kubo/v0.27.0/kubo_v0.27.0_linux-amd64.tar.gz
* Unzip the file you downloaded:
* tar -xvzf kubo_v0.27.0_linux-amd64.tar.gz


* x kubo/install.sh
* x kubo/ipfs
* x kubo/LICENSE
* x kubo/LICENSE-APACHE
* x kubo/LICENSE-MIT
* x kubo/README.md
* Move the contents into the kubo folder
* cd kubo
* Run the install script
* Sudo bash install.sh
* Check if the install resolves as normal
* ipfs –version


<img width="653" alt="Screen Shot 2024-05-03 at 10 54 54 PM" src="https://github.com/kcmalinda/SYS-265-Network-Project/assets/70920308/34d70548-9f5f-4ca1-86d3-22cafa9c8d36">


Using IPFS:

* Open another terminal window and start the ipfs daemon
* Ipfs daemon


* After a few moments, you’ll eventually see something like this:

<img width="644" alt="Screen Shot 2024-05-03 at 10 58 41 PM" src="https://github.com/kcmalinda/SYS-265-Network-Project/assets/70920308/b836152b-c514-4f9c-b4a7-9850d11d3063">


* Move to the original terminal window
* See the IPFS addresses of your peers
* Ipfs swarm peers

<img width="626" alt="Screen Shot 2024-05-03 at 10 57 38 PM" src="https://github.com/kcmalinda/SYS-265-Network-Project/assets/70920308/9dfdc600-144d-4d6a-ac72-2852b3ae9d11">

Lets show off an example of a node. Lets grab a picture of a spaceship

* ipfs cat /ipfs/QmSgvgwxZGaBLqkGyWemEDqikCqU52XxsYLKtdy3vGZ8uq > ~/Desktop/spaceship-launch.jpg
* Create a file to add to your node
* echo "meow" > meow.txt
* Add this file to your ipfs node
* ipfs add meow.txt
* Output should look similar to this:
  ### **_We used car.txt in OUR screenshot_
<img width="608" alt="Screen Shot 2024-05-03 at 11 00 51 PM" src="https://github.com/kcmalinda/SYS-265-Network-Project/assets/70920308/4d085e47-b954-4e24-9f80-ea51d9362901">



You can view the objects in the node you created using the long phrase, also known as the CID using curl
curl “https://ipfs.io/ipfs/<CID>”
You can even see them on your local gateway
curl “http://127.0.0.1:8080/ipfs/<CID>”

## HIGH-LEVEL ARCHITECTURAL DRAWING OF IPFS:
<img width="614" alt="Screen Shot 2024-05-03 at 11 03 22 PM" src="https://github.com/kcmalinda/SYS-265-Network-Project/assets/70920308/00797d86-6f60-48a6-ad21-84ac920547fa">



***
