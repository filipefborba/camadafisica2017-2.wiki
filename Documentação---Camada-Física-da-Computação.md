# Projeto 1

## Transmissão e recebimento de imagem


O projeto 1 da disciplina de Camada Física da Computação teve por objetivo conectar dois computadores através de um Arduino e transmitir um arquivo de tamanho definido entre os dois. Para tanto, utilizou-se o método de comunicação [LoopBack](https://github.com/Insper/Camada-Fisica-Computacao/wiki/Hardware---Comunica%C3%A7%C3%A3o-modo-LoopBack).


O funcionamento do programa é simples. O arquivo `aplicacao.py` deve ser iniciado através do comando de terminal `python aplicacao.py`; e um papel (Client ou Server) deve ser selecionado.

* Client: seleciona um arquivo e transmite-o para o Server.
* Server: fica sempre pronto para receber um arquivo.

![Diagrama1](http://imgur.com/a/gJdC2)