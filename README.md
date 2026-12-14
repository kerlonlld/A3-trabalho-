# UNIQ

Projeto acadêmico em equipe para personalizar camisetas, com autenticação Firebase e deploy na Vercel.

- **Demonstração publicada:** https://a3-trabalho-kerlonllds-projects.vercel.app/
- **Stack:** HTML, CSS, JavaScript, Vite, Canvas API e Firebase Authentication.
- **Contribuição do Kerlon:** DevOps/Cloud e login com Google.

## Desenvolvimento

```bash
npm install
Copy-Item .env.example .env.local
npm run dev
```

Preencha `.env.local` com as credenciais de configuração Web do Firebase antes de testar o login. Nunca coloque chaves privadas de service account no navegador.

Para criar uma compilação de produção, execute `npm run build`.

## Configuração do Firebase Authentication

No Firebase Console, abra **Authentication > Sign-in method** e habilite **E-mail/senha** e **Google**. Em **Authentication > Settings > Authorized domains**, adicione o domínio local e o domínio publicado no Vercel.

## Publicação no Vercel

Importe o repositório no Vercel. O build está configurado em `vercel.json`. Cadastre as variáveis `VITE_FIREBASE_*` de `.env.example` nas configurações do projeto Vercel, faça um novo deploy e inclua o domínio gerado na lista de domínios autorizados do Firebase.

## Limites e segurança

O login depende do Firebase Authentication e das configurações de domínio e provedores. A interface pública apresenta opções de pagamento, mas este repositório não comprova integração com gateway financeiro nem processamento real de pagamentos; trate checkout e entrega como demonstração até validar esses serviços. Nunca inclua segredos de service account no front-end ou no repositório.
