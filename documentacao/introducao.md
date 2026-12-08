Acabei de configurar as máquinas virtuais Kali Linux e Metasploitable 2 no VirtualBox para dar início à próxima etapa do meu projeto prático de Cibersegurança!

O objetivo agora é realizar testes de ataques simulados em um ambiente controlado, explorando três cenários:

- **FTP:** simulação de ataques de força bruta.
- **DVWA:** automação de tentativas de autenticação em formulário web.
- **SMB:** simulação de password spraying e enumeração de usuários.

Durante o desenvolvimento, documentarei cada etapa do processo, as ferramentas utilizadas, os procedimentos realizados e os resultados obtidos.

Todo o laboratório foi preparado em ambiente doméstico e isolado, com finalidade exclusivamente educacional.

Mais uma etapa de aprendizado e desenvolvimento na minha jornada em Cibersegurança! 🚀





## Continuação — Análise do Hydra e preparação do teste FTP

### 1. Consulta ao manual do Hydra

Para compreender a utilização da ferramenta, foi executado:

```bash
man hydra
```

O manual apresentou a estrutura de funcionamento do Hydra, seus parâmetros e os protocolos suportados.

Foram identificadas as seguintes opções:

| Parâmetro | Função |
|---|---|
| `-l` | Define um usuário específico. |
| `-L` | Indica um arquivo com nomes de usuários. |
| `-p` | Define uma senha específica. |
| `-P` | Indica um arquivo com senhas. |
| `-t` | Define a quantidade de tarefas paralelas. |
| `-s` | Especifica uma porta. |
| `-vV` | Exibe informações detalhadas da execução. |
| `-f` | Interrompe a execução após encontrar uma combinação válida. |

Para sair do manual, foi utilizada a tecla `q`.

### 2. Verificação do módulo FTP

Foi executado:

```bash
hydra -U ftp
```

O comando consultou as informações específicas do módulo FTP.

**Retorno apresentado:**

```text
Help for module ftp:
The Module ftp does not need or support optional parameters
```

Esse resultado confirmou que o módulo FTP não exige parâmetros opcionais específicos.

### 3. Preparação do arquivo de senhas

Foi criado o arquivo `senhas.txt`:

```bash
echo -e "123456\nadmin\npassword\nmsfadmin" > senhas.txt
```

O conteúdo foi conferido com:

```bash
cat senhas.txt
```

O arquivo apresentou quatro entradas, utilizadas como lista de referência para a atividade.

### 4. Situação da execução automatizada

A ferramenta Hydra foi identificada e sua documentação foi consultada. O módulo FTP também foi verificado.

Entretanto, a execução automatizada de força bruta não foi realizada.

**Pendência:** executar o teste automatizado de força bruta FTP no ambiente de laboratório autorizado, registrar o comando utilizado e documentar o resultado obtido.

Não foram registrados resultados de tentativas automatizadas nem descoberta de credenciais por força bruta.

### 5. Medidas de prevenção

- Utilização de senhas fortes e exclusivas.
- Substituição de credenciais padrão.
- Limitação de tentativas consecutivas de autenticação.
- Bloqueio temporário após múltiplas falhas.
- Monitoramento dos registros de autenticação.
- Restrição de acesso ao serviço FTP.





## Acesso ao DVWA e análise do formulário de autenticação

### 1. Acesso à aplicação

Primeiramente, foi acessada a aplicação DVWA (Damn Vulnerable Web Application) por meio do navegador Firefox, utilizando o endereço IP da máquina Metasploitable 2.

Na tela inicial, foi solicitado um nome de usuário e uma senha. Para acessar a aplicação, foram utilizadas as credenciais padrão:

- Usuário: `admin`
- Senha: `password`

Após informar os dados, o acesso foi autorizado e o painel principal do DVWA foi carregado.

### 2. Acesso à funcionalidade Brute Force

Depois de entrar na aplicação, foi localizada, no menu lateral, a opção **Brute Force**.

Essa funcionalidade apresenta um formulário de autenticação que permite estudar como uma aplicação web recebe e verifica informações de login.

Ao acessar a página, foram identificados dois campos:
- Username: campo destinado ao nome de usuário.
- Password: campo destinado à senha.

Foi realizada uma tentativa manual utilizando informações incorretas:
- Usuário: `teste`
- Senha: `teste123`

A aplicação apresentou uma mensagem informando que as credenciais estavam incorretas. Isso demonstrou que o formulário estava recebendo os dados e rejeitando a tentativa de autenticação.

### 3. Análise da segurança da aplicação

Também foi acessada a opção **DVWA Security**, responsável por controlar o nível de segurança utilizado nos exercícios da aplicação.

Inicialmente, foi identificado o nível High. Posteriormente, o nível foi alterado para Low, permitindo observar o formulário em uma configuração com menos mecanismos de proteção.

Mesmo após a alteração, a tentativa manual com credenciais incorretas continuou sendo rejeitada.

### 4. Inspeção das requisições HTTP

