## Arduino

Primeiramente, conecte os LEDs da seguinte maneira:


Função do LED | Porta Digital
--------- | ------
Direita     | 13
Esquerda    | 12
Frente    | 11
Trás  | 10

Após isso, passe o [código](https://github.com/ingridmiranda/TCC/blob/master/arduino/serial_communication/serial_communication.ino) e conecte o cabo USB no computador.

## Teste em tempo real

Rode o [código](https://github.com/ingridmiranda/TCC/blob/master/facial_landmarks_webcam.py). No qual, será visto apenas a imagem da webcam e o acendimento dos LEDs.

## Teste com interface gráfica

Execute o [código](https://github.com/ingridmiranda/TCC/blob/master/webcam_interface_integration.py). Com ele, será possível observar a interface gráfica, ilustrando as unidades de ação (AUs) correspondentes e os quatro comandos. Além disso, pode-se observar também o acendimento de LEDs.