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

Quando instalamos um novo sistema operacional linux, este irá verificar quais os tipos de recursos existem na máquina. O /proc filesystem, o kernels status repository, contem as informações. O proc files, interrupts, dma, e o ioports, mostra como o sistema de recursos são utilizados. Este arquivos podem não mostrar dispositivos até que os arquivos de dispostivos estejam abertos. Isto poderá ser um problema difícil de solucionar até que os conflitos estejam resolvidos. The following is an example
of /proc/interrupts from a dual-CPU system with an Adaptec dual-AIC7895 SCSI controller:

ver primeira imagem página 9 

Universal Seiral Bus (BUS) é um tipo de interface usada para conectar varios tipos de periféricos, que possibilitam o funcionamento de cameras, scanners, cameras digitais, impressoaras. O USB possiblita a configuração de dispositivos. 

Topologia do USB
Os dispositivos USB são conectados a arvore do host como algum numero de dispositivo. O lsusb command pode ser usado para ver quais os dispositivos são fisicamenteconectados ao Sistema Linux.

#lsusb -t 

Controles de USB

Existem três tipos de USB host controllers:

1) Open Host Controller Interface (OHCI)
2) Universal Host Controller Intercface (UHCI)
3) Enhanced Host Controller Interface (EHCI)

OHCI e UHCI são controles que possibilitam o boot do USB

# Lsdev

O lsdev command mostra a informação sobre o seu sistema de hardware, como interrupções, endereço de portas I/O ports. O Commando é usado para obeter informações para instalação de dispositivos que possibilitam que o hardware evitando conflito de endereço. Este comando usa o DMA files in /proc para também mostrar o I/o adresses e o IRQ e o DMA channel information.
Não há opções para o lsdev.

O lsdev é muito simples, similar ao lsmod. Lista as informações nas colunas: device name, DMA address, IRQ address, e o I/O ports. 

Lspci Descrição. O comando mostra informações sobre os PCIs buses e a instalação dos PCI devises. Estas informações são encontradas inicialmente no /proc.


opções:

-t  mostra o diagrama de arvore, as pontes, os dispositivos e a conexões entre eles. 

- vv  Very verbose mode.

Manipulando os Modulos

Os modulos são dinamicamente linkados no kernel quando este é carregado. Muitos dos kernel Linux podem ser gerenciados e feitos automaticamente. Porém, muitas vezes é necessário para você manipular os modulos por você mesmo, e você poderá fazer isto atraves de scripts. Por exemplo, se você tiver dificuldade com algum driver, você poder pegar este recurso em uma nova versão de driver, compilando, inserindo um novo módulo no kernel. Os comandos listados na seção podem ser usados para inserir, remover modulos. 

#lsmod 
Para cada modulo de kernel que é carregado, mostra-se o nome, tamanho. E

#insmod 
Insere um modulo em um kernel corrente. O modulo é colocado automaticamente e inserido. 

opções:
- s
   direct output to syslog em vez de stdout

-v 
   set verbose mode

Exemplo:
     O msdos sistema de arquivos é instalado dentro do kernel. Neste exemplo, o kernel foi compilado com um suporte modular para o msdos sistema de arquivos. Uma tipica configuração para a distribuição linux i386 hardware. para verificar se existe este modulo, verifique a existência do /lib/module/kernel-version/fs/msdos.o:

#insmod msdos

# echo $?
Este comando insmod msdos. 

#rmmod

É usado para remover os modulos de um kernel. Você poderá logar no superuser para remover modulos. 

opções:

-a Remove todos os modulos não usados.

-s Direciona para fora o syslog em vez do stdout

#modinfo

Decrição:

Mostra informação sobre o modulo.

opções:

-a Mostra o autor do módulo.

-d Mostra a descrição do modulo.






-p Mostra o tipo de parametro que o modulo suporta.

#mpodprobe

