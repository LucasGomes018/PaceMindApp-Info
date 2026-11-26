<div align="center">

<a href="https://site-pace-mind.vercel.app/">
  <img src="assets/banner.jpg" alt="PaceMind — Seu desempenho. Seus dados. Sua evolução." width="100%" />
</a>

<br /><br />

<img src="assets/logo-icon.png" alt="Ícone PaceMind" width="82" />

# PaceMind

### **Seu desempenho. Seus dados. Sua evolução.**

Plataforma mobile para corredores com foco em **telemetria de treino**, **testes fisiológicos**, **zonas de intensidade (Z1–Z5)**, **saúde respiratória** e **recomendações com Inteligência Artificial**.

<p>
  <a href="https://site-pace-mind.vercel.app/">
    <img src="https://img.shields.io/badge/Site_Oficial-0066FF?style=for-the-badge&logo=vercel&logoColor=white" alt="Site Oficial" />
  </a>
  <a href="https://site-pace-mind.vercel.app/#video">
    <img src="https://img.shields.io/badge/Vídeo_de_Apresentação-00C6FF?style=for-the-badge&logo=youtube&logoColor=060A14" alt="Vídeo de Apresentação" />
  </a>
  <a href="https://site-pace-mind.vercel.app/#download">
    <img src="https://img.shields.io/badge/Baixar_APK_(Android)-10B981?style=for-the-badge&logo=android&logoColor=white" alt="Baixar APK Android" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
</p>

</div>

---

> **Treinar gera dados. O PaceMind transforma esses dados em informação — e informação em evolução real.**

---

## 📌 Sobre o Projeto

O **PaceMind** nasceu para resolver uma lacuna comum entre corredores amadores e avançados: registrar treinos isolados sem conseguir enxergar como **volume, intensidade, descanso, fisiologia e saúde** se conectam ao longo das semanas.

Em vez de planilhas manuais ou métricas soltas, o aplicativo reúne telemetria por GPS, cálculos fisiológicos automáticos, acompanhamento clínico e Inteligência Artificial em uma experiência mobile fluida para **Android** (com temas Claro e Escuro).

