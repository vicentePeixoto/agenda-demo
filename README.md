# Agenda de família (demonstração)

Agenda compartilhada para um casal ou uma família, criada para substituir a lista que circulava pelo WhatsApp.
**[Abrir a demonstração](https://red-beach-01e3ead10.5.azurestaticapps.net)**

**Nesta demonstração, todas as pessoas e compromissos são fictícios.**

![Agenda no computador](imagens/computador.png)

<img src="imagens/celular.png" alt="Agenda no celular" width="300">

## O que faz

- Semana dia a dia, datas marcadas por mês e compromissos fixos de toda semana
- Filtro por pessoa, viagens de vários dias e datas "a confirmar"
- Cancelar um compromisso fixo em um dia só, sem apagar os outros
- Desfazer exclusões
- Copiar a agenda em texto pronto para o WhatsApp
- Tema claro e escuro, no celular e no computador

## Como funciona

| | Esta demonstração | Versão em uso |
|---|---|---|
| Página | HTML, CSS e JavaScript, sem framework | A mesma |
| Dados | No navegador de cada visitante | Azure Cosmos DB, no nível gratuito |
| API | Não tem | Azure Functions, em Node.js |
| Acesso | Aberto | Só por convite, com conta Microsoft |
| Publicação | Arquivos estáticos | Azure Static Web Apps e GitHub Actions |

Na versão em uso, a API valida os dados, evita que duas gravações simultâneas se sobrescrevam e apaga datas encerradas há mais de 31 dias.

## Rodar

Abra `site/index.html` no navegador. Não precisa instalar nada.
