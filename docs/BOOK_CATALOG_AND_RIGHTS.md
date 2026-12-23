# Catálogo mundial e distribuição legal — BookMatch 4.0

## Objetivo
O catálogo deve descobrir obras de muitos países, idiomas, épocas e gêneros sem copiar arquivos protegidos nem prometer downloads que a fonte não autoriza.

## Fontes de metadados e descoberta
- **Open Library Search API**: https://openlibrary.org/dev/docs/api/search
  - Pesquisa por título, autor, assunto e idioma; usar paginação.
  - Os registros bibliográficos e capas não significam que o arquivo integral esteja liberado para download.
  - Respeitar as diretrizes de uso e evitar coleta em massa.
- **Project Gutenberg / Gutendex**: https://gutendex.com/
  - Catálogo de ebooks com formatos disponibilizados pelo Gutenberg, incluindo EPUB e HTML em obras que os tenham.
  - Exibir links diretos da edição e metadados; verificar avisos de direitos autorais por país antes de distribuir.
- **Internet Archive / Open Library**: usar apenas opções de empréstimo/visualização autorizadas pela própria plataforma. Não contornar DRM, fila, empréstimo ou restrições de acesso.

## Regras de direitos autorais
1. EPUB/PDF para download só quando a fonte disponibilizar explicitamente o formato e a licença permitir.
2. Não hospedar cópias de livros comerciais, traduções ou edições protegidas sem licença/permissão.
3. Domínio público varia conforme país, autor, data de morte, tradução e edição. A equipe deve verificar a situação jurídica aplicável, inclusive no Brasil.
4. Para obras protegidas, oferecer metadados, capa conforme política da fonte, sinopse e link para compra, biblioteca, empréstimo ou página oficial — nunca um download não autorizado.
5. Registrar fonte, URL da edição, formato, licença/aviso e data de verificação.

## Taxonomia inicial
Literatura; romance; poesia; contos e crônicas; teatro; fantasia; ficção científica; terror; mistério/policial; aventura; histórica; distopia; realismo mágico; biografia/memórias; história; filosofia; religião e mitologia (com classificação neutra); ciências; tecnologia; matemática; medicina; educação; artes; música; fotografia; arquitetura; direito; economia; negócios; política; sociologia; psicologia; meio ambiente; agricultura; culinária; viagens; idiomas; infantojuvenil; quadrinhos e mangás; ensaios; referência e livros didáticos.

## Arquitetura necessária
- Frontend GitHub Pages: catálogo pesquisável e links para fontes.
- Supabase Auth: contas e sessões.
- Supabase Postgres: perfis, estantes, favoritos, progresso, resenhas, citações, metas e clubes.
- Row Level Security: cada pessoa só altera os próprios registros; conteúdo público tem políticas explícitas.
- Edge Function: chamadas de IA com segredo no servidor, limites de uso e validação.
- Importação de catálogo: pesquisa sob demanda e cache moderado; não replicar indiscriminadamente bases de terceiros.

## Critérios de aceite
- Busca paginada e filtros por gênero/idioma/autor/época.
- Indicação visível da fonte e do tipo de acesso: download livre, leitura online, empréstimo, prévia ou link externo.
- Botões EPUB/PDF somente quando houver URL real e permissão compatível.
- Não rotular livro como gratuito apenas por constar no catálogo.
- Testes mobile, acessibilidade, falhas de API, ausência de capa e resultados vazios.