Da mesma forma que o insmod, modprobe é usado para inserir modulos. De fato o modprobe adiciona no insmod novas funcionalidades. 

Opções mais frequentemente utilizadas:

-a  Carrega todos os modulos. Quando usado com o -t moduletype, todos as restrições para os modulos em motuletype directory

  
Capítulo 4

Mudança de Runlevel e Shut Down ou Sistemas de Reboot. 

Parametros de Boot-time Kernel

Por padrão, o sistema dos parametros do kernel são configurados no arquivo de configuração do boot loader (/etc/lilo.conf ou boot/grub/menu.lst e boot/grub/grub.conf no Red Hat e algumas outras distriuições). Porém, o kernel Linux também tem a habilidade para aceitar informações do boot time da interface de comandos do kernel. Você poderá acesssar o kernel através da linha de comando instalada no boot loader. Quanto ao seu sistema de boot, você poderá interromper o padrão do processo de boot quando o boot loader mostrar e especificar os parametros de kernel desejados. 

O parametro de kernel parece similar aos argumentos que são dados ou opções para o programa durante as execuções da linha de comando. 

Por exemplo, vamos dizer que você quer o boot como uma partição de root. Você utiliza o seguinte comando:

Lilo: linux root=/dev/hda9

Este comando boot a kernel e dá o valor padrão de /dev/hda1 pata /dev/hda9 para o sistema de root.

Introdução a configuração de Modulo

Os linux modernos são modulares, e estes comulos de codigo são tradicionalmente modulares, e estes modulos são compilados dentro do kernel e são baixados a medida que são necessáios. Os módulos são separados do kernel e podem ser inseridos e removidos pelo superusuario se necessário. Porém, parametros que estão na configuração do boot loaders e nas linhas do comando afetam o kernel, eles não controlam os modulos do kernel.

Para enviar parametros para os modulos do kernel, eles são inseridos dentro do arquivo /etc/modules.conf como um texto (no passado estes arquivos de configuração eram /etc/conf.modules. 

Kernel boot-time messages

Como o Linux kernel boot, este da detalhes dos status do progresso e da forma das mensagens no console. Modulos que são carregados também vão para o campo status messages. Estas mensagens contem importantes informações que mostram a saúde e a configuração do hardware. Geralmente, tipos de mensagens poderão ser vistas:

1) identificação de kernel.
2) Memoria e Informação da CPU
3) Informação detectada no hardware, como ponteiros, portas seriais, e discos.
4) Partições e informações que são checadas.
5) Informações sobre as redes (inicialização)
6) Modulos do Kernel (output) para modulos que são carregados no boot time.

Estas mensagens são mostradas no sistema de console no boot time, mas geralmente passam rapidamente na tela para serem vistas. Estas mensagens são também logadas para o disk e podem ser facilmente vistas usando o comando dmesg, que mostra as mesnagens que foram logadas até o último sistema de boot. Por exemplo, a vista das mensagens da ultima sequence de boot, simples pipes para o output do dmesg to less:

# dmesg | less
 
É comum usar também o dmesg para o dump boot messages para um arquivo no qual poderá fazer a inspeção depois, ou simplesmente redirecionar o o output:

# dmesg > bootmsg.txt

O buffer de kernel usado para o log messages que o dmesg mostra tem um tamanho fixo, este poderá perder algumas mensagens.

Revisando o sistema de logs

Para adicionar o kernel messagens, algumas das mensagnes de boot serão logadas usando o syslog system. Cada mensagem será encontrada no sistema de logfiles como /var/log/messages. Por exemplo, dmesg mostra as informações no adaptador de rede quando esta é inicializada. Porém, as configruações e o status do adaptador possibilita logar em /var/log/messages como o resultado do network statup. Quando se examina um boot debugging (atividade de boot debugging) no seu sistema, você precisa rever os dois tipos de informação syslogd ( estas informações são trabalhadas no capítulo 16).

Mudando os Runlevels e Shut Downs ou Sistema de Reboot.

