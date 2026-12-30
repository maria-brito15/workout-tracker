# Workout Tracker

**Português** · [English](README.en.md)

Aplicativo web para registrar treinos de musculação, gratuito, sem conta e sem coleta de dados. Nasceu da falta de opções simples e gratuitas. A interface é em inglês.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?logo=pwa&logoColor=white)

**Demo:** https://minimalistic-workout-tracker.netlify.app

![Prévia do aplicativo](assets/preview.jpg)

## Funcionalidades

- Biblioteca de exercícios com última carga, recorde pessoal, aquecimento, notas e etiquetas
- Rotinas reutilizáveis
- Registro de séries (aquecimento, normal ou até a falha) e de cardio
- Consulta aos dados do exercício durante o treino
- Cronômetro de descanso dentro do treino e em aba própria
- Exportação, importação e exclusão de todos os dados, em JSON
- Tema claro e escuro, instalável no celular

## Tecnologias

| Camada | Escolha |
|---|---|
| Interface | HTML e CSS, com layout pensado primeiro para celular |
| Lógica | JavaScript em módulos ES6, sem dependências |
| Armazenamento | `localStorage` |
| Aplicativo | Manifesto web e service worker |
| Hospedagem | Netlify |

## Como executar

Use a [versão online](https://minimalistic-workout-tracker.netlify.app) ou rode localmente:

```bash
git clone https://github.com/maria-brito15/workout-tracker.git
cd workout-tracker
```

```bash
python3 -m http.server 8000
```

Abra `http://localhost:8000`. O projeto usa módulos ES6, que os navegadores não carregam ao abrir o arquivo direto, então é preciso um servidor local.

Para instalar no celular, use "Adicionar à tela inicial" no menu do navegador.

## Estrutura do projeto

```
index.html               # aplicativo
about-us.html, contact.html, privacy-policy.html
scripts/
├── main.js              # inicialização
├── library.js           # biblioteca de exercícios
├── presets.js           # rotinas
├── workouts.js          # registro de treinos
├── timer.js             # cronômetros
├── tags.js              # etiquetas e filtros
├── state.js, storage.js # estado e localStorage
├── import-export.js     # cópia e restauração dos dados
├── ui.js, theme.js      # interface e tema
└── sw.js                # service worker
styles/                  # estilos
```

## Contribuição

Relate problemas nas [issues](https://github.com/maria-brito15/workout-tracker/issues) ou envie um pull request.

## Licença

Apache 2.0. Veja o arquivo [LICENSE](LICENSE). Ao usar ou modificar o código, dê os créditos com um link para este repositório.

---

Desenvolvido por [Maria Brito](https://dudabrito.netlify.app/)

Se esta ferramenta te ajudou, [me paga um café no Ko-fi](https://ko-fi.com/dudapbrt) ☕
