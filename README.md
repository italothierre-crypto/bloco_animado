# 🐱 MeowMood — Diário de Emoções

Aplicativo mobile de diário emocional que associa o humor do dia do usuário a imagens de gatos e gera uma nota (score) diária de bem-estar.

---

## 1. Tema do Projeto

O MeowMood é um aplicativo de **diário de emoções**. Todos os dias, o usuário registra como está se sentindo (feliz, triste, ansioso, cansado, animado, etc.) e escreve uma breve anotação sobre o seu dia. Com base no humor informado, o app exibe uma **imagem de gato correspondente** e calcula uma **nota do dia**, permitindo ao usuário acompanhar sua evolução emocional ao longo do tempo através de um histórico visual e divertido.

O problema que o app pretende resolver é a dificuldade que muitas pessoas têm em manter o hábito de registrar e refletir sobre suas emoções diárias, tornando esse processo mais leve, visual e recompensador.

---

## 2. Motivação

A escolha do tema surgiu da união de dois interesses: **saúde emocional** e **criação de conteúdo/experiências visuais**. Diários emocionais tradicionais tendem a ser pouco atrativos e são frequentemente abandonados pelos usuários. A proposta do MeowMood é usar um elemento lúdico (gatos reagindo ao humor) e gamificado (nota diária) para:

- Facilitar a criação do hábito de autorreflexão diária;
- Tornar o acompanhamento emocional mais leve e acessível;
- Oferecer um retorno visual imediato que motive o uso contínuo do app.

---

## 3. Escopo do Projeto

### Dentro do escopo (v1)
- Cadastro de entrada diária de humor (seleção de emoção + nota textual);
- Associação automática de uma imagem de gato ao humor selecionado;
- Cálculo de uma nota (score) do dia com base no humor informado;
- Histórico de entradas anteriores, navegável por data;
- Tela de estatísticas simples (ex: gráfico de humor ao longo da semana/mês);
- Persistência local dos dados (o diário funciona offline);
- Opção de anexar uma foto da galeria à entrada do dia.

### Fora do escopo (v1)
- Login/autenticação multiusuário e sincronização em nuvem;
- Compartilhamento em redes sociais;
- Notificações push para lembrar o usuário de registrar o humor;
- Análise de sentimento por IA sobre o texto escrito;
- Backup automático em nuvem.

---

## 4. Fluxo de Utilização

1. Usuário abre o aplicativo e visualiza a tela principal (Home);
2. Usuário toca em "Registrar humor do dia";
3. Sistema exibe as opções de emoção (feliz, triste, ansioso, animado, cansado, etc.);
4. Usuário seleciona a emoção e escreve uma breve descrição do dia;
5. Usuário pode, opcionalmente, anexar uma foto da galeria;
6. Sistema calcula a nota do dia e seleciona a imagem de gato correspondente;
7. Sistema salva a entrada no banco de dados local;
8. Sistema exibe a tela de resultado (gato + nota + resumo do dia);
9. Usuário pode consultar o histórico de dias anteriores;
10. Usuário pode visualizar estatísticas de humor em um período.

---

## 5. Fluxograma

```mermaid
flowchart TD
    A[Abrir aplicativo] --> B[Tela Home]
    B --> C{Já registrou humor hoje?}
    C -- Não --> D[Selecionar emoção do dia]
    D --> E[Escrever anotação do dia]
    E --> F{Deseja anexar foto?}
    F -- Sim --> G[Selecionar foto da galeria]
    F -- Não --> H[Calcular nota do dia]
    G --> H
    H --> I[Selecionar imagem de gato correspondente]
    I --> J[Salvar entrada no banco local]
    J --> K[Exibir tela de resultado: gato + nota]
    C -- Sim --> L[Exibir entrada de hoje]
    B --> M[Ver histórico]
    M --> N[Listar entradas anteriores por data]
    B --> O[Ver estatísticas]
    O --> P[Exibir gráfico de humor no período]
```

---

## 6. Requisitos Funcionais

- **RF01** – O sistema deve permitir ao usuário registrar sua emoção do dia entre opções pré-definidas.
- **RF02** – O sistema deve permitir ao usuário escrever uma anotação textual sobre o seu dia.
- **RF03** – O sistema deve associar automaticamente uma imagem de gato à emoção selecionada.
- **RF04** – O sistema deve calcular e exibir uma nota (score) do dia com base no humor informado.
- **RF05** – O sistema deve permitir anexar uma foto da galeria do dispositivo à entrada do dia.
- **RF06** – O sistema deve armazenar localmente todas as entradas registradas.
- **RF07** – O sistema deve permitir a consulta do histórico de entradas por data.
- **RF08** – O sistema deve exibir estatísticas/gráfico de humor ao longo de um período.
- **RF09** – O sistema deve permitir editar ou excluir uma entrada já registrada.
- **RF10** – O sistema deve impedir o cadastro de uma entrada com o campo de emoção vazio (validação de formulário).

---

## 7. Tecnologias Utilizadas

- **Flutter** — desenvolvimento da interface multiplataforma;
- **Dart** — linguagem de programação da aplicação;
- **SQLite (sqflite)** — persistência local dos registros de humor;
- **image_picker** — acesso à galeria do dispositivo (recurso de dispositivo);
- **fl_chart / syncfusion_flutter_charts** — geração do gráfico de estatísticas de humor;
- **shared_preferences** — armazenamento de preferências simples do usuário (ex: nome, tema do app).

---

## 8. Estrutura do Repositório

```
meowmood/
├── lib/
│   ├── main.dart
│   ├── models/
│   ├── screens/
│   ├── widgets/
│   ├── services/       # banco de dados, cálculo de nota
│   └── data/            # imagens de gatos, mapeamento humor -> imagem
├── assets/
│   └── cats/
├── test/
├── pubspec.yaml
└── README.md
```

---

## Status do Desenvolvimento

🚧 Projeto em desenvolvimento como atividade avaliativa da disciplina. O histórico de commits reflete a evolução incremental das funcionalidades descritas acima.
