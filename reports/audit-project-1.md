# Auditoria de Arquitetura — code-smells-project

> 2026-11-30 · Python 3 + Flask 3.1.1 + flask-cors + SQLite (sqlite3) · 4 arquivos / ~780 linhas
> Escopo: `app.py`, `controllers.py`, `models.py`, `database.py`
> Fora: `README.md`, `__pycache__`, banco `loja.db` (dados de exemplo)

## Resumo

| Severidade | Achados |
|---|---|
| CRITICAL | 3 |
| HIGH | 5 |
| MEDIUM | 5 |
| LOW | 4 |
| **Total** | **17** |

A aplicação funciona, mas não tem camada de serviço nem autenticação: rotas
administrativas executam SQL recebido do cliente, todo SQL é montado por
concatenação e as credenciais estão no código e na resposta de `/health`.

## Achados

### F-01 · Rotas administrativas sem autenticação, uma delas executando SQL do cliente — CRITICAL

- **Anti-pattern:** AP-02 · Superfície administrativa exposta / execução arbitrária
- **Local:** `app.py:59-78`; `app.py:47-57`
- **Evidência:**
  ```python
  @app.route("/admin/query", methods=["POST"])
  def executar_query():
      dados = request.get_json()
      query = dados.get("sql", "")
      ...
      cursor.execute(query)
  ```
- **Impacto:** qualquer cliente, sem credencial, lê ou altera o banco inteiro
  (`SELECT` devolve dados; qualquer outro comando é comitado na linha 75), e
  `/admin/reset-db` apaga as quatro tabelas. É execução arbitrária remota, não
  "ferramenta interna": a rota sobe junto com a aplicação e é alcançável de fora.
- **Correção:** remover as duas rotas; a operação de reset vira comando de CLI com
  SQL fixo, fora do processo web.
  → `playbook-refatoracao.md` T-02

### F-02 · `SECRET_KEY` hardcoded e devolvida publicamente por `/health` — CRITICAL

- **Anti-pattern:** AP-01 · Segredos hardcoded
- **Local:** `app.py:7`; `controllers.py:289`
- **Evidência:**
  ```python
  app.config["SECRET_KEY"] = "minha-chave-super-secreta-123"   # app.py:7
  "secret_key": "minha-chave-super-secreta-123"                # controllers.py:289
  ```
- **Impacto:** o segredo está no histórico do Git para sempre e, pior, é servido
  em um endpoint público (sem autenticação) — qualquer requisição a `/health`
  entrega a chave. Compromete assinatura de sessão/token e impede configuração
  por ambiente.
- **Correção:** ler de variável de ambiente em módulo de config com falha
  explícita no boot, remover o campo da resposta de `/health` e **rotacionar** a
  chave vazada.
  → `playbook-refatoracao.md` T-01

### F-03 · SQL Injection por concatenação em praticamente todo o acesso a dados — CRITICAL

- **Anti-pattern:** AP-03 · SQL Injection por concatenação
- **Local:** `models.py:28`, `:47-50`, `:57-61`, `:68`, `:92`, `:109-111`,
  `:126-129`, `:140`, `:148-151`, `:163-166`, `:174`, `:188`, `:279-281`,
  `:289-299`
- **Evidência:**
  ```python
  cursor.execute("SELECT * FROM produtos WHERE id = " + str(id))          # models.py:28
  cursor.execute(
      "SELECT * FROM usuarios WHERE email = '" + email + "' AND senha = '" + senha + "'"
  )                                                                        # models.py:109-111
  ```
- **Impacto:** o valor recebido vira código SQL. O caso do login (`:109-111`) é
  bypass de autenticação direto — um `' OR '1'='1` devolve o primeiro usuário.
  `buscar_produtos` (`:289-299`) monta a cláusula `WHERE` por concatenação a
  partir de `request.args`.
- **Correção:** parâmetros vinculados (`?`) em todas as queries; nome de
  tabela/coluna dinâmico só com allowlist.
  → `playbook-refatoracao.md` T-03

### F-04 · Concentração de responsabilidades: app com roteamento + SQL, controller com SQL, regra no módulo de dados — HIGH

- **Anti-pattern:** AP-04 · God Class / arquivo onisciente *(não classificado como
  CRITICAL: nenhum arquivo único acumula banco + regra + roteamento ao mesmo
  tempo — a violação está distribuída em três arquivos)*
- **Local:** `app.py:6-9`, `app.py:47-78`, `controllers.py:264-292`,
  `models.py:133-169`, `models.py:235-273`
- **Evidência:**
  ```python
  # controllers.py:264-274 — acesso a banco dentro do controller
  def health_check():
      db = get_db()
      cursor = db.cursor()
      cursor.execute("SELECT 1")
  ```
