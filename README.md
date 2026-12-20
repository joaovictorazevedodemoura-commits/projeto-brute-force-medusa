Simulando um Ataque de Brute Force com Medusa e Kali Linux

1. Sobre o projeto

Este projeto tem como objetivo demonstrar, em um ambiente de laboratório controlado e isolado, o funcionamento de ataques de força bruta (Brute Force) e de pulverização de senhas (Password Spraying).

A atividade utiliza o Kali Linux, a ferramente Medusa e a máquina vulnerável Metasploitable 2 para demonstrar como tentativas automatizadas de autenticação podem explorar credenciais fracas.

2. Objetivos

- Compreender o funcionamento de ataques de força bruta.
- Conhecer a ferramente Medusa e seus módulos de autenticação
- Identificar os riscos de utilizar senhas fracas ou previsíveis.
- Observar o comportamento de serviços vulneráveis diante de tentativas de autenticação
- Documentar os resultados e discutir medidas de prevenção.

3. Ambiente de laboratório

Todos os testes são realizados exclusivamente em máquinas virtuais próprias, conectadas por uma rede interna isolada no VirtualBox.
--------------------------------------------------------------------------------

   Máquina               Endereço de IP               Função

  Kali Linux             192.168.56.10           Máquina de testes

Metasploitable 2         192.168.56.20         Máquina de laboratório

--------------------------------------------------------------------------------

Ferramentas utilizadas:

- Oracle VirtualBox
- Kali Linux
- Metasploitable 2
- Medusa
- Nmap
- Netcat
- DVWA

4. Cenários planejados

  1. FTP: estudo de autenticação no serviço FTP.
  2. DVWA: análise de autenticação em aplicação web.
  3. SMB: estudo de autenticaçao e pulverizaçao de senhas no serviço Samba.

5. Aviso de segurança

Este projeto possui finalidade exclusivamente educacional. Todas as atividades são realizadas em ambiente próprio, isolado e autorizado. Não são realizados testes contra sistemas, redes ou contas de terceiros.

6. Reconhecimento dos serviços

Foi realizado um reconehcimento inicial utilizando o Nmap para identificar os serviços disponíveis na máquina Metasploitable 2.

Comando utilizado:

nmap -sV -p 21,80,139,445 192.168.56.20

------------------------------------------------------------------------

Resultados identificados:

Porta           Serviço              Versão Identificada
21/tcp           FTP                    vsftpd 2.3.4
80/tcp           HTTP                   Apache 2.2.8
139/tcp       NetBIOS/SMB              Samba 3.X-4.X
445/tcp          SMB                   Samba 3.X-4.X

-------------------------------------------------------------------------

O reconhecimento confirmou a disponibilidade dos serviços necessários para os três cenários planejados.

Evidência

Evidencias/01-reconhecimento-nmap.png

7. Preparação das listas de teste

Para organizar o experimento FTP, foram criadas duas listas de credenciais fictícias:

- wordlists/usuarios.txt: 6 nomes de usuário.
- wordlists/senhas.txt: 5 senhas de teste.

as listas foram armazenadas no Kali Linux e verificadas com o comando wc -l.

Resultado da validação:

------------------------------------------------------------------------

6 usuarios.txt
5 senhas.txt
11 total

------------------------------------------------------------------------

O cruzamento das duas listas representa até 30 combinações possíveis de usuário e senha.

As credenciais são destinadas exclusivamente ao laboratório isolado.

8. Preparação do módulo FTP do Medusa

Foi consultada a ajuda do módulo FTP e identificado que o modo NORMAL seria o mais adequado ao serviço encontrado.

9. Observação sobre a configuração da rede

- Após reiniciar as máquinas virtuais, os endereços IP configurados manualmente podem ser perdidos.
- Foi necessário restaurar os endereços das interfaces para recuperar a comunicação
- Após a correção, o teste com Netcat confirmou a porta FTP 21 como aberta.

10. Parâmetros do cenário FTP

- Máquina de destino: Metasploitable 2
- Endereço de IP: 192.168.56.20
- Serviço: ftp
- Porta: 21/TCP
- Ferramenta: Medusa.
- Módulo: FTP.
- Modo: NORMAL
- Lista de usuários: usuarios.txt
- Lista de senhas: senhas.txt

11. Resultado do cenário FTP

O teste de força bruta no serviço FTP foi executado com o Medusa, utilizando as listas de usuários e senhas criadas para o laboratório.

Durante a execução, a ferramenta encontrou uma combinação válida de usuário e senha após quatro tentativas, encerrando o teste devido à opção -f, que interrompe a execução ao encontrar a primeira credencial válida.

O resultado foi registrado no arquivo resultado-ftp.txt

A captura de tela da execução está disponível em Evidencias/05-resultado-bruteforce-ftp.png.

12. Análise do formulário DVWA

Durante a inspeção do módulo Brute Force do DVWA, foram identificadas as seguintes características:

- Metódo HTTP utilizado: GET.
- Parâmetros: username, password e Login.
- Ausencia de token CSRF no formulário analisado.
- Resposta HTTP observada: 200 OK.
- Mensagem Apresentada para credenciais inválidas: "Username and/or password incorrect."

O módulo HTTP do Medusa foi analisado, mas suas opções disponíveis não demonstraram suporte direto aos parâmetros e à validação de respostas desse formulário.

O Hydra foi identificado como ferramenta complementar disponível no Kali Linux para a continuidade dos testes.

13.

Resultado do cenário SMB

Foi realizado um teste de password spraying utilizando o módulo smbnt do Medusa. Uma única senha foi testada contra seis nomes de usuários da lista preparada.

O resultado identificou uma credencial válida: msfadmin. O acesso ao compartilhamento administrativo ADMIN$ também foi confirmado.

O teste demonstrou como a reutilização de senhas pode permitir acesso a serviços SMB mesmo quando sao utilizados diferentes nomes de usuário.

Evidência: Evidencias/07-resultado-password-spraying-smb.png

14. Conclusão

O projeto permitiu colocar em prática conceitos de auditoria de senhas e autenticação de serviços de rede utilizando Kali Linux, Medusa e uma máquina vulnerável em ambiente isolado.

Foram realizados testes nos serviços FTP e SMB, nos quais foram identificadas credenciais válidas. Também foi analisado o formulário de autenticação do DVWA, observando seu metódo de envio, parâmetros e resposta para credenciais inválidas.

Durante a atividade, foi possível compreender a importância de utilizar senhas fortes, evitar a reutilização de credenciais e implementar medidas de proteção contra tentativas repetidas de autenticação.

Todos os testes foram realizados exclusivamente no laboratório virtual configurado para fins educacionais.

15. Observação sobre o uso de Inteligência Artificial

Durante o desenvolvimento deste projeto, foi utilizada Inteligência Artificial como ferramenta de apoio para análise, orientação e aprendizado.

A IA foi utilizada para esclarecer dúvidas, sugerir melhorias, auxiliar na interpretação de comandos e resultados e apresentar ideias para o desenvolvimento das etapas práticas.

Entretanto, o processo nao consistiu em simplesmente solicitar respostas ou resultados prontos. Os comandos foram executados, os testes foram realizados e as evidencias foram coletadas e analisadas durante a construção do projeto.

A proposta foi utilizar a IA como uma ferramente complementar de estudo, mantendo a participação ativa e o aprendizado prático durante todas as etapas.
