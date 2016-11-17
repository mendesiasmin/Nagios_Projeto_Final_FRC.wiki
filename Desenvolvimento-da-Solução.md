## Problema

Instalar e configurar corretamente a ferramenta, de forma que a mesma se torne capacitada para realizar o monitoramento da rede.

## Abordagem Utilizada e Dificuldades encontradas

A solução do problema pautou-se em vasta pesquisa sobre a ferramenta e a maneira correta de realizar a instalação e configuração da mesma. Seguido de várias tentativas falhas para tal, dado que há uma grande quantidade de informações disponíveis na Internet mas desatualizadas. Dados os principais erros encontrados durante a instalação, tem-se:

* Falha ao criar o **arquivo nagios.conf**

Ao tentar gerar a interface web, o sistema de instalação do Nagios buscou a pasta **/etc/httpd.conf/** referente ao servidor. Como o servidor utilizado pela equipe foi o Apache2, foi necessário alterar o local de criação do arquivo para **/etc/apache2/sites-enabled/**.

* Falha ao inicializar o Nagios por falta do arquivo nagios

Para contornar tal situação foi necessário criar o arquivo apartir do conteúdo disponível em **/etc/init.d/skeleton**. E adicionar as seguintes linhas para execução:

<pre>
DESC="Nagios"
NAME=nagios
DAEMON=/usr/local/nagios/bin/$NAME
DAEMON_ARGS="-d /usr/local/nagios/etc/nagios.cfg"
PIDFILE=/usr/local/nagios/var/$NAME.lock
</pre>

Além de alterar as permissões do arquivo através do comando:

$ sudo chmod +x /etc/init.d/nagios

## Resultados Obtidos

Após a instalação e correta configuração do servidor Nagios e seus respectivos Clientes, a equipe conseguiu simular o monitoramento em uma pequena rede, com dois computadores cadastrados no sistema Nagios. De forma que foi possível verificar o correto funcionamento de alguns serviços como HTTP e Ping nas máquinas em questão.