O linux tem os mesmos conceitos de runlevels que a maioria dos sistemas Unix oferecem. Este conceito especifica diferentes formas de usar o sistema controlando cada um dos serviços que estão rodando. Por exemplo, um sistema que opera como web server é configurado como boot e inicia um processo como um runlevel designado para compartilhar dados, como Porém, o mesmo sistema poderá ser bootado dentro de outro runlevel usado para administração de emergencia, quando a maioria dos serviços básicos cairem, somente o web server não poderá rodar. 

Runlevels são especificados por integers 0 a 6. Runlevel 0 e 6 não são usados e eles especificam estados transitorios para o shutdown e reboot respectivamente. Quando o administrador fala para o Linux entrar no runlevel 0, o sistema operacional começa a limpar os procedimentos de shutdown. De forma similar, o usdo dos runlevels 6 fazem começar o reboot. Os runlevels podem ter pequenas diferenças entre Unix e Linux. 

Quando o Linux inicia o boot, o primeiro processo que inicia é o init. Fazendo começar outros processos. O init é responsável por coloar o sistema no runlevel padrão. Que pode ser usualmente o 2,3,ou o 5 dependendo da distribuição ou o usado em cada máquina. 

É importante notar que nos runlevels, como na maioria dos linux, são completamente configurados pelos usuário. Para o propósito do LPIC, é importante saber que o padrão dos significados de cada runlevel. 

Single User Mode

Runlevel 1, o single user runlevel, é a parte do sistema operacional que serve para a manutenção do sistema. Poderá servir para o single user mode, remote logins e para rede. O Single user é suado para configuração das tarefas do sistema. Uma razão para forçar o modo single-user é para corrgir problemas nos quais o filesystem foram corrompidos e o sistema não pode entrar automaticamente. 

Se você quer fazer com que o boot entre diretamente no single-user-mode, você poderá especificar o boot time com as linhas de comando do kernel através do boat loader. Por um instante, the Grub boot loader permite vocẽ passar arbitrariamente parametros para o kernel no momento do boot. Para que possa mudar o padrão do runlevel, e editar a linha que na qual o boot aciona o kernel através do Grub em um menu interativo, adicionando 1 na palavra single para o final da linha para indicar o single-user mode. Esses argumentos são interpretados pelos argumentos do kernel e são passados para o init process. 

Para mudar o single-user mode para um outro runlevel, você pode simplesmente alterar o runlevel mudando o comando como o init:

# init 1

Esta não é a forma preferida para fazer como que o sistema seja correntemente mudado para 1.

Uma visão geral do diretório /etc (Tree) e os init process

Para muitos, os runlevels listados não significam muito. O que importa é o que o init process faz como resultado das especificações do runlevel e que mudam os efeitos do sistema. As ações do init para cada um dos runlevels são derivadas do estilo de inicialização do sistema Unix V e são especificados em uma série de diretórios e arquivos de scripts que se encontram no /etc directory.

Quando o sistema linux começa, ele roda um numero de scripts em /etc para inicializar a configuração do sistema e realiza a troca de runlevels. A inicialização dos sistemas tecnos diferem entre as distribuições do Linux. Os exemplos nesta seção são tipicamente as do Red Hat. Em outras distribuições poderá parecer ser familiar. 

# /etc/rc.sysinit or /etc/init.d/rcs

No Red Hat-bsed systems, rc.sysinit é um sistema monolitico que inicializa o script. O Debian rcs script faz o mesmo trabalho ao rodar pequenos scripts colocados em dois diferentes diretórios. Em cada um dos casos, os scripts são lançados pelo init no boot time. Isto gerencia algums tarefas essenciais para preparar o sistema para o uso, como a montagem de sistemas. Este script é designado para rodar antes que algum systema possa ter começado. 

/etc/rc.local 

