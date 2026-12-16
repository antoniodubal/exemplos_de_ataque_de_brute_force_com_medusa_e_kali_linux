# Exemplos de ataque de brute force com medusa e kali linux
Começando pela criação do ambiente da máquina virtual, não houve nenhuma dificuldade para instalação da VirtualBox, e também sem dificuldades para instalação do Kali linux, na máquina com o Metasploitable2-Linux apesar de ser ligeiramente diferente na hora da criação, também não houveram problemas. Após a instalação de ambas as VMs (virtual machines)

![Duas VMs instaladas](prints/captura_de_tela_(01)-as_duas_vms_instaladas.png)

Segue o processo de modificação/configuração de rede padrão para rede interna (host-only) clicando em configuração e depois em rede, selecionando a rede ligada como Placa de rede exclusiva de hospedeiro (hosty-only). 
![Configurando rede interna](prints/captura_de_tela_(02)-configurando_rede_interna_metasploitable2.png) 
![Configurando rede interna](prints/captura_de_tela_(03)-configurando_rede_interna_metasploitable2_(hosty-only).png) 

Após o mesmo processo de modificação/configuração de rede ser feito com a VM do Kali Linux 

![Configurando rede interna](prints/captura_de_tela_(05)-configurando_rede_interna_kali_linux_(hosty-only).png) 
![Configurando rede interna](prints/captura_de_tela_(06)-configurando_rede_interna_kali_linux_(hosty-only).png)

foi verificado o ip do servidor do da VM Metasploitable2 utilizando o comando ip a no terminal 

![verificando o ip](prints/captura_de_tela_(07)-obtendo_ip_metasploitable2.png) 

então usando o **nmap** para fazer a enumeração e ver as portas que estão abertas no alvo usando o comando:  
```bash
nmap --system-dns -sV -p 21,22,80,445,139 192.168.21.3
```
![verificando as portas abertas](prints/captura_de_tela_(16)-enumeracao_portas_abertas_para_ataque.png) 

Fiz um teste para verificar se o Kali linux consegue realmente a conecção com o ftp do servidor que vai ser atacado. No terminal usando comando ftp seguido do ip do alvo, em caso de erro do ip, volta com o aviso que não conseguiu conectar ao ip 

![teste de conecção erro de ip no ftp](prints/captura_de_tela_(08)-erro_ao_conectar_ip_kali_linux.png)

Em caso de sucesso ao conectar, aparece o aviso que está conectado ao ip, mas esperando o login e password

![teste de conecção com sucesso no ip ftp](prints/captura_de_tela_(09)-sucesso_ao_conectar_ip_kali_linux_aguardando_login.png)

Em caso de tentativa e erro no acesso, aparece o aviso que o login falhou 

![Erro login e senha no ip ftp](prints/captura_de_tela_(010)-erro_ao_logar_ftp_kali_linux.png)

é para esse caso que serve o ataque de brute force, para tentar conseguir os dados/credenciais para acesso e fazer o login.

Usando os conehcimentos prévios junto com os adquiridos até o momento, a ideia do projeto foi criar 3 usuários (alvos) no metasploitable 2, onde usando o kali linux e suas ferramentas, tentar buscar o acesso no sistema por meio de brute force. Esses 3 usuários alvos tem de diferença entre si o tamanho do número de caracteres em seus respectivos login e senhas. Para tornar isso mais realista, fiz um sistema simples de criação de login e senhas vulneráveis, baseado em senhas e logins vazados de estudos reais de vazamentos (estudo da nordpass com a lista de 200 passwords mais utilizados que foram vazados nos anos de 2019, 2020, 2021 e 2022, além de outras listas adquiridas utilizando a técnica de usar o google para obter informações reais na internet e mais exemplos), esse sistema será disponibilizado aqui [gerador de login e senhas vulneráveis](gerador_de_login_senhas/) para quem quiser utilizar (e também quem quiser melhorar os dados adicionando listas com senhas e logins fracas reais), consiste em um arquivo html com um sistema que possui senhas e logins, a maioria realmente coletados, que são escolhidos aleatóriamente para uso em personas/usuários falsos, para usar como alvo ou exemplos em outros tipos de estudos e abordagens.

As contas criadas com o login e senha conforme o sistema escolheu são 3 usuários alvo, que terão login e senha de no mínimo 4, 6 e 8 caracteres respectivamente. Antes da criação dos usuários, fiz o snapshot da VM do metasploitable para backup antes de modificar o sistema com a criação dos usuários 

![Fazendo o snapshot para backup do metasploitable](prints/captura_de_tela_(14)-salvando_snapshot_backup.png)  
![Fazendo o snapshot para backup do metasploitable](prints/captura_de_tela_(15)-salvando_snapshot_backup.png)

