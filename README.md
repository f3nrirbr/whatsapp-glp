# WhatsApp "Golpe do Parente" Simulator | Simulador de Engenharia Social

[Português](#português) | [English](#english)

---

## Português

Simulador web interativo *mobile-first* concebido para palestras, workshops e ações de **Security Awareness**. A aplicação recria uma abordagem de engenharia social no estilo WhatsApp — com personalização pelo primeiro nome, síntese de voz (`speechSynthesis`) e *debriefing* educativo — sem recolha de dados nem base de dados.

### Funcionalidades
* **Imersão via QR Code e *Mobile-First*:** Ideal para a plateia aceder em simultâneo no smartphone durante apresentações ao vivo.
* **Personalização em memória:** Solicita apenas o primeiro nome para tornar a conversa mais realista, sem persistência externa ou envio a servidores.
* **Áudio sintetizado no navegador:** Reproduz a mensagem de voz apressada através da Web Speech API (`pt-BR`) com animação de ondas sonoras e cronómetro.
* **Múltiplos caminhos e *debriefing* imediato:** Analisa gatilhos psicológicos (urgência, proximidade afetiva, pretexto técnico, clonagem de voz por IA) e reforça a verificação por canal independente (*out-of-band*).
* **Zero *backend*:** Funciona 100% no *client-side* num único ficheiro `index.html`, reduzindo gargalos de rede em eventos com muitos acessos simultâneos.

### Como usar numa palestra
1. Hospeda o `index.html` num serviço estático (ex.: GitHub Pages, Vercel ou Netlify).
2. Gera um QR Code a partir do URL público e coloca-o num slide (junto com a ligação curta visível).
3. Pede ao público para abrir no telemóvel, inserir o primeiro nome e responder às opções.
4. Pausa antes ou depois da decisão final para debater os sinais de alerta com a sala.

### Aviso ético e de privacidade
* Desenvolvido exclusivamente para fins educativos, demonstrações ao vivo e sensibilização em cibersegurança.
* Não utiliza bases de dados, *cookies* de rastreamento nem dados pessoais reais de terceiros.

---

## English

Interactive *mobile-first* web simulator built for live talks, workshops, and **Security Awareness** sessions. It recreates a WhatsApp-style family-impersonation social engineering scenario—complete with first-name personalization, browser text-to-speech (`speechSynthesis`), and an educational debrief—with zero data collection and no database.

### Features
* **QR Code & *Mobile-First* Flow:** Designed for audiences to scan and participate live on their phones during presentations.
* **In-memory personalization:** Asks only for a first name to increase realism without storing data or sending anything to a backend.
* **Browser voice synthesis:** Plays the rushed voice note via the Web Speech API (`pt-BR`) with animated waveforms and a live timer.
* **Branching choices & instant debrief:** Breaks down psychological triggers (urgency, emotional rapport, technical excuses, AI voice cloning) and highlights out-of-band verification.
* **Zero backend:** Runs 100% client-side from a single `index.html` file, avoiding database or API bottlenecks when dozens of people join at once.

### Running it during a talk
1. Host `index.html` on a static hosting provider (such as GitHub Pages, Vercel, or Netlify).
2. Generate a QR Code for the live URL and display it on a slide (alongside a visible short link).
3. Have attendees open it on their phones, enter a first name, and pick their replies.
4. Use the resulting choices to prompt discussion around red flags and safe verification habits.

### Ethics & Privacy Notice
* Built strictly for educational purposes, live demonstrations, and cybersecurity awareness.
* Uses no databases, tracking cookies, or real personal data from third parties.

---

## Stack / Tech Stack
* HTML5, CSS3, Vanilla JavaScript
* Web Speech API (`window.speechSynthesis`)
