# Viralize Vendas — V1

Aplicação independente da IA de legendas e da Academy. Chat de consultoria comercial, preto/amarelo, senha geral, nicho editável e histórico local de 24 horas após a última mensagem. 100 interações por navegador/dia (inclusive roteiros prontos; não são tokens técnicos), renovadas à meia-noite de Brasília. Limpar histórico não limpa o contador no servidor. Sem cadastro individual, o limite não é garantia por pessoa. Cookies de autenticação duram 24h. Há limite por rede de 1.000 interações/dia e 12 tentativas de login por hora.

## Publicação (não substitua a IA de legendas)
1. Crie um repositório NOVO no GitHub chamado `viralize-vendas`. Extraia este ZIP e coloque o conteúdo na raiz do repositório, sem pasta extra. Envie com GitHub Desktop.
2. Cloudflare → Workers & Pages → Create → conecte o repositório novo. Worker `viralize-vendas`, branch `main`, comando de deploy `npx wrangler deploy`; sem comando de build, raiz do projeto. Se usar terminal: `npm install`, `npx wrangler login`, `npx wrangler deploy`.
3. No novo Worker, Settings → Variables and Secrets → Add → Secret `ADMIN_PASSWORD`, com a senha que deseja oferecer aos clientes. Não coloque a senha no GitHub. Alternativa CLI: `npx wrangler secret put ADMIN_PASSWORD`.
4. O wrangler.toml configura os bindings `AI` (Workers AI), `SALES_QUOTA` (Durable Object SQLite novo) e `ASSETS`. Não use os objetos da IA de legendas. Se o deploy falhar, confira os logs do deploy e a configuração da conta. `compatibility_date` pode ser ajustada se o ambiente exigir.
5. Abra a URL workers.dev exibida pelo Cloudflare, entre com a senha, preencha o nicho e teste um roteiro pronto e uma pergunta específica. Só após testar, cadastre a URL em IA de vendas na Academy.

## Economia e funcionamento
- 18 roteiros pré-escritos, acionados por botões ou frases reconhecidas; 12 grupos de nichos recebem sugestões específicas. Nichos livres recebem o nome personalizado; perguntas particulares usam o modelo. Não há fine-tuning de pesos: base de conhecimento por regras e prompt especializado.
- Roteiros e saudações não chamam Workers AI. Contam para as 100 interações diárias. Perguntas específicas chamam IBM Granite 4 Micro, com Llama 3.1 8B FP8 Fast de reserva. Até 240 tokens de saída, até 750 caracteres de contexto anterior, entrada até 1.800 caracteres. O modelo principal pode ser alterado pela variável `SALES_MODEL`. Qualidade e disponibilidade real dependem da conta.
- Teto de 400 solicitações personalizadas/dia em `GLOBAL_AI_LIMIT`. Não é teto de Neurons: um fallback pode chamar outro modelo e o tamanho de entrada varia. Outros Workers da conta compartilham a franquia do Workers AI; se o provedor devolver erro 3036, as chamadas personalizadas pausam até 00:00 UTC (21h Brasília). Os roteiros prontos seguem disponíveis até o limite individual. No plano pago, este teto não garante custo zero. Falhas de geração contam na cota para evitar abuso.
- Apenas contadores e identificadores de dispositivo/rede protegidos por hash são guardados no Durable Object, com expiração. Textos são guardados no navegador; as perguntas personalizadas são enviadas ao modelo. Não inclua informações sensíveis dos clientes. A limpeza do navegador ocorre ao abrir/retornar à página ou enquanto a página está aberta. Sem upload de imagens, por economia.
- Ao alcançar 100 interações, oferece cotação de IA exclusiva pelo WhatsApp 85 99674-6870 e link para Academy. Sem checkout e sem preço fixo.

## Testes
`npm test` com Node >=22: nove testes automatizados com SQLite local e IA simulada. Interface desktop e mobile conferida no Chromium com API/armazenamento simulados. Deploy e qualidade da inferência real ainda precisam ser testados na conta Cloudflare.
