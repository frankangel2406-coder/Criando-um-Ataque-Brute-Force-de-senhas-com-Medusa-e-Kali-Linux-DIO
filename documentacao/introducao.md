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
