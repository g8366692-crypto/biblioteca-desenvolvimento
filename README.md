# Biblioteca Técnica do Desenvolvimento — HiTech

Sistema web (GitHub Pages + Supabase) com caixas, frascos, tampas, rótulos, etiquetas, FDS, fichas técnicas, laboratório, códigos de barras e validade.

- Login: mesmo usuário e senha do site de desenvolvimento (mesmo projeto Supabase, `config.js`).
- Dados: arquivo `biblioteca/dados.json` no bucket `hitech-evidencias` (cópia diária em `biblioteca/backup/`).
- Arquivos: `biblioteca/arquivos/<tipo>/` no mesmo bucket.
- `seed.json`: base inicial montada das planilhas da pasta do Desenvolvimento; só é usada se `dados.json` ainda não existir.
