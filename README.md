# python-ci-cd-template

Template de projeto Python com **GitHub Actions CI/CD** pronto para uso.

## O que está incluído

- **Lint** com [Ruff](https://docs.astral.sh/ruff/)
- **Testes** com pytest
- **Build** de pacote (apenas em pushes para `main`)
- Upload de artefato `dist/`

## Workflow

O arquivo `.github/workflows/ci.yml` é executado automaticamente em:

- Todo push para `main`
- Todo Pull Request para `main`

## Como usar

1. Clone o repositório
2. Adicione suas dependências em `requirements.txt`
3. Coloque seu código em `src/`
4. Escreva testes em `tests/`
5. Faça commit e push — o CI roda sozinho

## Comandos locais

```bash
# Instalar dependências de desenvolvimento
pip install ruff pytest

# Lint
ruff check .

# Testes
pytest
```

---

Criado por [Eng. Pimenta](https://github.com/engbpimenta-ai)