- **Impacto:** não existe camada de serviço; a aplicação é "MVC parcial" — o nome
  das pastas promete separação que o conteúdo não cumpre. Testar uma regra exige
  subir o servidor e ter banco; reusar a regra fora do HTTP é impossível.
- **Correção:** extrair serviços (pedido, relatório) e repositórios; deixar
  `controllers.py` só traduzindo HTTP e `models.py` só com domínio.
  → `playbook-refatoracao.md` T-04, T-05

### F-05 · Regra de negócio presa na camada de dados e na rota — HIGH

- **Anti-pattern:** AP-05 · Regra de negócio em rota/controller
- **Local:** `models.py:137-146`, `models.py:256-262`, `controllers.py:43-54`
- **Evidência:**
  ```python
  # models.py:256-262 — regra comercial dentro do acesso a dados
  desconto = 0
  if faturamento > 10000:
      desconto = faturamento * 0.1
  elif faturamento > 5000:
      desconto = faturamento * 0.05
  ```
- **Impacto:** cálculo de total, validação de estoque e regra de desconto vivem na
  camada que só deveria ler e gravar. Qualquer job/CLI que precise da mesma regra
  precisa importar o módulo de banco.
- **Correção:** mover as regras para serviços (`PedidoService`,
  `RelatorioService`), recebendo dados já extraídos.
  → `playbook-refatoracao.md` T-05

### F-06 · Senha em texto plano, comparada no SQL e devolvida pela API — HIGH

- **Anti-pattern:** AP-06 · Senha com hash fraco e/ou exposta
- **Local:** `database.py:76-83`, `models.py:83`, `models.py:99`,
  `models.py:110`, `controllers.py:180`
- **Evidência:**
  ```python
  ("Admin", "admin@loja.com", "admin123", "admin"),     # database.py:76
  ...
  "senha": row["senha"],                                 # models.py:83
  ```
- **Impacto:** não há hash nenhum — a senha é gravada e comparada em claro, o
  login é um `WHERE senha = '<valor>'`, e `get_todos_usuarios` /
  `get_usuario_por_id` devolvem o campo `senha` na resposta pública. Vazamento de
  credencial reutilizável em outros sistemas.
- **Correção:** `bcrypt`/`argon2` com salt, verificação em código (não em SQL) e
  remover o campo da serialização.
  → `playbook-refatoracao.md` T-06

### F-07 · Nenhuma autenticação ou autorização em rota alguma — HIGH

- **Anti-pattern:** AP-07 · Autenticação fake / token não verificado
- **Local:** `controllers.py:167-186`, `app.py:11-30`
- **Evidência:**
  ```python
  if usuario:
      print("Login bem-sucedido: " + email)
      return jsonify({"dados": usuario, "sucesso": True, "mensagem": "Login OK"}), 200
  ```
- **Impacto:** o login não emite credencial de sessão (nenhum token, fake ou real)
  e nenhuma das 14 rotas verifica identidade — inclusive as administrativas
  (F-01) e as de dados de usuário. Não existe "área logada"; existe um endpoint
  que confirma senha.
- **Correção:** token assinado com expiração + middleware/decorator de autorização
  nas rotas sensíveis; definir junto ao usuário quais rotas passam a exigir auth.
  → `playbook-refatoracao.md` T-07

### F-08 · Conexão global mutável com efeito colateral escondido no acessador — HIGH

- **Anti-pattern:** AP-08 · Estado global mutável / acoplamento sem DI
- **Local:** `database.py:4-11`, `database.py:14-54`, `database.py:56-84`
- **Evidência:**
  ```python
  db_connection = None
  db_path = "loja.db"

  def get_db():
      global db_connection
      if db_connection is None:
          db_connection = sqlite3.connect(db_path, check_same_thread=False)
  ```
- **Impacto:** a conexão é um singleton de módulo mutado, compartilhado entre
  requisições com `check_same_thread=False` (trava de thread desligada à mão).
  Além disso, **pedir a conexão cria schema e insere seed** — um `get_db()` que
  escreve no banco. Não há como testar sem tocar o arquivo real, nem como trocar
  o banco por ambiente.
- **Correção:** app factory + injeção da sessão por request, `teardown` fechando a
  conexão, schema/seed movidos para script de inicialização.
  → `playbook-refatoracao.md` T-08

### F-09 · CORS liberado para qualquer origem e debug ligado em produção — MEDIUM

