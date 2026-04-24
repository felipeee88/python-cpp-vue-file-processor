# Python C++ Vue File Processor

Sistema para upload de arquivos CSV de grande volume, processamento de alta performance em C++ e exibição interativa em dashboard Vue. A camada Python (FastAPI) atua como orquestradora entre a interface web e o motor nativo, expondo APIs REST e gerenciando o ciclo de vida dos arquivos enviados.

## Objetivo
Resolver o problema de processar arquivos CSV grandes (milhões de linhas) com baixa latência e alto throughput, oferecendo uma experiência amigável para o usuário final visualizar agregações, métricas e resultados em tempo hábil. A combinação Python + C++ permite produtividade no backend de API e desempenho nativo no parsing/transformação dos dados.

## Stack
- **Backend:** Python 3.11 + FastAPI
- **Engine de Processamento:** C++17 (integração via pybind11)
- **Frontend:** Vue 3 + Vite + TypeScript
- **Banco:** PostgreSQL (metadados) + armazenamento de arquivos em volume Docker
- **Cloud:** Docker / Docker Compose (pronto para deploy em AWS ECS ou Azure Container Apps)
- **Testes:** Pytest (Python), GoogleTest (C++), Vitest (Vue)

## Arquitetura
- **DDD** — separação clara entre domínio (processamento de arquivos), aplicação e infraestrutura
- **CQRS** — comandos (upload/processamento) separados de queries (consultas e agregações)
- **SOLID** — módulos coesos, dependências invertidas entre Python e C++
- **Clean Architecture** — núcleo de domínio independente de framework, adapters para FastAPI e pybind11
- **Performance-oriented Architecture** — hot path em C++, I/O assíncrono em Python, streaming de chunks para o frontend

## Funcionalidades
- **Cadastro** de novos arquivos CSV via upload
- **Edição** de metadados e configuração de parsing (delimitadores, encoding, colunas)
- **Exclusão** lógica e física de arquivos processados
- **Listagem** paginada de arquivos com status de processamento
- **Filtros** por nome, data, status e tamanho
- **Autenticação** via JWT com controle de acesso por usuário

## Como executar
```bash
docker-compose up -d
```

Acesse o frontend em `http://localhost:5173` e a API em `http://localhost:8000/docs`.

## Prints
Adicionar imagens das telas (upload, dashboard, listagem e visualização de resultados).

## Aprendizados demonstrados
Este projeto prova tecnicamente:

- **Python FastAPI** — APIs REST assíncronas com documentação OpenAPI automática
- **Integração Python + C++** — bindings nativos via pybind11 expondo funções de alto desempenho
- **Processamento performático** — leitura de CSV em paralelo, uso eficiente de memória e SIMD
- **CSV parser** customizado em C++ otimizado para arquivos de gigabytes
- **Vue dashboard** reativo com componentes desacoplados e tipagem forte
- **Docker** multi-stage para empacotar engine C++ + API Python + frontend Vue em um único stack reproduzível
