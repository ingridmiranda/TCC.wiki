### Para instalar OpenCV:
* Seguiu-se os passos do seguinte site: https://www.pyimagesearch.com/2018/05/28/ubuntu-18-04-how-to-install-opencv/
* Após realizar o CMake apareceu o erro: "Add the installation prefix of "Qt5Core" to CMAKE_PREFIX_PATH or set
"Qt5Core_DIR" to a directory containing one of the above files", então usou-se o seguinte comando:
`sudo apt-get install qt5-default`
* Depois de todos os passos, ainda não foi possível importar o cv2, desse modo foi feito o comando:
`sudo apt-get install python-opencv`

### Para instalar VSCode:
* Entrou-se no site: https://code.visualstudio.com/download
* Escolheu-se a versão mais adequada ao sistema operacional da máquina (Ubuntu) e realizou-se o download
* Clicou-se no link baixado e seguiu-se com a instalação normalmente

### Bibliotecas adicionais
* Para adicionar comunicação serial com arduíno
```
sudo apt-get install -f python-serial
```

* Para adicionar biblioteca Tkinter:
```
pip install Pillow
pip install image
sudo apt-get install python-imaging-tk
```
