Os serviços ofertados por esta ferramenta ocorrem por meio de algortimos de verificação para avaliar o desempenho dos serviços prestados. O Nagios permite analisar tanto hosts quanto serviços  e realizar desde monitoramentos simples, como identificar se um dispositivo está conectado a rede por meio do PING, a monitoramentos mais complexos, como uso da CPU e outros hardwares em questão. Dentre os protocolos que podem ser moitorados pelo Nagios tem se como exemplos SMTP, POP3, HTTP, NNTP e ICMP. 

Um protocolo particular que merece ser mencionado, é o SNMP – Simple Network Management Protocol que atua como um agente de monitoração. Neste protocolo a entidade de monitoramento envia um OID – Object Identifier para o equipamento monitorado, visando obter diversas informações sobre o seu funcionamento, dentre elas estão:

* Uso de CPU;
* Uso de Memória;
* Configurações de rede;
* Atividade de rede (Download e upload);
* Usuários conectados;
* Serviços ativos.

Outras funcionalidades também oferecidas pela aplicação consistem na capacidade de definir a rede hierarquicamente, e de definir tratamentos de eventos para situações pré-determinadas ou para resoluções pró-ativas  de problemas. Além do mais, com base na toplogia da rede registrada pela aplicação, se ela identifica que um host só pode ser acessado por um determinado roteador da rede, e em algum momento este roteador cai, o Nagios reporta que o sistema está inatingível e para de gerar novos pedidos de verificação, para não sobrecarregar a rede.

O Nagios tabém coordena todas as tarefas de monitoração, a periodicidade de verificação, limita o tempo de execução de uma tarefa, seleciona os usuários que serão notificados e gera relatórios. Os relatórios são contém o intervalo de duração de cada problema, a porcentagem de tempo que o serviço esteve em funcionamento, histograma de um dispositivo gerenciável e filtragem de alertas por grupos os horas de serviços.

A aplicação dá também suporte a implementação de monitoramento distribuído ou redundante por meio do Nagios. O primeiro consiste em instalar vários servidores de monitoramento pela rede, os quais se comunicam com os agentes gerenciados acerca da coleta de dados, e enviam os mesmos para o servidor-mestre. Permite também monitoramento adaptativo, sendo possível alterar parâmetros de configuração sem ter que reinicializar a aplicação.