Not used on Debian-based systems. No Red Hat-based systems, este arquivo é um script que é chamado depois de todos os scripts init (depois de todos os sistemas daemons serem startados). Isto contém  a customização de local que afeta a inicialziação do sistema e possibilita uma alternativa para modificar outros scripts de init. Alguns adminsitradores preferem evitar a mudança no rc.sysint preferem evitar mudanças no rc.sysint porque algumas mudanças irão ser perdidas durante o upgrade.

/etc/rc 

Este arquivo é um script que é usado para mudar entre os runlevels. Isto não é oferecido no debian.

O job de inicialização e de parada do sistema de serviços (também conhecido como daemons, que são pretendidos para tudo que roda no no background, como os web servers) é manuseado pelos arquivos e links simbolicos em /etc/init.d e pelas series do de diretórios de runlevels específicos chamados de /etc/rc0.d através do /etc/rc6.d. Estes são usados da seguinte forma:

/etc/init.d

Este diretório contém scripts de inicialização e de shutdown para cada serviço do sistema. Por exemplo, o script /etc/init.d/httpd inicia o bourne shell que possibilita formar o sanity checks antes de começar ou parar o Apache web server. 

Estes scripts tem o padrão basico que forma e toma os armumentos singulares. Argumentos validos incluem palavras como start e stop. Alguns argumentos adicionais são as vezes aveito pelo script, exemples sao restart, status e as vezes reload ( para perguntar qual o serviço reler do arquivo de configuração sem sair). 

Administradores podem usar os scripts diretamente para start e stop services. Por exemplo, para restart Apache, um administrador poderá emitir comandos como estes:

# /etc/init.d/httpd stop
# /etc/init.d/httpd start

ou simplesmente:

# /etc/init.d/httpd restart

Também tem o efeito de enviar SIGHUP sinal de rodar o httpd processos, intruindo para inicializar. Sinais como o SIGUP são sobertos no capítulo 6. Se você adicionar um novo serviço através do pacote de gerenciamento  

#/etc/init.d/httpd reload

Isto tem o efeito de enviar o SIGHUP (sinal) pra rodar o processo httpd, instruindo para este inicializar. Sinais como o SIGHUP são convertidos no capítulo ¨. Se você tem um novo serviço através do pacote de gerenciamento de ferramentas como o rpm ou o dpkg, uma desses arquivos de inicialização podem ser instalados automaticamente para vocẽ. Em outros casos, você precisará criar um para você ou, como ultimo resort, ou colocar os comandos no rc.local file.

É importante relembrar estes arquivos que são apenas shell scripts que englobam as varias opções que são aceitas de diferentes daemons do Linux. Nem todos os daemons reconhecem os argumentos das linhas de comando stop, start, etc. Mas os scripts no /etc/init.d fazem com que seja facil gerenciar os daemons que estejam rodando pela padronização dos comandos que podem usar o controle então. 

Os diretorios /etc/rc0.d através do /etc/rc6.d  -  A inicialização dos scripts no /etc/rc0.d através dos /etc/rc6.d contém o link simbólico (soft) links para os scripts em /etc/init.d diretório. Estes links simbólicos poderão também ter arquivos, usando arquivos de scripts em cada um dos diretórios que poderão ser uma dor de cabeça administrativa, porque as mudanças para qualquer script de startup poderá significar a edição de multiplos arquivos. Quando o processo de init entra no runlevel N, este examina todos os links que estão associados no rcN.d diretório. A estes links podem ser dados nomes especiais que foram o KNNname e o SNNname, descrito como se segue:

K e S prefixos - Estas letras padrões para Kill e start, respectivamente. Cada runlevel define um estado no qual certos serviços podem rodar outros. O prefixo S é usado para marcar os arquivos para todos os serviços que estão rodando par o runlevel. O k é usado para todos os outros serviços, que poderiam não estar rodando.

