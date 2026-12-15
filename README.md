# RPG - Trilha (Dashboard)

Projeto React + TypeScript com persistencia em Supabase para usuarios, estado da campanha, personagens, tecnicas, efeitos e equipamentos.

## Requisitos

- Node.js 20+
- Projeto Supabase ativo

## Configuracao do Supabase

1. Abra o SQL Editor do seu projeto Supabase.
2. Execute o script `supabase/schema.sql` (inclui tabelas + bucket `rpg-images` para upload de imagens).
3. Copie `.env.example` para `.env.local` e preencha com os dados do seu projeto Supabase (nunca commite valores reais):

```env
VITE_SUPABASE_URL=https://seu-projeto.supabase.co
VITE_SUPABASE_ANON_KEY=sua-anon-key
```

Observacoes:
- Nenhum usuario padrao e criado pelo codigo: crie o acesso pela tela de cadastro do app, com senha definida por voce. Nunca versione senhas reais.
- A persistencia da campanha foi segmentada em tabelas separadas (`campaign_meta`, `campaign_characters`, `campaign_equipment`, `campaign_bestiary_monsters`, `campaign_bestiary_notes`) para reduzir payload em tempo real.
- O app mantem fallback para `campaign_states` e migra automaticamente os dados legados para o modelo novo quando as tabelas segmentadas existem.

## Rodando localmente

1. Instale dependencias:
   `npm install`
2. Inicie em modo desenvolvimento:
   `npm run dev`
3. Build de producao:
   `npm run build`
