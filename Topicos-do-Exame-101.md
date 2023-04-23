Arquitetura de Sistema - Estes objetivos cobrem todos os fundamentos de configuração que são comuns em todos os tipos de hardware no sistema, gerenciando os processos de boot, e modificando os runlevels do sistema e o shutdown ou reboot através das linhas de comando. 

Instalação do Linux - O objetivo deste topico é inclui os básico obtendo o LSB- nas distribuições Linux, que são instaladas. Incluem o particionamento de deives, instalação ou escolha de gerenciadores de boot, gerenciando bibliotecas de compartilhamento, e usando o Debian dpkg e a familia apt de comandos do RPM e o Yellowdog Updater Modified (YUM) pakage management systems.

GNU and Unix Comands - este é um tópico com grande possibilidade de cair, e uma das ferramentas de comandos mais utilizados no padrão de sistema Linux. Os objetivos detalham o trabalho das linhas de comando, processando strems de textos e usnado linha de comando, gerenciando arquivos, manipulando prioridades de tarefas, e uando expressões regulares, e editando arquivos com o Vi, Lilo, syslog, e runlevels.

Devices, Linux, Filesystems, e padrão de Hierarquia de Filesystems - O objetivo deste topico incluem a criação de partitions e filesystems, integridade de filesystem, montagem, quotas, permissões, ownership, e file location tasks. 

Como podemos ver na tabela 1, pode-se percer que não necessariamente há uma sequencia. Os numeros dos topicos não necessariamente devem estar em sequẽncia. 

Arquitetura de Sistemas

Determinando e Configurando Configurações de Hardware

A configuração do Linux PC ( ou outro sistema operacional) requer alguma familiaridade com dispositivos instalados no sistema de configuração. Itens como modens, placas seriais, portas paralelas, adaptadores de rede, SCSI adaptadores, hard drives, controles de USB, e placas de son. Alguns destes aplicativos requerem manual de instalação quando ocorre algum tipo de conflito. O restante da configuração do sustema de hardware é feito pela Bios.

BIOS 
A BIOS é responsavel por trazer todos o sistema de hardware no qual o boot possibilita que o sistema operacional possa funcionar. A BIOS possibilita o teste de memória e outros dispositivos.

Data e hora
Uma das funções básicas da BIOS é gerenciar o relógio da placa de hardware. ESte relógio inicialmente configura a BIOS e possibilita a mudança da hora. 

Discos e dispositivos de boot

Outra configuração fundamental é requisitada nas configurações da BIOS é a seleção de armazenamento de dispositivos. Muitos dos sistemas são disponíveis para configurar muitos dos hardwares automaticamente. Porém, para as BIOS mais antigas, pode ser necessário o manual de configuração. 

A maioria dos PCS tem três tipos de medias bootaveis: O HD interno (IDE ou SCSI), o CD-ROM drive e o Floppy disk. Depois da inicialização, a BIOS procura o sistema operacional ( ou o carregador do sistema operacional, como por exemplo o LILO). Por padrão, algumas configurações de BIOS possibilitam que o booting possa ser feito do floppy ou do CD-ROM primeiro, então a configuração do hard disk, pode ordenar a configuração da configuração da BIOS.

Por padrão, algumas BIOS que placas mães, ajudam a suportar o booting através de dispositivos de rede como por exemplo, o NIC com o ROM bootavel. Isto é geralmente usado quando o booting disckless workstations como o Linux baseado em terminal. 

Usando o /proc filesystem

Quando instalamos um novo sistema operacional linux, este irá verificar quais os tipos de recursos 


