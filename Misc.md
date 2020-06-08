Test detector on RPi:

(echo -n '{"data": "'; base64 iamge_5.jpg; echo '"}') | curl -H "Content-Type: application/json" -d @-  http://127.0.0.1:5000/image