## Arquitetura e Funcionamento

  De acordo com Kurose, um **dispositivo gerenciado** é um equipamento de rede, incluindo seu software, que reside em uma rede gerenciada, como um hospedeiro, um roteador, ou qualquer outro elemento conectado a esta rede. Cada dispositivo gerenciado é composto por elementos de hardware e parâmetros de configuração, os quais quando sob administração de uma ferramenta de monitoramento são denominados **objetos gerenciáveis**. Os dados e informações colhidos sobre estes objetos durante o monitoramento são armazenados em uma Base de Informações de Gerenciamento – MIB. Completando o quadro, cada dispositivo monitorado também possui um **Agente de gerenciamento** de rede, o qual é responsável por realizar a comunicação com a **entidade de gerenciamento**.

No caso particular do Nagios, este atua sobre um servidor, agindo como a respectiva entidade de gerenciamento, podendo monitorar hosts e serviços integrados a rede, os quais tenham instalados em seu sistema os pluguins que o auxiliam na coleta de dados. Estes plugins por sua vez, se identificam no papel de Agente de gerenciamento, ou seja, o processo sendo executado, por linha de comando, no dispositivo gerenciado para coletar as informações requisitadas pelo servidor central. Essa arquitetura modular baseada em plugins utilizada pela ferramenta torna o processo de monitoração organizado e escalonável. Permitindo que administradores de rede possam facilmente adptar o uso do Nagios as particularidades da rede, criando plugins específicos para os seus problemas e para diversas aplicações.

A checagem de serviços é realizada de maneira paralelizada, assim, não há possibilidade de um dispositivo não ser verificado por limitações de tempo. Também não há limites para o número de hosts a serem monitorados pela aplicação, a não ser pelo prório hardware do servidor em uso. 

O serviço de monitoração oferecido é definido em arquivos, abaixo encontra-se os principais arquivos de configuração e suas respectivas funcionalidades:

* nagios.cfg
* resource.cfg - Armazena as variáveis que facilitam o acesso às chamadas aos plugins, podendo as mesmas serem personalizadas.
* service.cfg - Identifica os serviços que serão monitorados e as métricas aplicadas a cada um dos dos clientes.
* host.cfg - Define os clientes que serão monitorados, podendo também agrupá-los de forma a organizar melhor a visão lógica da rede e simplificar as notificações.
* contact.cfg - Parâmetros em relação ao responsáveis pela rede que receberão as notificações.
* timeperiods.cfg - Delimita o periódo de tempo no qual é válido realizar a verificação da rede e enviar notificações sobre o estado da mesma.
* command.cfg - Configuração dos comandos usados para monitoramento dos hosts.
* CGI.cfg - Arquivo de configuração das permissões de usuários

Os registros dos dados coletados durante o monitoramento podem ser armazenados em um banco de dados ou em um arquivo de texto no formato de log. Esta última opção caracteriza-se por ser mais simples de implementar, contudo é mais lenta no acesso aos dados para gerar os relatórios e mais árduo a extração de dados personalizados. O banco de dados, por sua natureza, caracteriza-se por ser mais eficaz no tratamento de muitos dados.

A implementação de um software como tal facilita a resolução de problemas diversos como conectividade e integração de plataformas, além de permitir ao administrador da rede detectar falhas antes que os próprios usuários as percebam. Tornando mais eficiente o processo de gerenciamento e manutenção da rede.  O Nagios percorre a rede procurando possíveis warnings e estados críticos, podendo ser configurado para enviar mensagens via SMS, e-mail, pager ou outros meios para os administrados, ou mesmo para um grupo específico de responsáveis dependendo do problema encontrado.