- **Anti-pattern:** AP-11 · Middleware sem restrição
- **Local:** `app.py:8-9`, `app.py:88`, `controllers.py:286-288`
- **Evidência:**
  ```python
  app.config["DEBUG"] = True
  CORS(app)
  ...
  app.run(host="0.0.0.0", port=5000, debug=True)      # app.py:88
  ```
- **Impacto:** qualquer domínio consome a API em nome do usuário, e
  `debug=True` com `host="0.0.0.0"` expõe console interativo e stack traces na
  rede. `/health` ainda anuncia `"ambiente": "producao"` e `"debug": True`.
- **Correção:** origens explícitas por ambiente por config e debug desligado fora
  de dev; em produção, servidor WSGI.
  → `playbook-refatoracao.md` T-11

### F-10 · Validação de entrada duplicada entre rotas e sem verificação de tipo — MEDIUM

- **Anti-pattern:** AP-12 · Validação ausente ou duplicada
- **Local:** `controllers.py:28-54`, `controllers.py:72-90`
- **Evidência:**
  ```python
  if "nome" not in dados:
      return jsonify({"erro": "Nome é obrigatório"}), 400
  if "preco" not in dados:
      return jsonify({"erro": "Preço é obrigatório"}), 400
  ```
- **Impacto:** o mesmo bloco aparece em `criar_produto` e `atualizar_produto`
  (com regras divergentes: a validação de tamanho do nome só existe na criação).
  `preco < 0` (linha 43) compara sem checar tipo — string vira `TypeError` e
  escapa como 500.
- **Correção:** schema único por recurso (Pydantic/Marshmallow) na fronteira.
  → `playbook-refatoracao.md` T-12

### F-11 · Validação e baixa de estoque em passos separados, sem rollback explícito — MEDIUM

- **Anti-pattern:** AP-13 · Operação de escrita sem transação
- **Local:** `models.py:139-146`, `models.py:154-166`
- **Evidência:**
  ```python
  for item in itens:
      cursor.execute("SELECT * FROM produtos WHERE id = " + str(item["produto_id"]))
      ...
      if produto["estoque"] < item["quantidade"]:
          return {"erro": "Estoque insuficiente para " + produto["nome"]}
  ```
- **Impacto:** o estoque é conferido num laço e decrementado em outro, com o preço
  relido (`:155`) entre eles. Duas requisições simultâneas podem passar da
  conferência e derrubar o estoque negativo; erro no meio do caminho depende de
  rollback implícito do driver, sem tratamento explícito.
- **Correção:** um único caso de uso transacional que valida e baixa na mesma
  operação, com baixa condicional (`UPDATE ... WHERE estoque >= ?`).
  → `playbook-refatoracao.md` T-13

### F-12 · N+1: consultas dentro de laço, três níveis de cursor — MEDIUM

- **Anti-pattern:** AP-09 · N+1 / consulta dentro de loop
- **Local:** `models.py:187-199`, `models.py:219-231`
- **Evidência:**
  ```python
  for row in rows:
      cursor2.execute("SELECT * FROM itens_pedido WHERE pedido_id = " + str(row["id"]))
      for item in itens:
          cursor3.execute("SELECT nome FROM produtos WHERE id = " + str(item["produto_id"]))
  ```
- **Impacto:** listar N pedidos dispara 1 + N + (N × itens) consultas. O relatório
  de vendas ainda soma 5 `COUNT` separados (`:239-254`) que cabem em uma consulta
  agregada.
- **Correção:** `JOIN` único (ou eager loading) na camada de repositório.
  → `playbook-refatoracao.md` T-09

### F-13 · Listagens sem paginação — MEDIUM

- **Anti-pattern:** AP-10 · Ausência de paginação
- **Local:** `models.py:7`, `models.py:75`, `models.py:206`, `controllers.py:124`
- **Evidência:**
  ```python
  cursor.execute("SELECT * FROM produtos")     # models.py:7, sem LIMIT
  ```
- **Impacto:** `/produtos`, `/usuarios` e `/pedidos` devolvem a tabela inteira,
  cada um montando o dicionário de cada linha em Python. Com volume real, a
  resposta degrada até derrubar o processo.
- **Correção:** paginação com `limit`/`offset`, default e teto no repositório.
  → `playbook-refatoracao.md` T-10

### F-14 · Respostas sem envelope consistente entre rotas — LOW

- **Anti-pattern:** AP-14 · Resposta sem envelope padronizado
- **Local:** `controllers.py:9`, `:20`, `:58`, `:93`, `:206`, `:276-290`
- **Evidência:**
  ```python
  return jsonify({"dados": produtos, "sucesso": True}), 200
  return jsonify({"erro": "Produto não encontrado", "sucesso": False}), 404
  return jsonify({"sucesso": True, "mensagem": "Produto atualizado"}), 200
  ```
