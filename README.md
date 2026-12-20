# Análise Prática: Simulação de Keylogger com Python

## Objetivo do Experimento

Desenvolver um script de Keylogger utilizando Python para funcionar em um ambiente simulado, com o objetivo de compreender como esse tipo de malware monitora entradas do teclado, registra informações digitadas e pode representar uma ameaça à confidencialidade dos dados.

Todos os dados presentes no projeto são fictícios, servindo apenas para fins demonstrativos.

## Desenvolvimento do Keylogger

Inicialmente, foi desenvolvido um script em Python utilizando a biblioteca `pynput`, responsável por monitorar eventos do teclado.

O programa utiliza uma função de tratamento de eventos para identificar as teclas pressionadas e registrar as entradas em um arquivo de texto denominado `log.txt`.

**Atividades desenvolvidas:**

- **Captura de teclas**: utilização da biblioteca `pynput` para identificar eventos do teclado.
- **Registro em arquivo**: armazenamento das entradas capturadas no arquivo `log.txt`.
- **Tratamento de eventos**: utilização de funções para identificar e tratar diferentes tipos de teclas, incluindo teclas especiais.
- **Armazenamento dos registros**: organização das informações coletadas para posterior análise.

A análise do arquivo permitiu observar como informações digitadas podem ser armazenadas em formato de texto, incluindo palavras, sequências de caracteres e possíveis credenciais. Essa característica representa um risco significativo à segurança da informação, principalmente quando usuários digitam senhas, dados financeiros ou outras informações confidenciais em dispositivos comprometidos.

<img width="589" height="213" alt="log-keylogger" src="https://github.com/user-attachments/assets/07501106-6ade-4572-9a79-9172aca79294" />

## Análise de Furtividade e Persistência

Uma característica comum em Keyloggers maliciosos é a tentativa de permanecerem ocultos durante sua execução, dificultando sua identificação pelo usuário e pelas ferramentas de segurança. Nessa simulação é possível utilizar a extenção .pyw para esconder o funcionamento do keylogger, que permanecerá ativo mesmo após fechar o terminal.

## Análise da Comunicação por E-mail

Também foi analisado o risco associado à transmissão de registros capturados por Keyloggers para endereços externos.

<img width="802" height="35" alt="mensagem-keylogger-email" src="https://github.com/user-attachments/assets/e17ddd32-b04c-468d-8ded-8e30a928b063" />

A evidência apresentada demonstra uma mensagem de e-mail identificada pelo assunto **"Dados capturados pelo keylogger"**, representando o cenário de transmissão de informações coletadas diretamente para caixa de entrada do atacante.

Esse comportamento é particularmente preocupante em ataques reais, pois pode permitir que informações digitadas em um dispositivo comprometido sejam enviadas a terceiros sem autorização.

## Análise de Segurança

O experimento permite identificar os principais riscos associados ao funcionamento de Keyloggers:

- **Roubo de credenciais**: captura de senhas e informações de autenticação.
- **Violação de privacidade**: monitoramento indevido das atividades realizadas pelo usuário.
- **Exposição de informações confidenciais**: registro de dados pessoais, financeiros e profissionais.

## Estratégias de Prevenção e Mitigação

Com base nos experimentos realizados, destacam-se as seguintes medidas de proteção:

- Utilizar soluções antivírus e ferramentas de detecção de ameaças.
- Evitar executar arquivos provenientes de fontes desconhecidas.
- Manter sistemas operacionais e aplicações atualizados.
- Utilizar autenticação multifator para reduzir os impactos do roubo de credenciais.
- Implementar controles de acesso e políticas de segurança.
- Monitorar comunicações de rede e tentativas suspeitas de transmissão de dados.
- Promover conscientização dos usuários sobre phishing e engenharia social.

## Conclusão

A simulação permitiu compreender o funcionamento básico de um Keylogger, demonstrando como eventos do teclado podem ser monitorados e armazenados em arquivos de texto utilizando Python. A análise também evidenciou os riscos associados à captura de credenciais, à violação de privacidade e à transmissão não autorizada de informações.

Além do desenvolvimento prático com Python, o experimento contribuiu para ampliar os conhecimentos sobre análise de malware, identificação de comportamentos suspeitos e aplicação de medidas defensivas.

## Estrutura do Repositório
```
Keylogger/
├── keylogger.py
├── keylogger_email.py
├── log.txt
└── README.md
```