NN - Sequencia de números. Esta parte do link name é de dois dígitos integer ( com um leading zero, se necessário). Isto especifica uma relativa ordem para que os serviços possam começar ou parar. A número mais baixo representa o primeiro script executado por init, e o maior número é o último. Não há regras para escolha destes números, mas isto é importante quando adiciona um novo serviço para estar certo de que isto começa depois de um outro que foi requerido e que já esteja rodando. 

Se dois serviços tem um número de ordem de inicialização identico, a ordem é indeterminada mas provavelemente alfabética. 

Name - por convenção, o nome do script pode ser linkado ao .init ,que não usa este nome, mas inclui uma forma de fazer manutenção fácil para humanos ler. Como um exemplo, quando o init entra para o padrão runlevel no boot time, todos os links com o K e o prefixo S in /etc/rc3.d irá executar em ordem para dar um número de sequencia (S10network, S12syslog, and so on). Links que começam com o S farão rodam um argumento único que começa com o lançamento dos respectivos serviços, e links que começam com o k irão rodar para argumentos simples  stop to stop para o respectivo serviço. Desde K veio antes de S alfabeticamente, o serviço k está parado antes do serviço S tenha começado. Depois que o últimop script foi executado, os requerimentos para runlevel 3 são satisfeitos.

Configurando o Default Runlevel

Para determinar o padrão runlevel no boot time lẽ-se a fonfiguração do arquivo /etc/inittab olhando para a linha que contém a palavra initdefault, que possibilitará olhar para:

id:N:initdefault:

No procedimento, N é uma numero valido de Runlevel, como o 3. Este número é usado para padrão runlevel para init. O script S no /etc/rcN.d (diretório) é executado para começar os serviços respectivos. Se você munda o padrão Runlevel para o seu sistema, isto irá mostrar em ordem para trocar o runlevel de padrão de texto login e o GUI loogin runlevel. Em muitos casos, nunca se muda o padrão de runlevel de 0 para 6, no seu sistema no boot para estado de uso.

Determiando o seu sistema de Runlevel

De tempo para tempo, você poderá estar certo de qual runlevel seu sistema esta. Por exemplo, você poderá estar logado no sistema Linux de um lugar remoto e não saber como está bootado ou mantido. Você poderá também precisar saber em qual runlevel seu sistema estava. 

Para determinar esta informação, use o commando runlevel. Isto irá mostrar de forma prévia e corrente runlevel como integers, separando por espaços, o padrão de output. Se não ocorre mudança de runlevel desde que o sistema foi butado, o runlevel anterior é mostrado como letra N. Para um sistema que estava no runlevel 3 e aogra esta no run level 5, the output is:

#runlevel
3 5

Mudando os runlevels como init e telinit

O init ou telnit comando mmanda sinais para o processo de execução init process, instruindo para mudar um determinado runlevel. Você poderá estar logado como superuser para usar o init command. 

Geralmente, você poderá usar o runlevel para mudar para as seguintes razões:

1) para encerrar os sistema usando o runlevel 0
2) Para ir para o single-user (modo) usando o runlevel 1
3) Para rebootar o sistema no using runlevel 6


#init

Sintaxe -> init n

Descrição - O commando coloca o sistema em um runlevel específico, n, wich que pode ser um integer de 1 através do 6. init também suporta S e s, que são equivalentes para o runlevel 1, e q, que chama o init to reler as configurações de arquivos, /etc/inittab

Exemplos:

Shut down immediately: 
# init 0

Reboot immediately:
# init 6

Go to single-user mode immediately:
# init 1

# init s

telnit -> O comando telinit poderá ser usado no lugar do init.telinit como um simples link to init, e os dois poderão ser usados.

System shutdown with shutdown

Quando o shutdown é inicializado, todos os usuarios que estão logados no em uma sessão de terminal são notificados que o sistema esta caindo. Para adicionar further logins são bloqueados para prevenir novos usuarios entrem no sistema quando estiver ocorrendo o shut down.

Sintaxe

shutdown (opçoes)  time (warning_message)

Descição

