# Projeto 1

## Transmissão e recebimento de imagem


O projeto 1 da disciplina de Camada Física da Computação teve por objetivo conectar dois computadores através de um Arduino e transmitir um arquivo de tamanho definido entre os dois. Para tanto, utilizou-se o método de comunicação [LoopBack](https://github.com/Insper/Camada-Fisica-Computacao/wiki/Hardware---Comunica%C3%A7%C3%A3o-modo-LoopBack).


O funcionamento do programa é simples. O arquivo `aplicacao.py` deve ser iniciado através do comando de terminal `python aplicacao.py`; e um papel (Client ou Server) deve ser selecionado.

* Client: seleciona um arquivo e transmite-o para o Server.
* Server: fica sempre pronto para receber um arquivo.

O diagrama a seguir, exemplifica essa relação:  
 
![Imgur](http://i.imgur.com/Bd5pbHv.png)  

Essa dinâmica pode ser resumida em 4 camadas principais de funções: Aplicação (Client e Server), Enlace (Enlace, EnlaceRx, EnlaceTx), Física e Meio. 
* A camada **Aplicação** é aquela que contém o Client e o Server, os quais controlam a programação e são a saída e a entrada do arquivo, respectivamente. 
* A camada **Enlace** é responsável por tornar o canal de comunicação entre o Client e o Server confiável, sendo que o EnlaceRx é para o recebimento e o EnlaceTx é para a transmissão dos arquivos. 
* A camada **Física** é responsável por serializar e desserializar os dados, enquanto que o Meio pode ser visualizado como um fio que conecta a camada Física do Client com a do Server.  

![Imgur](http://i.imgur.com/KGbC4er.png?1)