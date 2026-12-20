# Studio Aura — Agendamento

Portal público de clientes do Studio Aura, mantido pela AZAI Digital Studio.

**[Acessar o site de agendamento](https://studio-aura-agendamento.speedy-shrew-0992.chatgpt.site)**

## Arquitetura
- Worker ESM com interface responsiva, catálogo, disponibilidade e reserva.
- As rotas `/api/catalog`, `/api/slots` e `/api/book` encaminham operações ao portal privado de gestão.
- O banco de dados e os dados de clientes não fazem parte deste repositório.

## Configuração e validação
Requer Node.js 22+ e Bash.
```sh
npm run build
npm run validate
```
Configure no ambiente de execução do servidor:
- `AGENDA_ORIGIN`: origem HTTPS do portal de gestão.
- `AGENDA_TOKEN`: credencial de serviço do portal, mantida como segredo.

Nunca coloque credenciais reais no repositório, no HTML ou no JavaScript executado no navegador. O arquivo `.env.example` contém apenas nomes e exemplos sem segredos. O manifesto de hospedagem não contém o identificador do projeto original; vincule um projeto autorizado ao fazer uma nova publicação.

## Direitos autorais
Código proprietário. Consulte [LICENSE](LICENSE) e [SECURITY.md](SECURITY.md). Imagens e materiais de terceiros não são abrangidos por direitos exclusivos da AZAI.

Este repositório público armazena código-fonte; a aplicação está hospedada separadamente na nuvem, não no GitHub Pages. A integração depende da configuração de servidor.
