# Projeto Daniela Guerreiro — site

Site sofisticado da Dani Guerreiro (terapeuta e treinadora emocional), com identidade visual forte e assinatura dela como elemento da marca. Atendimento online e presencial. Instagram: @daniguerreiro.mentoria.

- **Repositório:** https://github.com/andregomesabc/DanielaGuerreiro
- **Prévia (GitHub Pages, branch `main`):** https://andregomesabc.github.io/DanielaGuerreiro/

## Etapa 1 (esta versão, 30/12/2026)

- Página inicial completa e clicável: hero com assinatura, sobre resumido, mentorias/treinamentos, online e presencial, como funciona, FAQ curto, formulário e WhatsApp flutuante.
- Formulário (nome, WhatsApp, e-mail, o que a pessoa procura, mensagem curtinha) já funciona caindo no WhatsApp comercial público do Instagram da cliente, com a mensagem montada. O número não aparece escrito na página, só nos links de conversa.
- Assinatura desta etapa é tipográfica (proposta), substituível pela assinatura real da cliente quando ela enviar.
- Foto usada: foto de perfil pública do Instagram @daniguerreiro.mentoria, baixada em 30/12/2026 (original 150×150, ampliada e tratada). Substituir por fotos profissionais em alta qualidade quando a cliente enviar — os posts recentes do Instagram não trouxeram URL direta das fotos pelo conector, e vários são pessoais/familiares.

## Pendente

- **Textos dela**: André vai passar informações/textos da cliente; ajustar sobre, mentorias e FAQ com o material real. Não inventar cidade do presencial, formação, registro profissional, preços, depoimentos ou resultados.
- **Assinatura real** e fotos profissionais em alta.
- **Etapa 3 — planilha**: gravar os envios do formulário numa planilha do Google Sheets como base/CRM (mesmo esquema do site da CrescerSL). O ponto de integração já está preparado em `index.html`: constante `PLANILHA_ENDPOINT` (vazia = nada é gravado ainda) e função `registrarNaPlanilha`. Falta criar a planilha, o "porteiro" Apps Script e preencher o endereço.
- **Etapa 4 — publicação**: política de privacidade, termos, SEO completo e publicação oficial (Cloudflare/domínio) só com aprovação. A prévia atual é só para acompanhamento.

## Ajuste de 30/12/2026 (pedido de André)

- Beach tennis fora do site: é só lazer da cliente, sem relação com a parte terapêutica. Removidas todas as referências a beach tennis, quadra e esporte; posicionamento só como terapeuta/treinadora emocional (mentalidade, performance emocional, mentorias e treinamentos, online e presencial).
- Valores só "via consulta" (nota nos cartões e no FAQ), nenhum preço na página.
- Abertura mais moderna e sofisticada, com 3D elegante: foto em camadas com profundidade, leve inclinação que responde ao mouse no computador (estável no celular, respeita `prefers-reduced-motion`), assinatura grande em camada por cima, cartões flutuantes de vidro (Online e presencial / Mentorias e treinamentos) e brilho ameixa-dourado no fundo.
- Foto da abertura ainda é a de perfil (lugar reservado bem apresentado, troca fácil no código, comentário sinalizado); André pediu foto mais profissional do Instagram — busca em andamento. A segunda foto (sobre) foi mantida.
- Texto real da cliente incorporado em 30/12/2026 (passado por André): Daniela Guerreiro, terapeuta e mentora energética, mais de 8 anos na área terapêutica e vibracional; especialidade em mentorias, terapias vibracionais e conteúdos digitais para libertação emocional, reconexão com a essência e transformação profunda da mulher; missão de ajudar mulheres a se sentirem completas nas áreas emocional, espiritual, mental e física. Hero, sobre, cartões, FAQ, formulário e rodapé ajustados a esse posicionamento, sem inventar além do texto.
