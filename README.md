# LifeOS · Galáxia

Protótipo de um front não convencional para o LifeOS. A memória é uma galáxia realista no centro da tela. Em volta dela ficam só displays clicáveis, com números que se atualizam sozinhos: Agenda, Tarefas, Diário, E-mail, Entregas e Aprovações.

![Visão geral](prints/visao.png)

## Como abrir

É um arquivo só (`index.html`, Three.js por CDN). Sirva a pasta e abra no navegador:

```bash
python3 -m http.server 8792 --bind 127.0.0.1
```

Depois abra http://127.0.0.1:8792/.

## A galáxia

Cada estrela é um item da memória, com a mesma divisão do widget de memória do protótipo:

- **Núcleo:** o Claude.
- **Anéis:** as skills e as rotinas.
- **Aglomerados:** os apps, e os artefatos mais para fora.
- **Braços:** as notas, separadas por pasta.

Como funciona:

- **Movimento:** você arrasta para girar e usa a roda para dar zoom. A galáxia fica sempre centralizada.
- **Estrelas:** dá para puxar uma estrela, e ela volta como um elástico.
- **Rótulos:** aparecem conforme o zoom (zoom semântico), e passar o cursor mostra uma prévia.
- **Tempo:** as estrelas recentes são mais claras e frias; as antigas, mais apagadas e quentes. A régua de tempo, embaixo, mostra a memória crescendo desde 2024.
- **Displays:** passar o cursor num display liga o painel à galáxia por um fio. Quando algo novo chega, um cometa sai da estrela que nasceu e vai até o display.

## As telas

Clicar num display abre o app ao lado da galáxia:

- **Agenda:** a linha do dia.
- **Tarefas:** Hoje, Esta semana e Todas, com as atrasadas à parte.
- **Diário:** a nota do dia fica aberta até a meia-noite. Tem humor com carinhas, e o calendário mostra a sequência de dias e o histórico.
- **E-mail:** no estilo do Gmail para celular.
- **Entregas e Aprovações:** o que as rotinas produziram e o que espera o seu ok.
- **Memória:** pastas e nota em markdown, com modo de escrita, no estilo do Obsidian.

## Parâmetros de URL

| Parâmetro | Efeito |
|---|---|
| `?semintro` | Pula a animação de entrada. |
| `?semtour` | Não mostra o tour inicial. |
| `?foco=<app>` | Abre direto num app (`agenda`, `tarefas`, `diario`, `email`, `entregas`, `aprovacoes`, `memoria`). |
| `?hora=HH:MM` | Muda a hora em que o relógio simulado começa. Use `23:59` para ver a virada do Diário. |

Os dados são todos de exemplo. O relógio começa na quinta, 26 de novembro de 2026, às 10:24, e de tempos em tempos chegam e-mails, entregas, aprovações e notas novas.

## Arquivos

- `index.html`: a versão atual.
- `v1-corpos.html`: a primeira tentativa, com corpos 3D em vez de displays, guardada para comparação.
- `prints/`: capturas das telas.