Para compreender como as informações preenchidas no formulário são enviadas ao servidor, foram abertas as ferramentas de desenvolvedor do Firefox.

Na aba **Network (Rede)**, foi possível acompanhar as requisições HTTP realizadas pelo navegador.

Primeiro, foi feita uma tentativa com credenciais incorretas na tela de login inicial do DVWA. Nessa ocasião, a requisição correspondente apareceu na lista e pôde ser identificada.

Depois, o mesmo procedimento foi tentado na página Brute Force. Entretanto, a requisição específica desse formulário não apareceu na lista durante a análise.

### 5. Resultado da atividade

Até o momento, foram realizados os seguintes procedimentos:

- Acesso à aplicação DVWA.
- Autenticação no painel principal.
- Localização e acesso ao formulário Brute Force.
- Teste manual com credenciais inválidas.
- Identificação e alteração do nível de segurança.
- Captura de uma requisição HTTP do login inicial.
- Tentativa de captura da requisição do formulário Brute Force, ainda sem sucesso.

**Pendência:** concluir a análise da requisição HTTP do formulário Brute Force e realizar a demonstração automatizada prevista no desafio.

6. Conclusão

A atividade permitiu conhecer a estrutura de autenticação do DVWA, compreender o funcionamento básico de formulários de login e observar como o navegador registra as comunicações HTTP com o servidor.

Também foi possível identificar a diferença entre acessar a aplicação, utilizar seu formulário de autenticação e analisar as requisições geradas durante esses processos.

A etapa de automação ainda não foi concluída.



# Simulação de Password Spraying e Enumeração SMB

## 1. Preparação das listas

Foram criados dois arquivos no Kali Linux para a simulação:

**Lista de usuários — `smb_users.txt`:**

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
```

**Lista de senhas — `senhas_spray.txt`:**

```bash
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```

## 2. Enumeração SMB com Enum4linux

Foi utilizada a ferramenta Enum4linux para identificar informações do serviço SMB da máquina Metasploitable 2.

```bash
enum4linux -a 192.168.191.4 | tee enum4_output.txt
```

**Resultados encontrados:**

- Servidor: METASPLOITABLE.
- Grupo de trabalho: WORKGROUP.
- Serviço: Samba 3.0.20-Debian.
- 34 contas de usuários identificadas, incluindo `user`, `msfadmin`, `service`, `root` e `ftp`.
- Compartilhamentos encontrados: `print$`, `tmp`, `opt`, `IPC$` e `ADMIN$`.
- Sessão anônima permitida.
- Complexidade de senhas desabilitada.
- Compartilhamento `tmp` permitiu listagem.

A enumeração revelou informações importantes sobre usuários, grupos, compartilhamentos e configurações de segurança do servidor.

## 3. Simulação de Password Spraying com Medusa

Foi utilizada a ferramenta Medusa, com o módulo `smbnt`, para testar a autenticação SMB no ambiente de laboratório.

Na primeira tentativa, foi utilizado um endereço IP incorreto, resultando em falha de conexão. Após identificar o IP correto da Metasploitable 2 (`192.168.191.4
User: msfadmin
Password: msfadmin
SUCCESS (ADMIN$ - Access Allowed)

O resultado confirmou uma combinação válida de credenciais e acesso permitido ao compartilhamento administrativo ADMIN$.

4. Verificação com SMBClient

Após a identificação das credenciais, foi utilizado o SMBClient para consultar os compartilhamentos disponíveis:

smbclient -L //192.168.191.4 -U msfadmin

Foram identificados os compartilhamentos print$, tmp, opt, IPC$, ADMIN$ e msfadmin, além do grupo de trabalho WORKGROUP.

5. Medidas de prevenção

Utilizar senhas fortes e exclusivas.

Implementar bloqueio temporário após tentativas malsucedidas.

Monitorar eventos de autenticação.

Restringir acessos anônimos e compartilhamentos administrativos.

Desabilitar protocolos SMB antigos e inseguros.

Manter os serviços atualizados.

6. Conclusão

A atividade demonstrou riscos relacionados à exposição de informações SMB e à utilização de credenciais fracas.

Com as ferramentas Enum4linux, Medusa e SMBClient, foi possível enumerar usuários e compartilhamentos, identificar fragilidades na política de senhas e demonstrar uma autenticação válida no ambiente virtualizado.

Todos os testes foram realizados no laboratório composto por Kali Linux e Metasploitable 2.



### Limitações e dificuldades encontradas

Durante a execução do projeto, algumas etapas apresentaram dificuldades técnicas que impediram a conclusão da demonstração prática. Ainda assim, foram realizados testes de conectividade, reconhecimento dos serviços e estudos sobre as ferramentas envolvidas.

Os cenários não concluídos integralmente foram registrados como limitações do laboratório, sem apresentar resultados não obtidos. A experiência permitiu compreender melhor o funcionamento dos ataques simulados e suas possíveis medidas de prevenção.