O comando shutdown traz a queda do sistema uma forma segura. Por padrão, isto faz com este entre no single-user mode. Opções podem ser usadas para o hatl ou reboot no sistema (em vez de).

O comando internamente usa o init como um argumento de runlevel apropriado para afetar a mudança de sistema. 

O mandatory time argument fala para o shutdown command quando se inicia o procedimento de shutdown. Isto pode ter a forma de um dias hh:m, ou isto pode levar um +n, quando n é um número de minutos para esperar. .time pode também ser a palavra now, no caso o shutdown processa imediatamente. 

Warning_message é enviada para os terminais dos usuarios para alertar que o shutdown irá tomar o lugar. Se o tempo especificado e de mais de 15 minutos, o comando espera até 15 minutos atém para fazer o shutdown desde feito o primeiro anuncio. Aspas não são necessárias no warning_message a menos que as mensagens incluam acaracteres especiais como os * ou '.

Opções Utilizadas frequentemente:

-f  Fast boot. 

-h Halt after shutdown

-k Dont really shut down, mas envie um aviso para todos

-r Reboot after shutdown

-F Force o filesystem a chear no next boot


# shutdown -r now  -> o reboot é feito de forma imediata sem avisar ninguém

# shutdown -r +5 system maintenance is required

# shutdown -h 23:59 -> the halt system just before midnight tonight


Capítulo 5 - A instalação do Linux e os Pacotes de manutenção:

Objetivo 1 - Design a Hard Disk Layout

Parte da instalação do processo para o Linux é realizar o design do hard disk partitioning scheme. Se você usa um sistema que reside em uma partição única, este passo poderá ser muito complicado para a sua instalação. Porém, há vantagens de particionar o sistema de arquivos para multiplicar as partições em multiplos discos. 

Você poderá encontrar mais detalhes sobre discos, partições, e sistemas de arquivos Linux. 

Alagumas considerações sobre o Sistema:

Uma varideade de fatores influenciam a escolha planejamento da escolha do disco, incluindo: 
1) A quantidade da escolha do espaço do disco.
2) O tamanho dos sistema.
3) No que o sistema poder ser usado.
4) E como os backups poderão ser utilizados.

Espaço Limitado de disco:

Alguns sistemas de arquivos e de partições guarda, dos dados dos usuarios para ser mantidos com o maximum de espaço livre. Quando é verificado uma quantidade física de espaço utilizado, o sistema de administração poderá ser forçado a fazer uma troca entre o numero de partições em uso e o espaço disponível de espaço. Encontrar a configuração certa depende do requerimento do sistema disponível nos recursos de sistema de arquivos.

Quando o espaço em disco é limitado, vocẽ pdoerá fazer opt para reduzir o numero de partições, thereby combinando espaço livre em single contiguous pool. Por exemplo, instalando Linux no PC com apenas 1 GB para espaço disponíveis de discos que poderão ser implementados usando apenas algumas partições.

/boot 

50MB. A small /boot filesystem na primeira patição garante que todo o kernel esta antes de 1024-cvlinder limit older kernel and BIOS.

850 MB. A large root partition holds everything on the system that is not in /boot.

swap  -> 100 MB

Em plataformas grandes, problemas funcionais como as estratégias de backup são requisição de tamalho de sistemas de arquivos podem ditar o layout de disco. Por exemplo, suponha que um servidor de arquivo possa ser construído com 100GB de arquivos executáveis para finalizar usarios via NFS. Cada sistema irá precisar de recursos para compartmentalizar varias partes da árvore de diretórios em sistemas de arquivos separados e poderão serão como estes:

/boot   -> 100 MB. Keep kernel antes de 1024-cylinder limit.

swap  -> 1 GB dependendo da RAM           -    500 MB Minimum

/usr   -> 4 GB. - todo os executáveis no /ust são compartilhados para workstation via red-only NFS

/var   -> 2 GB - Desde os arquivos de logs até uma partição própria

