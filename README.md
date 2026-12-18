# Portal Institucional SEFAZ-SP

Projeto inicial organizado para publicação no GitHub Pages.

## Estrutura de pastas

```text
portal_sefaz_sp/
├── index.html                 # Entrada do portal
├── assets/
│   ├── css/styles.css         # Visual e responsividade
│   ├── js/app.js              # Navegação e funcionalidades do protótipo
│   └── img/                   # Logotipos, brasões e fotos
├── pages/                     # Reservado para páginas HTML independentes
├── supabase/
│   ├── schema.sql              # Estrutura inicial do banco
│   └── functions/
│       └── login-by-id/        # Exemplo de função de autenticação
├── .nojekyll
└── README.md
```

## Como abrir

Extraia o ZIP e abra `index.html`. Para testar com mais estabilidade, use a extensão Live Server no Visual Studio Code.

## Como enviar ao GitHub

1. Baixe e extraia o ZIP.
2. Entre no repositório GitHub criado para o portal.
3. Clique em **Add file > Upload files**.
4. Abra a pasta `portal_sefaz_sp` extraída e arraste **todo o conteúdo dela** (index.html, assets, pages, supabase, README e .nojekyll) para a área de envio. Não envie apenas o ZIP.
5. Clique em **Commit changes**.
6. Abra **Settings > Pages**.
7. Em **Build and deployment**, selecione **Deploy from a branch**.
8. Escolha a branch `main` e a pasta `/ (root)`, depois salve.
9. Aguarde o endereço público aparecer na seção Pages.

## Atenção: protótipo, não produção

O projeto ainda não está conectado ao seu projeto Supabase. O modo local é apenas demonstração e salva dados no navegador. Não use dados reais, documentos sigilosos ou credenciais reais até concluir a integração e revisar as regras de segurança.

A autenticação administrativa deve ser validada no servidor/Supabase. Não coloque senhas no HTML, JavaScript ou repositório. A senha informada na conversa não foi inserida no código.

## Supabase

- Execute `supabase/schema.sql` no SQL Editor do seu projeto.
- Configure Auth, perfis, permissões e políticas RLS.
- Revise e configure a Edge Function `login-by-id` antes de utilizá-la.
- O cliente deve usar somente a chave pública `anon`; nunca publique `service_role`.

## Publicações em PDF

O protótipo abre uma versão formatada para impressão. No diálogo do navegador, escolha **Salvar como PDF**. A geração e o armazenamento automático no Supabase ainda precisam ser implementados.