- **Impacto:** três formatos conviventes para sucesso (com e sem `dados`, com e
  sem `mensagem`), erro às vezes com `sucesso: False` e às vezes sem, e `/health`
  com um quarto formato (`status`, `counts`, `db_path`). O cliente precisa
  tratamento ad-hoc por endpoint.
- **Correção:** envelope único + handler central. **Muda o corpo da resposta** —
  aplicar só com aval explícito (ver alerta de contrato em T-14).
  → `playbook-refatoracao.md` T-14

### F-15 · Log exclusivamente por `print` — LOW

- **Anti-pattern:** AP-17 · Log por `print`/`console.log`
- **Local:** `controllers.py:11`, `:61`, `:106`, `:179`, `:208-210`, `app.py:56`
- **Evidência:**
  ```python
  print("ENVIANDO EMAIL: Pedido " + str(resultado["pedido_id"]) + " criado para usuario " + str(usuario_id))
  ```
- **Impacto:** sem nível, sem correlação e sem destino configurável; os "envios"
  de e-mail/SMS/push das linhas 208-210 são texto em stdout que ninguém consome.
  Log é a única observabilidade da aplicação hoje.
- **Correção:** `logging` com níveis (ver também a tabela de APIs deprecated).
  → `playbook-refatoracao.md` T-15

### F-16 · Concatenação de string em vez de interpolação — LOW

- **Anti-pattern:** AP-16 · Concatenação de string em vez de interpolação
- **Local:** `controllers.py:8`, `:11`, `:54`, `:57`, `:208`,
  `models.py:143`
- **Evidência:**
  ```python
  print("Listando " + str(len(produtos)) + " produtos")
  ```
- **Impacto:** legibilidade e risco de erro de tipo (`str()` manual em todo
  lugar); some quando alguma variável vem `None`.
- **Correção:** f-strings.
  → `playbook-refatoracao.md` T-15

### F-17 · Números mágicos e sombreamento de `id` — LOW

- **Anti-pattern:** AP-15 · Nomenclatura ruim / magic numbers
- **Local:** `models.py:257-262`, `controllers.py:56`, `controllers.py:160`
- **Evidência:**
  ```python
  if faturamento > 10000:
      desconto = faturamento * 0.1
  elif faturamento > 5000:
      desconto = faturamento * 0.05
  ```
- **Impacto:** as faixas de desconto não têm nome nem fonte única — mudar a
  política exige lembrar que ela mora em `relatorio_vendas`. `id` usado como
  variável local sombreia o `id` embutido e diz pouco sobre o valor.
- **Correção:** constantes nomeadas (`FAIXAS_DESCONTO`) e nomes descritivos.
  → `playbook-refatoracao.md` T-15

## APIs deprecated

| Local | API obsoleta | Substituta | Severidade |
|---|---|---|---|
| `controllers.py:11`, `app.py:56` | `print()` no caminho de requisição | `logging.getLogger(__name__)` | MEDIUM |
| `app.py:9` | `CORS(app)` sem escopo (padrão permissivo) | `CORS(app, resources={...})` | MEDIUM |

Ambos já estão contabilizados uma única vez nos achados (F-15 e F-09) — a tabela
é referência cruzada, não soma à contagem.

Verificado e **não encontrado** no projeto: `datetime.utcnow()`, `.query.get()`,
`@app.before_first_request`, `hashlib.md5`/`sha1`, APIs obsoletas de Node
(projeto é Python).

## Fora de escopo / não avaliado

- `database.py:76-83` usa senhas literais de exemplo (`admin123`) no seed: é dado
  de fixture, não segredo de infraestrutura — reforça F-06, mas não foi contado
  como achado próprio.
- `README.md` do projeto não foi auditado.
- A validação de comportamento (boot + requisições) faz parte da Fase 3 e ainda
  não foi executada — **nenhum arquivo foi modificado**.

## Próximo passo — confirmação

A Fase 3 (refatoração) altera arquivos e **só começa com confirmação explícita**.
Responda:

1. **Aprovar tudo** e seguir para a refatoração dos 17 achados; ou
2. **Aprovar só parte** (diga quais IDs: F-01, F-03, F-09...); ou
3. **Ajustar o relatório** (diga o que está errado ou faltando).

Sugestão de corte mínimo, se preferir começar pequeno: **F-01, F-02, F-03, F-06,
F-09** — são os cinco que não dependem de mudar contrato de resposta e resolvem
todo o risco de segurança. F-14 (envelope) e F-13 (paginação) mudam o corpo das
respostas e precisam de decisão sua.
