# Privacidade

[English](../en/privacy.md) | Português (Brasil)

O Postgres Management Studio (PGMS) não tem telemetria, contas nem análise de uso. Ele não envia ao projeto suas consultas, resultados ou dados de conexão. Tudo o que ele guarda fica no seu computador, em `%LOCALAPPDATA%\PGMS`, e senhas, histórico de consultas e rascunhos recuperados são criptografados com o DPAPI do Windows para o seu usuário Windows.

## O que sai do seu computador

| O quê | Para onde vai | Quando | O que é enviado | Como desligar |
| --- | --- | --- | --- | --- |
| Trabalho com o banco | Os servidores PostgreSQL que você configura | Quando você conecta e executa comandos | Suas credenciais e o SQL que você executa, como em qualquer cliente PostgreSQL | Não conectar |
| Aviso de nova versão | API do GitHub (`api.github.com`) | Alguns segundos depois de abrir, só em pacotes de release; **Help ▸ Check for Updates** quando você pede | Um pedido da lista de releases do PGMS. O GitHub vê o seu endereço IP, como em qualquer acesso à web; nada sobre seus bancos é enviado | **Tools ▸ Options ▸ Environment ▸ Product Updates** |
| Assistente de IA | O provedor escolhido em **Tools ▸ AI Assistant Settings…**: Anthropic, OpenAI ou um Ollama local | Só quando você clica em **Generate** (também em Explain, Fix e Optimize) | Seu pedido, a estrutura do banco (nomes, tipos, chaves, comentários) e, no **Fix**, o SQLSTATE e a mensagem principal do último erro. Os dados das tabelas nunca são lidos nem enviados | Não configurar um provedor; fica desligado até você configurar |
| Links | GitHub, documentação do PostgreSQL e sites parecidos, no seu navegador | Só quando você clica (por exemplo **Report Issue** ou o link de uma release) | O que o seu navegador envia a esse site | Não clicar |

A política de privacidade do provedor de IA vale para o que você envia a ele. **View Sent Context…** mostra exatamente o que foi enviado. O aviso de nova versão e o assistente de IA estão descritos no [guia de uso](user-guide.md).

## Arquivos locais

Os logs de erros inesperados ficam em `%LOCALAPPDATA%\PGMS\logs` por 30 dias, com os valores de senha mascarados; uma mensagem de erro pode citar o que o servidor enviou. Nada é enviado pela rede: um log só é compartilhado se você mesmo o anexar a uma issue, então leia antes. Desinstalar o PGMS mantém `%LOCALAPPDATA%\PGMS`; apague essa pasta para remover perfis, histórico, rascunhos e configurações.

## Componentes de terceiros

O PGMS inclui .NET, Npgsql, AvalonEdit, AvalonDock e o SDK da Anthropic, listados em [THIRD-PARTY-NOTICES](../../THIRD-PARTY-NOTICES.md). Eles rodam dentro do PGMS e não enviam nada por conta própria além das conexões descritas acima.
