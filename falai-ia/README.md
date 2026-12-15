# FALAÍ IA — inglês com inteligência artificial

PWA instalável em português, com API serverless na Vercel.

## O que o app faz
1. **Avaliação inicial**: 20 perguntas (4 por nível, de A1 a C1) que somam **0 a 100** pontos, mais um texto curto em inglês.
2. **Nível**: 0–39 Básico · 40–69 Intermediário · 70–100 Avançado.
3. **Plano de estudo de 4 semanas** (5 dias por semana) gerado pela IA conforme nota, pontos fracos, objetivo e tempo diário. Se a IA falhar, entra um plano padrão do nível.
4. **Praticar**: conversa com a tutora Lia, com correções, áudio (🔊) e microfone (🎤) em inglês.

O progresso fica salvo só no aparelho (localStorage).

## Rodar localmente
1. `npm install`
2. Crie `.env.local` na raiz:
   ```env
   GROQ_API_KEY=sua_chave_nova
   GROQ_MODEL=openai/gpt-oss-20b
   ```
3. `npm run dev`

## Publicar
Importe o repositório na Vercel e cadastre `GROQ_API_KEY` e `GROQ_MODEL` em **Settings → Environment Variables**. Faça redeploy.

**Nunca** coloque a chave no código nem no GitHub. O `.env.local` já está no `.gitignore`.