/tmp -> 500 MB. Desde os arquivos temporários até sua própria partição, 

/home -> 90 GB. Esta grande partição precisa de um grade espaço, que é oferecido para os usuarios e seus diretorios home de dados. 

Ao criar servidores, muito dos sistema são geralmente colocados em media redundante, como discos espelhados. Grande sistemas, como o /home, poderá ser arquivado em forma de array usando o controle de hardware.


Mount Point ( Ponto de Montagens)
Antes vocẽ poderia acessar os varios sistemas de arquivos e partições criados nos dispositivos de armazenamento, incialmente deve-se lista-los no no filesystem table. Este processo se refere a montar, e a diretório que voce esta montando é chamado de mount point. Você deve criar os diretorios que você irá usar para montar e verificar se eles realmente existem. Durane o sistema de inicialização, estes diretorios e os pontos de montagem podem ser gerenciados através do /etc/fstab que contém as informações sobre os sistemas de arquivo para montar quando o sistema de boot e os diretorios são montados.

Superblock

Um superbloco é um bloco existente em cada sistema de arquivos que contém metadados e informação sobre os sistemas de layout. A informação contém no bloco inclusivve os tipos, tamanhos e stats que motam o sistema de arquivos. O superblocl no Linux/Unix é equivalente ao sistema Microsoft, de locação de arquivos (FAT), que contém a informação sobre os blocos que contém o diretório (topo level directory). Desde a informação sobre os sistemas de arquivos ie importante no sistema de arquivos do linux, manter redundante a cópia do superbloco que pode ser usada para realizar o restore do sistema de arquivos caso ele seja corrompido.

MBR 
O master boot record (MBR) é um pequeno programa que contém informação sobre as partições do hard disk e load o sistema operacional. Este programa é localizado no primeiro setor do hard disk e nos 512 bytes. Se este arquivo sofre algum dano, o sistema operacional não pode realizar o boot. Além disso, é importante fazer o back up do MBR, e então pode-se refazer a parte do foi danificada e copia-la se for necessário. Para fazer o backup do MBR do hard drive e armazenar uma copia para o diretório /home, deve-se usar o comando dd. Um exemplo de um comando de backup é:

dd if=/dev/hda of=~/mbr.txt count=1 bs=512

