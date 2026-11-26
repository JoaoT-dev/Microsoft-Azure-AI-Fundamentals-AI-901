# Microsoft Azure AI — Estudos práticos

Repositório educacional com experimentos em Python usando Azure AI Foundry, Azure Identity e modelos generativos.

## Visão geral

Os scripts demonstram autenticação com Azure Identity, geração de imagens e análise multimodal de uma imagem local.

## Objetivos

- Praticar integração entre Python e serviços de IA do Azure;
- Entender o fluxo de autenticação com `DefaultAzureCredential`;
- Executar geração de imagens por texto;
- Enviar uma imagem e uma pergunta a um modelo multimodal.

## Funcionalidades verificadas

- Geração de imagens com o modelo `FLUX.2-pro`;
- Geração de imagens pela API compatível com OpenAI;
- Análise de uma imagem local com o modelo `gpt-5-mini`;
- Autenticação com Azure Identity;
- Exportação das imagens geradas em formato PNG.

## Tecnologias utilizadas

- Python
- Azure AI Foundry
- Azure Identity
- Azure AI Projects
- OpenAI Python SDK
- Requests

## Estrutura do projeto

```text
Microsoft-Azure-AI-Fundamentals-AI-901/
├── Microsoft-Azure-AI-Fundamentals-AI-901/
│   ├── gerar.py
│   ├── gerar_flux.py
│   ├── vision.py
│   ├── imagem_gerada.png
│   └── skate.png
└── README.md
```

## Pré-requisitos

- Python 3 instalado;
- Azure CLI instalado e autenticado;
- Acesso a um projeto configurado no Azure AI Foundry;
- Implantação dos modelos utilizados no recurso;
- Permissões necessárias para os serviços configurados.

## Instalação

```bash
python -m venv .venv
.venv\Scripts\activate
pip install openai azure-identity azure-ai-projects requests
```

Autentique o Azure CLI:

```bash
az login
```

## Como executar

```bash
cd Microsoft-Azure-AI-Fundamentals-AI-901
python gerar.py
python gerar_flux.py
python vision.py skate.png "O que você consegue identificar nesta imagem?"
```

## Configuração

Os scripts contêm endpoints e nomes de implantação específicos do ambiente de desenvolvimento. Antes de reutilizá-los, substitua esses valores pelas informações dos seus próprios recursos e implantações.

Não publique chaves de API ou credenciais no repositório.

## Arquitetura simplificada

```text
Script Python
    ↓
Azure Identity / DefaultAzureCredential
    ↓
Azure AI Foundry
    ↓
Modelo implantado
    ↓
Imagem ou resposta em texto
```

## Demonstração

![Imagem gerada](./Microsoft-Azure-AI-Fundamentals-AI-901/imagem_gerada.png)

## Desafios técnicos

- Configurar endpoints de recursos e projetos;
- Selecionar o formato de resposta adequado para cada API;
- Proteger credenciais e manter dependências atualizadas;
- Adaptar scripts a nomes diferentes de implantação.

## Melhorias futuras

- Substituir endpoints fixos por variáveis de ambiente;
- Adicionar validação de parâmetros;
- Organizar os exemplos em módulos separados;
- Separar os exercícios por modelo e tarefa.

## Licença

Este repositório não possui arquivo de licença. Não adicione uma licença sem autorização do mantenedor.
