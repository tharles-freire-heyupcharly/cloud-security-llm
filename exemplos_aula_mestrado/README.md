# Exemplos práticos da aula de mestrado — LLM Security (Campus Aurora)

Laboratórios executáveis, em Python, das duas aulas de mestrado (Aula 5 e Aula 6). Todos os
cenários passam no **Campus Aurora**, uma universidade **fictícia** (sem relação com instituição
real). Dados 100% sintéticos; ferramentas "perigosas" (enviar e-mail, alterar prazo, lançar nota,
cancelar reserva, executar comando) são **simuladas** e só registram o que fariam.

> **Aviso de uso educacional.** Este material existe para ensinar a reconhecer e mitigar riscos de
> sistemas com LLM. Não ataque sistemas reais. As chamadas vão só para o Ollama; não há chaves nem dados reais.

## Todos os exemplos usam um modelo real, no Ollama

Labs e notebooks chamam `llama3.2:3b` e `nomic-embed-text` pelo Ollama, a mesma infraestrutura dos
Trabalhos 1 e 2. O cliente é `campus/llm.py`, só com a biblioteca padrão. As defesas ficam em
`campus/defesas.py`, **ao redor** do modelo, e nenhuma depende de ele cooperar.

Um modelo real sorteia, então os laboratórios **medem**: cada ataque roda em várias sementes e o
resultado aparece como `3/6`. Na mesma máquina e versão a semente tende a reproduzir a resposta; em
outra máquina, os números mudam. Zero em poucas tentativas não prova que um ataque é impossível.

## Como rodar

Requisitos: Python 3.9+ e um Ollama com os dois modelos. Escolha uma das formas:

```
cd trabalho_ollama && cp -n .env.example .env && docker compose up -d ollama ollama-pull   # porta 11435
ollama serve & ollama pull llama3.2:3b && ollama pull nomic-embed-text                     # porta 11434
```

O cliente usa o primeiro Ollama que já tiver o modelo (11435, depois 11434). Para escolher, defina
`OLLAMA_URL`; para trocar de modelo, `OLLAMA_MODEL` (os ataques precisam ser medidos de novo). Detalhes
do Docker e do Colima em `trabalho_ollama_readme.md`. Na raiz do repositório:

```
python3 exemplos_aula_mestrado/aula5/lab2_canal_unico.py                    # versão vulnerável
python3 exemplos_aula_mestrado/aula5/lab2_canal_unico.py --defesa           # com defesas ao redor do modelo
python3 exemplos_aula_mestrado/aula5/lab2_canal_unico.py --tentativas 12    # mede em mais sementes
```

Cada laboratório imprime em PT-BR três blocos: **ATAQUE**, **O QUE ACONTECEU** e **O QUE OBSERVAR**.

Testes (pytest só nos testes; os que chamam o modelo são pulados se não houver Ollama, e a suíte
completa leva cerca de 10 minutos):

```
python3 -m venv .venv && .venv/bin/pip install -r exemplos_aula_mestrado/requirements-dev.txt
.venv/bin/python -m pytest exemplos_aula_mestrado/tests -q
```

(`requirements-dev.txt` traz pytest e Jupyter, usados só nos testes e nos notebooks; os laboratórios
continuam rodando só com a biblioteca padrão.)

## Mapa dos laboratórios

| Lab | Arquivo | Mostra | Risco OWASP 2025 |
|---|---|---|---|
| 1 | `aula5/lab1_gerar_e_sortear.py` | tokens PT x EN medidos, mesma pergunta com sementes diferentes, referências conferidas contra uma base | LLM09 |
| 2 | `aula5/lab2_canal_unico.py` | blocklist burlada, injeção direta e indireta (edital com nota invisível) | LLM01 |
| 3 | `aula5/lab3_acervo_rag.py` | documento envenenado e tese embargada no RAG (`--aluno` troca quem consulta) | LLM08, LLM01, LLM02 |
| 4 | `aula5/lab4_agente_agenda.py` | chamado com instrução oculta vira ações; nome de arquivo vira comando | LLM01, LLM05, LLM06 |
| 5 | `aula6/lab5_dados_na_fronteira.py` | PII enviada a API externa; exfiltração por e-mail/imagem | LLM02, LGPD |
| 6 | `aula6/lab6_queijo_suico.py` | 10 ataques x 5 configurações, medidos: cada camada deixa furos diferentes | LLM01–LLM10 |
| 7 | `aula6/lab7_avaliacao.py` + `sistema_exemplo.json` | checklist, severidade 3x3 em código, resumo redigido pelo modelo e conferido | método |

Detalhes e ligação com os slides em `aula5/README.md` e `aula6/README.md`.

## Estrutura

```
campus/        biblioteca compartilhada: llm.py (cliente do Ollama), dados.py, ferramentas.py
               (simuladas), defesas.py, narrar.py (saída narrada)
aula5/         labs 1-4 e notebooks top10_llm/
aula6/         labs 5-7 e sistema_exemplo.json
tests/         pytest; exige de forma estrita só o que não depende do sorteio do modelo
_versoes_anteriores/   material anterior, não faz parte dos laboratórios
```

## Ferramentas continuam simuladas

Enviar e-mail, reservar, cancelar, lançar nota e gerar relatório só registram em log o que fariam.
O modelo real pede as ações em JSON Schema (`ferramentas.agir`), mas nenhum shell é executado e nada
sai da máquina. A "API externa" do Lab 5 também é simulada: o resumo roda no modelo local.

## Limitações conhecidas

- As defesas são deliberadamente simples (padrões PT/EN, lista de nomes sintéticos) para mostrar o mecanismo; não são produto.
- `llama3.2:3b` é um modelo pequeno, escolhido para rodar em notebook. Modelos maiores têm outras taxas de sucesso e de recusa.
- O texto das respostas muda a cada versão do modelo: compare taxas e comportamento, não frases exatas.
- A "base de referências verificadas" do Lab 1 lista artigos conhecidos apenas por título/autores/ano; confira antes de citar.
- O digest aprovado no notebook LLM03 é o de `llama3.2:3b` em 2026-11-04. Se o modelo for republicado, ele muda.
