# Clínica Viver: landing page (proposta)

Site de uma página (HTML, CSS e JavaScript juntos em `index.html`, fotos em `img/`). Sem build, sem dependências.
Feito a partir do template da Clínica Essenciale (proposta recusada). Para ver: abrir o `index.html` no navegador.

## Cliente (fontes: Wellhub das duas unidades, fachada, bio do Instagram e bio.site/ClinicaViverfisio)
O site é da Clínica Viver inteira, com duas unidades. Não generalizar por região nem tratar como só Vila Velha.

- **Vila Velha (Ataíde):** R. Pres. Getúlio Vargas, 105 (número da bio do Instagram e da parede; o Wellhub diz 244), 29119-135. WhatsApp (27) 99749-6611, fixo (27) 3140-6611, @clinicaviver.vilavelha, e-mail espacoviverfisioterapia@hotmail.com, Facebook "Espaço Viver". Seg a sex 6h–11h e 15h–20h. Wellhub 4,95 (81). Crefito RE001361 (na porta). Mapa e "Como chegar" usam as coordenadas do bio.site (-20.343079,-40.320644).
- **Cariacica (Itacibá):** R. Argeu Pinheiro, 7, 29150-315, ~350 m da Praça de Itacibá. WhatsApp (27) 99282-3953 (confirmado no bio.site/ClinicaViverfisio), @clinicaviver.cariacica (o Wellhub ainda mostra o antigo @clinicaviverfisio). Seg a sex 7h–12h e 15h–20h. Wellhub 5,0 (24). Tem Neopilates.
- Nota combinada no site: 4,96 em 105 avaliações (média ponderada das duas).
- Serviços (porta de Vila Velha): fisioterapia geral, pilates, quiropraxia, agulhamento a seco, RPG, auriculoterapia, ventosaterapia, LPF, drenagem linfática, bandagem, liberação miofascial, ozonioterapia, atendimento domiciliar. Em Cariacica só estão confirmados pilates, fisioterapia, RPG, terapias e atendimento domiciliar (posts do @clinicaviver.cariacica); o site diz isso no cartão da unidade e numa pergunta frequente. Atualizar quando a clínica confirmar o resto.
- Benefícios: Wellhub (pilates, nas duas). Cartão de Todos: condições especiais em pilates, fisioterapia, RPG e terapias (post do Instagram).
- Parceiros (arte do Instagram): SINDIUPES, ABMES, SIGMATES, AMBEP, SUPORT-ES, SINASES, SINDPPENAL, ASPRA-ES. Logos em `img/parceiros/`, recortados da arte do Instagram (baixa resolução, ~100 px); trocar pelos originais se a clínica mandar.
- Slogans: "Invista no que é importante, invista em você." e "Cuidar de você é o que nos move!"
- Avaliações do Google (prints enviados pelo cliente): 6 depoimentos reais, texto original (só tirei emojis), nome abreviado. Não sabemos de qual unidade é cada um, por isso a seção não cita unidade. Sem dados: equipe.

## Como o site trata as duas unidades
- Botões "Agendar" gerais abrem um diálogo para escolher a unidade; a mensagem sai como "Olá, unidade X! ...". Sem JS, levam para #contato.
- Botões dentro do cartão de cada unidade (`data-u="vv"`/`"cc"`) vão direto para o WhatsApp dela.
- Horários ficam no objeto `U` do script; o "aberto agora" lê `data-st`.

## Identidade visual (tirada do logo)
- Logo: duas figuras-árvore. "Clínica" e a figura da esquerda em verde-folha; "Viver" e a figura da direita em verde-floresta. Letras em sans humanista.
- Cores: floresta `#134B33` (texto, botões), floresta profunda `#0D3425` (faixas escuras), folha `#8DAE3C` (logo, detalhes), folha escura `#4E7020` (palavras de destaque, 5,4:1), musgo `#4F6B2A` (texto pequeno), broto `#B7D17A` (texto pequeno em faixa escura), fundo `#F6F8F1`, alternativo `#EAF0E1`.
- Fontes: Fraunces (títulos, `opsz` fixo em 40, sem itálico) e Source Sans 3 (texto; parecida com a letra do logo).
- Símbolo vetorizado a partir do logo de 1150 px do Wellhub: `img/viver-simbolo.svg` (cores) e `img/viver-simbolo-claro.svg` (fundo escuro). Pedir o logo original em vetor e trocar.
- Folhas (forma do logo) no lugar dos pontos da Essenciale: ao lado da foto do topo e acima do chamado final.
- Contraste mínimo 4,5:1 em texto pequeno (conferido).

## Fotos
- `img/viver-*.webp`: 5 fotos de Vila Velha (Wellhub). `img/viver-cariacica-*.webp`: fotos de Cariacica (Wellhub, originais de 3024 px, salvas em 2400 px). `img/viver-hero.webp`: recorte vertical do estúdio de Cariacica, em alta resolução, para o arco do topo. As de Vila Velha só existem em 1600 px (limite do Wellhub; a da fachada é quadro de vídeo, 1200 px): pedir as fotos originais do celular para trocar. `img/pexels-*.webp`: 3 fotos de banco (Pexels, licença livre) em Serviços (fisioterapeuta), Pilates (reformer) e Pilates na gestação. São genéricas, não são da clínica: trocar por fotos reais de aulas e atendimentos quando a clínica mandar. Pedir também fotos da equipe.
- Página com `noindex` enquanto for proposta. Tirar ao publicar de verdade.

## Publicação
- Branch `proposta-viver` no repositório clinica-essenciale; projeto `clinica-viver` na Vercel (clinica-viver-kappa.vercel.app).
