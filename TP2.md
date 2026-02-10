# TP2

<img width="628" height="256" alt="image" src="https://github.com/user-attachments/assets/0ec3fbe0-ec28-4d2a-bc01-64868e4394fa" />

--> docker run  -p 80:80 \
			--name web \ 
			--mount type=bind,source="$(pwd)"/html,target=/usr/share/nginx/html/ \ 
			custom-nginx

--> pour lier 2 docker
<img width="1364" height="257" alt="image" src="https://github.com/user-attachments/assets/05cff67c-624a-4d1a-951b-7f5fe8bd5342" />

-->pour connecter au docker qui tourne
<img width="635" height="29" alt="image" src="https://github.com/user-attachments/assets/5f1b586c-dec6-4b43-bcf0-968af7e7dfa3" />

--> docker run --net=my-net --name=web2 nginx-tp1   (pour connecter a un reseau)

--> docker-compose.yaml (pour tout faire dans unichier) puis config dedans
--> si pas telecharge "sudo apt install docker-compose"