The preceding exemple assumes that your hard drive is /dev/hda. With this comand you are taking one copy (count=1) consisting of 512 bytes (bs=512) from /dev/hda (if=/dev/hda) and copying it to a file named mbr.txt in /*home(of=~/mbr.txt).

If you need to restore the MBR, you may use the following command:

dd if=~/mbr.txt of=/dev/hda count=1 bs=512

Booting from USB device
Linux may be booted from a Live USB, similar to booting form a live CD.  Uma diferença entre bootar o USB em oposição ao CD é que a data no dispositivo de USB poderá ser modificada e armazenada dentro do sistpositivo de USB. 

SWAP Space

Quando você instala um linux você irá pedir para configurar o swap, ou a memória virtual, partição. Este disco especial é usado para armazenar temporariamente as partições da memoria principal que contém programas ou dados de programas que serão necessários constantemente, permitindo mais processos para executar concorrentemente. A velhas regras de linux par

Lilo

O Lilo é uma pequena utilidade para baixar o Linux kernel ( ou o boot sector ou outro sistema operacional) dentro da memória de inicialização. Uma programa que gera esta função é geralmente chamado de boot loader. Lilo consiste em duas partes:

O boot loader:

Este é o segundo estágio do programa que tem como objetivo encontrar o load do kernel. Este segundo estagio da operação porque o setor de boot do disco é tão pequeno que segura todo o programa de boot loader. O código é localizado no setor de boot e é compacto porque apenas a função de lançamento do segundo estágio reside no MBR ou a primeira partição do boot do hard disk. Este é o código que começa no tempo do boot pelo sistema BIOS. Ele é localizado na plataforma, no segundo estágio. O primeiro estágio reside no MBR ou na partição do hard disk. Este é o código que começa no tempo do boot loader e que reside em qualquer lugar no disco. O segundo estágio oferece ao usuário um prompt que permite o boot-time e a imagem do kernel selecionando opções, encontrando o kernel, que é carregado na memória.

Os comandos do Lilo

Também chamado de instalador de mapa, os comandos do lilo são usados para instalar e configurar o lilo boot loader. O comando lê a configuração do arquivo que descreve onde são encontradas as imagens do kernel, video information, o padrão do disco do boot. Isto codificada esta informação ao longo do disco físico e escreve os arquivos para que seja usado o boot loader.


O boot loader

O prompt lilo é designado para permitir você selecionar multiplos kernels ou sistemas operacionais que são instalados no computador e passam parametros para o kernel quandos estes são carregados. Pressionando a tecla Key at the Lilo prompt yields a lista de kernel permitem a imagem. Uma das imagens listadas irão estar padronizadad:

LILO: <TAB>
linux*    linux_586_smp  experimental

Abaixo de qualquer circunstâncias, você não irá precisar selecionar o kernel como boot time porque o Lilo não irá bootar o kernel  configurado como padrão durante o processo de instalação. Como sempre, se você criar um kerenl, have special hardware issues, or are operating your system in a dual-boot configuration, you may need to use some of Lilos options to load the kerenl ou o sistema operacional que você deseja.

The LiLo map installer and is configuration file

Antes que qualquer sequencia de boot você pode completar do seu hard disk, o boot loader e as informações deverá ser instalada pelo Lilo map utility. O comando Lilo escreve a porção que Lilo que reside no MBR, customizando para um sistema particular. Seu programa de instalação cra um MBR correto, mas você terá de repetir o comando manualmente se você construir um novo kernel por você mesmo. 

Lilo

Syntax

Lilo (options)

O lilo map instalado lê a configuração do arquivo e escreve o mapa do arquivo, que contém informação que é necessária para o boot loader para localizar a platadorma do Lixux Kernels ou outro sistema operacional.

Opções usadas frequentemente:

C config_file
       Read the config_file instead of the default /etc/lilo.conf

n map_file 
       Write map_file in place of the default as specified in the fonfiguration file

-q 
       Query the current configuration

-v     Increase verbosity



Lilo's configuration file contains options and kernel image information. Um array de opções é possibilitado. Alguns são globais, afetando o Lilo overal, porém outros são especificados para uma particular lista de imagem do kernel. Maioria das instalações báscias do linux são usadas apenas por algumas opções de configurações. 


Lilo Locations - Durante a instalação do Lilo, pode ser colocado também no setor de boot do disco ou na partição do root. Se o sistema é definido como Linux-only system, você não precisará se preocupar sore outros boot loaders, e o LILO pode seguramente colocar no setor de boot. Porém, se você está rodando sistema operacional você poderá colocar este boot loader no boot sector. Mulltiplo boot e multiplos sistemas operacionais estão fora do escopo da LPIC level 1.

GRUB

Uma forma simples de instalar o Grub e usar o grub-install script.

For exemplo, para instalar o Grub é usar o script grub-install.

Por exemplo, para instalar o grub no master boot record do primeiro hard drive no sistema invoke:

# grub-install (hd0)

Grub-install aparece no dispositivo de arquivo de mapa(/boot/grub/device.map por padrão), para determinar o mapa do BIoS drives para o dispositivo Linux. Se o arquivo não existe, ele irá mostrar ao guess que o dispositivo existe no sistema e agora eles poderão ser mapedados para o dispositivo da Bios. Se o grub install recebe incorretamente, apenas edite /boot/grub/device.map e retorne o grub install.

O dispositivo de arquivo de mapa contém algum numero de linhas neste formato:

(disk)  /dev/device

Então, por exemplo, no sistema que o floppy e o single SCSI disk,  o arquivo
  





















