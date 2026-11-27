# VOID — Capítulo 12 (base REAL do professor)

**Uso principal no VS Code para acompanhar a aula 12.** Criado copiando os arquivos de `p2_cap_11.zip` enviado pelo aluno e adicionando apenas o conteúdo do capítulo 12 (INSERT/SELECT de perfis), além da identidade visual VOID.

## Correspondência com o material

- `app.py`, `db.py`, `banco.sql`, `testar_conexao.py` na raiz — mesma organização do professor.
- `templates/layout/base_menu.html` e `base_limpa.html` — mesma arquitetura do Capítulo 11.
- `validacoes/validacoes_perfil.py`, `templates/perfis/perfil_form.html` e `perfis_lista.html` — Capítulo 12.
- As rotas `/perfis` e `/perfis/inserir` usam `execute_query`, `execute_insert`, PRG, `flash` e CSRF.
- Login ainda é **provisório**, exatamente como na aula. A listagem agora tem somente o botão **Editar** para perfis; não foi adicionado botão nem função de exclusão.
- Arquivos de estilo e banner VOID são personalizações visuais que não alteram a arquitetura de aulas.
- O banco `gestao` mantém **exatamente o `banco.sql` que veio no ZIP do professor**; não foi criado `pedidos`.

## Preparar no Windows / XAMPP

1. No VS Code, abra **esta pasta** (não abra o ZIP pelo WinRAR).
2. Ligue **MySQL** no XAMPP. No phpMyAdmin, importe `banco.sql`.
3. Terminal: `python -m venv venv` e depois `venv\Scripts\activate`.
4. Terminal: `pip install -r requirements.txt`.
5. Copie `.env.example` como `.env` (`copy .env.example .env`) e preencha **DB_NAME=gestao**, senha do MySQL e gere uma SECRET_KEY única.
6. Rode `python testar_conexao.py`; depois `python app.py`.
7. Abra `http://127.0.0.1:5000`, entre pelo botão provisório e abra **Perfis**.
8. Cadastre `Administrador`, `Gerente` e `Usuário` (com o acento exatamente assim), que serão usados nas aulas seguintes.

## Atenção

- **Não execute `banco.sql` com `DROP DATABASE` descomentado**, pois isso apagaria os dados.
- `db.py` inicializa o pool ao importar; sem MySQL e `.env` o servidor não sobe (como no professor).
- Nunca publique `.env`, `venv` ou senhas reais no GitHub.
- Não mescle este projeto com o ZIP completo. Evolua este projeto nas aulas 13, 14, ...

Material: https://gti-fatec-jahu.github.io/PI-GTI-2026-2/