> [!NOTE]
> Este repositório funciona exclusivamente como **página pública informativa e portfólio oficial** do PaceMind. O código-fonte da aplicação é privado; você pode conhecer o app completo e baixar a versão Android no [**Site Oficial**](https://site-pace-mind.vercel.app/).

---

## 🚀 Ecossistema de Funcionalidades

| Módulo | O que oferece na prática |
| :--- | :--- |
| 📍 **Corrida GPS & Evolução** | Rastreamento por GPS em segundo plano, cálculo de distância, ritmo médio, pace por trecho, quilometragem semanal/mensal e comparação histórica entre períodos. |
| ⏱️ **Testes Fisiológicos (3 km & 20m)** | Avaliação guiada do **Teste de 3 km** (capacidade aeróbica) e **Sprint Speed Max (20m)** para cálculo automático de velocidade máxima e **Reserva Anaeróbica (ASR)**. |
| ❤️ **Zonas de Treino (Z1–Z5)** | Distribuição automática do tempo e percentual em cada faixa de frequência cardíaca e intensidade. |
| ⚠️ **Monitor de Overtraining** | Análise contínua de carga acumulada, frequência de treinos e dias de descanso para identificar sinais precoces de sobrecarga. |
| 🫁 **Saúde, Wellness & Asma** | Prontidão diária, ficha do aluno, exames, rede de especialistas, exportação de relatórios em **PDF** e questionários clínicos validados (**ACQ-5** e **MiniAQLQ**). |
| 📅 **Treinos, Agenda & Provas** | Organização de sessões de **Corrida**, **Caminhada** e **Bike**, registro detalhado de execuções, agenda semanal e calendário de eventos/provas. |
| ✨ **Inteligência Artificial & Metas** | Recomendações personalizadas cruzando testes, zonas e wellness, acompanhadas de metas dinâmicas e notificações proativas. |

---

## ❤️ Zonas de Intensidade Cardíaca

O PaceMind estrutura a leitura de intensidade dos treinos em cinco zonas progressivas:

| Zona | Faixa (% FC Máx) | Classificação | Objetivo Fisiológico |
| :---: | :---: | :--- | :--- |
| 🟢 **Z1** | `50% – 60%` | **Recuperação** | Regeneração ativa, soltura e redução de fadiga |
| 🔵 **Z2** | `60% – 70%` | **Leve / Aeróbico** | Construção de base aeróbica e resistência contínua |
| 🟡 **Z3** | `70% – 80%` | **Moderada** | Eficiência cardiovascular e ritmo sustentado |
| 🟠 **Z4** | `80% – 90%` | **Alta** | Limiar anaeróbico, velocidade e tolerância ao ritmo forte |
| 🔴 **Z5** | `90% – 100%` | **Muito Alta** | Potência máxima, estímulos curtos e sprints |

<details>
<summary>🔬 <strong>Como funcionam os testes fisiológicos de 3 km e Sprint Speed Max (20m)?</strong></summary>

1. **Teste de Corrida de 3 km:** após aquecimento, o corredor percorre `3.000 metros` no menor tempo possível em ritmo constante para aferir sua capacidade aeróbica.
2. **Sprint Speed Max (20m):** o corredor utiliza `5 metros` prévios apenas para ganhar aceleração e cruza o trecho cronometrado de `20 metros` na velocidade máxima.
3. **Prescrição:** combinando ambos os resultados, o PaceMind estima sua velocidade aeróbica, pico de velocidade e **Reserva Anaeróbica (ASR)** para calibrar metas e recomendações por IA.

</details>

---

## 🏗️ Arquitetura e Stack Tecnológica

```mermaid
flowchart LR
    A["App Mobile (Flutter & Dart)"] -->|"GPS, Treinos, Testes & Saúde"| B["API REST (Node.js / Vercel)"]
    B -->|"Persistência Segura"| C["Banco de Dados (PostgreSQL / Supabase)"]
    B -->|"Contexto Histórico & Telemetria"| D["Motor de Recomendações IA"]
    E["Landing Page Oficial (HTML5 / CSS3 / JS)"] -->|"Vídeo & Download APK"| A
```

- **Mobile:** Flutter (`Dart`), Provider, Google Maps / `flutter_map`, Geolocator em background, `fl_chart`, Notificações Locais e geração de Relatórios em PDF.
- **Backend & API:** Node.js (`Express`), autenticação com `JWT`, deploy serverless na Vercel.
- **Banco de Dados:** PostgreSQL gerenciado via Supabase.
- **Web & Distribuição:** Landing page estática responsiva em HTML5, CSS3 e JavaScript puro hospedada na Vercel.

---

## 📲 Download Oficial

<div align="center">

<a href="https://site-pace-mind.vercel.app/#download">
  <img src="assets/app-icon.png" alt="App Icon PaceMind" width="76" />
</a>

### Disponível para Android (`com.pacemind.app`)

Acesse a página oficial para assistir ao vídeo de apresentação, simular suas zonas de frequência cardíaca e fazer o download direto do APK:

👉 **[Acessar Site Oficial & Baixar PaceMind v1.0.0](https://site-pace-mind.vercel.app/#download)**

</div>

---

## 👨‍💻 Desenvolvedor & Contato

Projeto idealizado e desenvolvido por **Lucas dos Santos Gomes**.

| Canal | Link |
| :--- | :--- |
| 🌐 **Site Oficial** | [site-pace-mind.vercel.app](https://site-pace-mind.vercel.app/) |
| 💼 **LinkedIn** | [linkedin.com/in/lucas-gomes-350923371](https://www.linkedin.com/in/lucas-gomes-350923371) |
| 📧 **E-mail** | [lucasg16809@gmail.com](mailto:lucasg16809@gmail.com) |

---

<div align="center">
  <img src="assets/logo-full.png" alt="PaceMind Logo" width="150" />
  <br />
  <sub>© 2026 PaceMind • Todos os direitos reservados.</sub>
</div>
