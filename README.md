sudo apt update 
sudo apt-get install docker.io
sudo apt install git 
sudo apt install nano 
git clone https://github.com/bhavyeah06/E-ticketing.git
ls
cd E-ticketing 
nano Dockerfile
sudo docker build -t external .
sudo docker run -d -p 80:8087 external
