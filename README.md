
# Teste PydanticAI

Este repositório contém um guia prático e exemplos de uso do PydanticAI, demonstrando como construir aplicações inteligentes com validação de tipos usando Python.

## 🎯 Visão Geral

### Pydantic
Pydantic é uma biblioteca Python que oferece:
- Validação de dados usando type hints do Python
- Serialização/Deserialização automática de dados
- Documentação automática via OpenAPI/JSON Schema
- Excelente integração com IDEs e ferramentas de desenvolvimento
- Amplamente usado em frameworks modernos como FastAPI

### PydanticAI
PydanticAI é uma extensão que conecta o Pydantic com LLMs (Large Language Models):
- Abstração para múltiplos provedores de LLM (OpenAI, Anthropic, Ollama)
- Sistema de prompts estruturado e tipado
- Ferramentas (Tools) para expandir capacidades dos agentes
- Injeção de dependências para contexto
- Validação automática de respostas
- Mecanismos de retry e self-correction

## 🚀 Como Começar

1. **Copie o conteudo desse Repositório**


2. **Instale as Dependências**
```bash
pip install pydantic-ai python-dotenv
```

3. **Configure o Ambiente**
Crie um arquivo `.env` na raiz do projeto:
```env
OPENAI_API_KEY=sua_chave_aqui
```

4. **Execute os Exemplos**
```bash
python exemplos/exemplo1.py
```

## 📁 Estrutura do Projeto
```
.
├── README.md
├── 1_agente_basico.py  # Agente Básico
├── 2_validacao_saida.py  # Respostas Estruturadas
├── 3_lidando_com_saida.py  # Injeção de Dependências
├── 4_criacao_de_ferramenta.py  # Ferramentas (Tools)
├── 5_model_retry.py  # Auto-Correção
└── 6_combinando_tudo.py  # Caso Completo
```

## 🤝 Contribuindo

Contribuições são bem-vindas! Siga estes passos:
1. Faça um Fork do projeto
2. Crie uma branch para sua feature 
3. Commit suas mudanças 
4. Push para a branch 
5. Abra um Pull Request

## 📝 Licença

Este projeto está licenciado sob a MIT License - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 🔗 Links Úteis

- [Documentação do Pydantic](https://docs.pydantic.dev/)
- [Documentação do PydanticAI](https://github.com/jxnl/pydantic-ai)
- [OpenAI API](https://platform.openai.com/docs/api-reference)
