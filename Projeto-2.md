# Projeto 2

## Criação de um protocolo

Esse projeto consiste na criação de um protocolo de comunicação entre o server e client do [Projeto 1](https://github.com/filipefborba/camadafisica2017-2/wiki/Projeto-1). Isso é realizado através do encapsulamento dos dados a serem enviados e recebidos num pacote que permite uma comunicação mais eficiente entre as partes.
A utilização de um protocolo é benéfica, pois:
* Minimiza erros de envio através de vários pacotes que são checados.
* Permite o envio de arquivos de tamanho desconhecido entre os papéis.

O controle desse pacote é feito através de um cabeçalho (HEAD) e um "fim de pacote" (EOF). Esse controle deve ser igual para os dois papéis, a fim de que haja a comunicação. Esse cabeçalho pode possuir informações importantes, como o tamanho total do arquivo, o tipo de arquivo, um contador para incrementar a cada pacote enviado, entre outras informações relativamente relevantes.

![Imgur](http://i.imgur.com/j4LqFLv.png)

No HEAD, temos:
* Constante Fixa (Int8ub)
* Tamanho do Arquivo (Int16ub)
* Tipo do Arquivo (Array)

Definida a quantiade de bytes reservada para o controle de pacote, podemos calcular o *protocol overhead*, expressa por:
*Overhead = Tamanho Total/Tamanho Payload*
O Overhead desse protocolo é, então, 100,028%.

Throughput é a definião de quão rápido um dado pode ser enviado numa rede, levando em consideração a taxa de envio (baudrate), o overhead de encapsulamento e de serialização. O Baudrate é a taxa em bits por segundo (bps) com a qual uma rede consegue trasmitir bits. A dos arduínos em questão é de 115200 bps.