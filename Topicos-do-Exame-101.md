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

Not used on Debian-based systems. No Red Hat-based systems, este arquivo é um script que é chamado depois de todos os scripts init (depois de todos os sistemas daemons serem startados). Isto contém  a customização de local que afeta a inicialziação do sistema e possibilita uma alternativa para modificar outros scripts de init. 

Alguns adminsitradores preferem evitar a mudança no rc.sysint 