Após o backup, o primeiro alvo criado no metasploitable 2 foi o usuário Pedro, para isso utilizei o sistema de geração de login e senhas vulneráveis para criar o login e a senha que vão ser utilizadas por Pedro 

![Criando login e senha no sistema](prints/captura_de_tela_(11)-obtendo_login_e_senha_fracos_no_sistema_4_caracteres.png) 

Com o login e senha reais escolhidos pelo sistema, na VM do metasploitable, após logar com o usuário padrão (msfadmin) usei o comando:
```bash
sudo su
```
para deixar o usuário msfadmin como root e facilitar a criação dos novos usuários (comando sudo su no terminal, se deu certo, ao invés de ~$ no final do terminal, fica #) 
![Usuário root](prints/captura_de_tela_(18)-usuario_root.png) 

Agora já com o usuário root, usei os comandos:

```bash
useradd -m -d /home/pedro -s /bin/bash -c "Pedro" goku && passwd goku
```
Esse usuário (Pedro) tem o login diferente do seu nome no sistema, usei o comando useradd que criou o login goku, seguido pelo nome Pedro e a pasta /home/pedro. Para adicionar a senha o comando passwd goku já abre na hora pedindo Enter new UNIX password. É só digitar 1234 (a senha escolhida pelo sistema de senhas fracas), aperte Enter, digite 1234 novamente e aperte Enter, se tudo ocorreu bem 

![Usuário Pedro adicionado](prints/captura_de_tela_(17)-criacao_login_goku_1234_sucesso.png)

Testei logando na VM do metasploitable com o login e senha do usuário criado 

![Usuário Pedro login goku logando na VM do metasploitable](prints/captura_de_tela_(20)-logando_metasploitable_goku_1234.png) 
![Usuário Pedro login goku logando na VM do metasploitable](prints/captura_de_tela_(21)-logando_metasploitable_goku_1234_sucesso.png)

Com o primeiro usuário alvo já criado, voltando ao ambiente do Kali linux, foi preciso criar a lista de nomes e senhas para fazer o ataque de brute force com o medusa, então usando o comando:
```bash
echo -e "nomes" > login.txt
```

para gerar um arquivo .txt para inserir os nomes e o comando : 
```bash
echo -e "senhas" > senhas.txt
```
para gerar um arquivo .txt para inserir as senhas para o ataque 

![Criando arquivos txt para login e senhas](prints/captura_de_tela_(22)-criacao_do_login_e_senhas_txt.png)

![Criando arquivos txt para login e senhas](prints/captura_de_tela_(23)-arquivos_txt_criados.png)

Com os dois arquivos gerados, então preenchi os arquivos com dados coletados, em login foi injetado os dados do arquivo logins vazados exemplo.txt, nas senhas foi usado os dados do arquivo 500-worst-passwords.txt (dados escolhidos apenas para testes sabendo que nesses dados injetados, já existem os login e senhas dos usuários criados, mas sendo um bom exemplo a ser mostrado pois possuem bastante dados, tendo como base que quanto mais dados reais colhidos tiverem, mais chances de conseguir o acesso aos alvos)

![injetando dados em login](prints/captura_de_tela_(24)-injetando_dados_login.png)
![injetando dados em senhas](prints/captura_de_tela_(25)-injetando_dados_senhas.png)

Após criar as duas listas então, começo a usar o medusa com o comando: 
```bash
medusa -h 192.168.21.3 -U login.txt -P senhas.txt -M ftp -t 10 -F
```
Então iniciei o ataque (primeiramente com -t 8 mas posteriormente aumentei para -t 10 para aumentar a velocidade)

![iniciando o ataque brute force com o medusa](prints/captura_de_tela_(26)-medusa_primeiro_ataque.png)

como eu quero os dados de apenas um alvo nesse teste, e os arquivos .txt de login e senhas já são relativamente grandes, contendo muitos dados, utilizei o -F que, quando ele encontra o login e senha, ele para de procurar, sem ficar tentando todo o resto dos dados, o -t para aumentar o número de threads simultâneas e deixar mais rápido vasculhar os dados (lembrando que se aumentar muito, o sistema pode bugar, desde pular dados, deixar acertos pasarem batido ou mesmo fazer o sistema invadido bloquear), -U e -P maiúsculos para usar vários usuários e várias senhas respectivamente.

![ataque brute force com o medusa concluido](prints/captura_de_tela_(26)-medusa_ataque_goku_sucesso.png)

Essas tentativas posteriores ao sucesso mesmo com o -F são por conta do valor escolhido em -t, que basicamente escolho um valor para ser tentativas ao mesmo tempo pelo sistema, ou seja, como escolhi -t 10, vieram 10 respostas ao mesmo tempo e dentro dessas 10, uma deu certo.

Nos outros exemplos vou mostrar como usei -u e -p para buscar por usuário e senha específicos, simulando alguma situação hipotética em que consegui ou já tenho um dos dados, obtido em alguma nota, rascunho, anotações antigas, ouvindo parte de uma conversa, etc. Então na VM no metasploitable, crio os outros usuários usando o login e senha que foram sortedos no sistema de login e senhas vulneráveis

![Pegando o login e senha](prints/captura_de_tela_(12)-obtendo_login_e_senha_fracos_no_sistema_6_caracteres.png) 
![Pegando o login e senha](prints/captura_de_tela_(13)-obtendo_login_e_senha_fracos_no_sistema_8_caracteres.png)

usando o comando no terminal da VM do metasploitable:

```bash
adduser
```
 
adduser garaga e digitando a senha 252525 por duas vezes, e adduser yugi2010 digitando a senha 12345678 duas vezes para confirmar

![Adicionando user garaga](prints/captura_de_tela_(28)-adicionando_user_garaga_252525.png)
![Adicionando user yugi2010](prints/captura_de_tela_(30)-adicionando_user_yugi2010_123456788.png)

Após confirmar a senha por duas vezes

![Confirmando adição do user garaga](prints/captura_de_tela_(29)-adicionando_user_garaga_252525_sucesso.png)
![Confirmando adição do user yugi2010](prints/captura_de_tela_(31)-adicionando_user_yugi2010_123456788_sucesso.png)

E depois da confirmação, verificando se os usuários estão criados usando o comando:

```bash
ls /home
```
![Verificando se criou os usuários](prints/captura_de_tela_(32)-todos_os_usuarios.png)

No exemplo, já possuindo um nome de login de usuário (garaga) uso -u (minúsculo) para indicar o nome específico do alvo e o medusa testar todos os dados de senhas do arquivo .txt junto com o login especificado no -u (no caso garaga) para tentar o acesso. O comando usado foi:

```bash
medusa -h 192.168.21.3 -u garaga -P senhas.txt -M ftp -t 10 -F
```
![Comando de ataque específico ao login garaga](prints/captura_de_tela_(33)-comando_ataque_especifico_ao_garaga.png)

Usando o comando -u garaga, e fazendo o resto normalmente -P senhas.txt -M ftp -t 10 -F para usar os dados de várias senhas para invadir o alvo específico do qual já possuo parte dos dados, no caso o login/nome, o medusa conseguiu encontrar a senha:

![Sucesso de ataque específico ao login garaga](prints/captura_de_tela_(34)-ataque_especifico_ao_garaga_sucesso.png) 

A mesma lógica feita no usuário com no mínimo 8 caracteres, em um cenário onde já tenho noção da senha, uso o comando -p (minúsculo) junto da senha já obtida (12345678) para escolher a senha específica, deixando o resto do comando como antes para vasculhar entre os vários login do arquivo .txt para tentar a invasão. O comando usado foi:

```bash
medusa -h 192.168.21.3 -U login.txt -p 12345678 -M ftp -t 10 -F
```
Então já tendo a senha certa 12345678, usando o comando -p (minúsculo) para deixar a senha já obtida como alvo específico, fazendo o resto do código normalmente, -U (maiúsculo) seguido de login.txt para usar os dados da lista dos nomes de login, -M para indicar onde atacar (no caso o ftp que estava aberto), -t para indicar a quantidade de requisições ao mesmo tempo e -F para parar assim que encontrar um acesso, o medusa conseguiu encontrar o login/nome do user. 

![Sucesso de ataque específico a senha 12345678](prints/captura_de_tela_(34)-ataque_especifico_a_senha_12345678_sucesso.png)

E utilizando os dados obtidos (nesse caso o login), para entrar no ftp

![Teste usando o login obtido e a senha para logar no ftp](prints/captura_de_tela_(36)-login_ao_ftp_sucesso.png)

A conclusão que chego é que muito da culpa das invasões por brute force (e no geral também, mas no caso do projeto me refiro ao brute force) são provocadas pelo uso de senhas e login extremamente básicos e fáceis de serem descobertos (o que mostram as listas dos levantamentos da nordpass que estão em ![arquivos.txt](arquivostxt/) ) , além é claro de sistemas vulneráveis, mal gerenciados ou obsoletos. A implementação de boas práticas, seja no cuidado para com a criação de senhas e login fortes, seja com a adoção do uso de ferramentas e sistemas de segurança, como por exemplo a autenticação em duas etapas, e também a fiscalização e manutenção com mais frequência de sistemas, servidores, ambientes que necessitam de login e senha, etc, somado ao uso de tecnologias de maior segurança nesses mesmos ambientes (bloqueio de ip por número excessivo de tentativas de acesso, limite diário de tentativas, cryptografia de dados, controle de número de máquina e outras tecnologias), farão as chances de um ataque de brute force ser realizado com sucesso cair drásticamente.


