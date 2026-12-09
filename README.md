# Assistente de Automação Processual

Aplicação desktop local, feita em Python, que automatiza rotinas repetitivas de cartório judicial: lê processos no sistema processual eletrônico, monta uma fila de conferência para o servidor aprovar em lote e só então executa as ações nos sistemas web.

## O problema

Algumas tarefas do cartório exigem abrir dezenas de processos por dia, ler certidões e formulários anexados, comparar valores e dados bancários entre dois sistemas e preencher os mesmos campos várias vezes. É lento, cansativo e fácil de errar.

## O que o assistente faz

- **Coleta em lote:** lê a lista de processos de um relatório e abre até 6 processos em paralelo, em abas próprias do navegador.
- **Leitura de documentos:** extrai dados de certidões, decisões e formulários em HTML, PDF, DOCX e ODT. PDFs escaneados passam por OCR do próprio Windows.
- **Conferência cruzada:** compara o formulário do processo com o que está cadastrado no outro sistema (beneficiário, CPF/CNPJ, banco, agência, conta, valor) e marca divergências.
- **Painel de conferência:** cada item recebe uma situação (Pronto, Aviso, Para conferência, Aprovado, Concluído). O operador aprova os itens prontos em lote. O que o robô não consegue decidir fica separado para revisão manual, enquanto o resto continua.
- **Fila do navegador:** as operações entram numa fila visível, que pode ser pausada ou cancelada.
- **Relatório do dia:** exporta em CSV (para Excel) tudo o que foi concluído na data.

## Segurança e confiabilidade

- Nenhuma ação irreversível acontece sem a aprovação de uma pessoa, registrada com nome.
- A intenção de cada envio é gravada antes do clique, o que evita envio duplicado após falha ou queda.
- Se os dados da origem mudam depois de aprovados, a aprovação é invalidada.
- O servidor escuta só em `127.0.0.1`, recusa origens externas e exige token local para alterações.
- Não há credenciais no código. Os dados reais ficam fora do repositório (`.gitignore`).
- Funciona com navegadores baseados em Chromium (Microsoft Edge, Google Chrome), conectando-se à sessão que o usuário já tem aberta e logada via Chrome DevTools Protocol, sem guardar senha.

## Arquitetura

```
Interface web local (HTML/CSS/JS, sem build)
        │  HTTP em 127.0.0.1 + token local
Servidor Python (app.py)
        ├── store.py      SQLite: tarefas, conferências e histórico transacional
        ├── browser.py    worker do navegador, reconhecimento de abas, fila
        ├── coleta.py     leitura da capa e escolha do documento certo
        ├── extract.py    extração de partes, eventos, CPF e valores
        ├── files.py      validação de PDF/ZIP com pypdf e SHA-256
        └── ocr.py        OCR do Windows sob demanda
        │  Playwright via CDP
Navegador Chromium já aberto e autenticado (Edge ou Chrome)
```

## Tecnologias

Python 3.11 · Playwright · Beautiful Soup · pypdf · SQLite · HTML/CSS/JavaScript · PyInstaller · OCR do Windows

Apenas três dependências diretas. Servidor, fila, banco e testes usam a biblioteca padrão do Python.

## Números

- Mais de 30 versões publicadas entre outubro e novembro de 2026, ajustadas a partir do uso real.
- Coleta rápida em cerca de 0,5 s por processo.
- Leitura da capa cerca de 2x mais rápida e com 35% menos memória após otimização para computadores com 8 GB de RAM.
- Distribuído como um único `.exe` (Python, Node e bibliotecas inclusos), testado em pasta isolada sem Python instalado.

## Testes

Testes unitários com `unittest` sobre dados fictícios cobrindo validação, concorrência, retomada após falha, pedidos repetidos, downloads múltiplos e ZIP. Há também um modo de demonstração com processos fictícios, que simula o fluxo inteiro sem tocar em sistemas reais.
